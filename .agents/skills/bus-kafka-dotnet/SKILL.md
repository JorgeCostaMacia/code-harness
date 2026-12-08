---
name: bus-kafka-dotnet
description: >-
  How the services use the Kafka transport of the JorgeCostaMacia.Bus family
  — the decisions on top of the library (see `bus-dotnet` for what every
  transport shares). Use when configuring a Kafka consumer or producer (the
  Bus:Consumer and Bus:Producer settings, AutoOffsetReset, BootstrapServers,
  SASL credentials, the security protocol, GroupInstanceId), writing or
  running the Admin console that creates the topics, naming topics, choosing
  or changing partitions, touching consumer groups or their offsets,
  thinking about message keys or ordering on Kafka, deploying a Kafka
  service, or reading and replaying parked messages. It encodes: the topic
  is the route with the contracts' major, topics and partitions declared in
  the Admin console of the contracts repository, a count change as the
  person's choice, no message key on purpose, the consumer group as a stable
  contract named after the handler, where a new group starts, parked
  messages in .error and .fault, one broker user per service plus one admin
  user, the security protocol from each environment's configuration
  (SaslSsl in production), the deploy rules, and a stop to ask before
  anything moves topics, groups or offsets.
---

# The bus on Kafka — how we use it

The decisions the services make on top of `JorgeCostaMacia.Bus.Kafka`. How the library works inside is in the README of each package: [the transport](https://github.com/JorgeCostaMacia/bus-kafka-dotnet/blob/main/src/JorgeCostaMacia.Bus.Kafka/README.md) (configuration, retries, park topics, topology, guarantees), [the Admin console](https://github.com/JorgeCostaMacia/bus-kafka-dotnet/blob/main/src/JorgeCostaMacia.Bus.Kafka.Admin/README.md), [the health check](https://github.com/JorgeCostaMacia/bus-kafka-dotnet/blob/main/src/JorgeCostaMacia.Bus.Kafka.HealthChecks/README.md) and [the Quartz retry store](https://github.com/JorgeCostaMacia/bus-kafka-dotnet/blob/main/src/JorgeCostaMacia.Bus.Kafka.Retry.Quartz/README.md). This skill tells what a service decides.

## Topics

- **A topic is a route**: `<service>.v{major}.<module>.<action>.{command|event}`, the module in kebab case. The major is read from the contracts assembly. The contracts package's own `<Module>BusPresentationContext` (namespace `<Service>.Contracts.<Module>.Presentation`, not the service's type of the same name) builds the base route with `typeof(<Module>BusPresentationContext).Assembly.GetName().Version?.Major`. So it is the contracts package's major, never the service's, and moves only with it.
- **The services create no topics.** The contracts repository holds an Admin console in `src/`, not packed, with one file per context in `Contexts/`. Each context declares its topics with the contracts' routes, a partition count and `park`. `Program.cs` calls `AdminContext.ProvisionTopics(configuration, logger, admin => ...)`. The contracts' pipeline runs it before the services deploy. The contracts carry only the routes, which the producer map uses too; the counts live in the console.
- **Declare `park: true` for each topic that a service consumes**, so that the `.error` and `.fault` topics exist before the first park. They take the broker's default partition count.
- **Partitions are the unit of parallelism**, declared per context as two literals — events and commands. A command that fans out into many (one per page) needs as many command partitions as the consumers that share them. A context whose commands don't fan out can keep fewer.
- **The console never changes a topic that exists.** It creates the missing topics and leaves the others as they are. A count in the console that differs from the broker's logs the warning `TopicPartitionsDiffer`, and the topic keeps its count. A new count needs no release of the contracts. To apply it, the person chooses one of these:
  - **Add partitions** with the Kafka tools. Kafka can only add partitions, never remove them. With no message key, adding them moves no order, and the groups take the new partitions in a rebalance.
  - **Delete the topic and run the console again.** The delete also deletes every message of the topic, so drain it first.
  - **Release a new contracts major.** The routes carry the major, so the console creates new topics, and the consumer groups are new too (see below).
- **Stop and ask before a change that moves topics or groups.** A new partition count, a new contracts major, or a renamed route (a module's, a handler's, a subscriber's) creates or changes topics or consumer groups. On a new major or a renamed route, messages left on the old topics stay unread, and a new group at `Earliest` replays what its topic holds. Let the old consumers drain the old topics before the move, or accept the loss (a message that a scheduled job sends again is no loss). Tell the person what the change moves and let them decide; never make it as a side effect of another change.
- **An agent never acts on the broker itself.** It never runs the console against a broker, never replays a parked message, never resets or moves a consumer group's offsets, and never creates, deletes or repartitions a topic. It gives the person the command, and the person runs it.

## No message key

The producer sends messages **without a key**: two messages for one aggregate can land on different partitions, and two consumers can handle them at once. That is deliberate, because the services' ids are too heterogeneous to key by. The consumer defends the order instead: version in the data, strict guard, optimistic concurrency (see `messaging`). Don't add a key to "fix" ordering.

## Consumer groups

- **The group id is the handler's or subscriber's route** (`{command route}.handler`, `{…}.on.{event route}.subscriber`). It is a **stable contract**: Kafka keeps the group's offsets under it. A renamed route starts a new group from scratch and abandons the position of the old group.
- Each handler and subscriber is its own group. So every service, and every subscriber in a service, receives every event of a topic it subscribes to.
- **Where a new group starts is a per-service choice.** A group has no stored offset on its first start, after a renamed route, on a new major, or when its offsets expired while the group did not run. The library starts such a group at `Earliest`, the at-least-once bias. The group replays what the topic still holds and does not skip what producers published before it joined. If the handling of a service reaches people (an email, a report), the service sets `Bus:Consumer:AutoOffsetReset` to `Latest` instead, because a replay sends everything again. The price: no message published before the group exists reaches it. So on a new major, that service deploys before its producers move. A group with offsets keeps them either way. The setting only acts on a new group, and you do not have to recreate a group to apply it.

## Parked messages

- **`<topic>.error`** takes a message after a `ValidationException` or after the last step of the ladder, with the exception and the failing group.
- **`<topic>.fault`** takes a message that the consumer cannot read, and a message whose error lane failed for good (for example a topic that the service's user cannot write).
- **A failure that a retry can fix is not parked.** When the brokers do not answer or the retry store fails, the consumer reads the same message again after a backoff of up to 30 seconds, and its partition waits behind it. The bus logs it with the topic, partition and offset: alert on a delivery that repeats.
- **The retry store has a dead-letter of its own**: a retry that still fails after its last attempt stays in Quartz as a job with no trigger (see `bus-dotnet` and the Retry.Quartz README).
- The park topics exist from the start only when the console declares them with `park: true`. Else the broker creates them on the first park, with its own defaults, and only if the service's user may create topics.
- Both are topics, so a parked message is never lost: you can read it there, and the person can replay it from there. A replay sends the parked record's message with its headers, with `jcm-retry-count` set to `0` and without the `jcm-error-*` headers; else the message comes back with its retries spent. The transport's README has the details.
- A park topic is as sensitive as its source topic: give it the same ACLs and retention. The `.error` record copies the exception's `Data`, so never put a secret there.
- An agent reads a parked message and says why it failed; to replay it, it gives the person the command.

## Credentials

- `Bus:Producer` and `Bus:Consumer` each carry `BootstrapServers`, `SaslUsername`, `SaslPassword`. A service that only sends has no `Bus:Consumer`. The passwords are secrets — user secrets locally, the deployment's secret in production — never in `appsettings*.json`.
- **One broker user per service**: a service never connects with another's credentials, so ACLs and the broker's logs name the real client. When the console declares every consumed topic with `park: true`, a service's user needs no permission to create topics.
- **One admin user, for the console only**, in its `Bus:Admin` section. It may describe and create topics. Its password comes from the pipeline's secret (`Bus__Admin__SaslPassword`), never from a file. The services never get the admin user.
- **The security protocol comes from each environment's configuration** (`SecurityProtocol` in each section), never from code. Production uses SASL over TLS (`SaslSsl`, the library's default when the key is absent), and a development or test broker may use `Plaintext`.

## Deploy

- **The topics exist before the services start.** The consumers do not create the topic that they subscribe to: a consumer of a missing topic reads nothing until the topic exists. So the contracts' pipeline runs the console first.
- **`GroupInstanceId` is unique per replica and stable across its restarts.** It defaults to the machine name, so give each container a hostname of its own that a redeploy keeps. A new member with the id of a running one fences the older one out, and that app stops with exit code 1: stop the old container before the new one starts with the same id.
- **The shutdown timeout is longer than the slowest handler**, and longer than the producer's `MessageTimeoutMs` (120 seconds by default), so that a requeue or a park can finish against a slow broker: `Configure<HostOptions>(o => o.ShutdownTimeout = ...)`. The default of 30 seconds cuts a longer handler, and its message is read again on the restart.
- **The readiness probe's timeout is over 5 seconds.** The health check reports the failure status until the bus first reaches the brokers, and while it is not up, it probes the cluster with a timeout of 5 seconds. Use it for readiness, never for liveness: a liveness probe restarts every instance during a broker outage.
