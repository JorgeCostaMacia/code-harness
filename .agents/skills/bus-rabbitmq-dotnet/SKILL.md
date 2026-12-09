---
name: bus-rabbitmq-dotnet
description: >-
  How the services use the RabbitMQ transport of the JorgeCostaMacia.Bus
  family — the decisions on top of the library (see `bus-dotnet` for what
  every transport shares). Use when configuring the Bus:Connection settings
  (HostName, credentials, TLS, virtual host), naming exchanges or queues,
  choosing a handler's prefetch, deploying a RabbitMQ service or changing
  the order in which services deploy, reading the health check, or reading,
  replaying or deleting parked messages on RabbitMQ. It encodes: a direct
  exchange per command and a fanout per event, one queue per handler or
  subscriber named after its route, the topology declared by the services
  at startup, commands sent mandatory so their consumer deploys first,
  events dropped while nobody subscribes, the prefetch as a buffer and the
  instances as the parallelism, park queues born on the first failure, one
  broker user per service, TLS from each environment's configuration, and a
  stop to ask before anything moves or deletes queues or messages.
---

# The bus on RabbitMQ — how we use it

The decisions the services make on top of `JorgeCostaMacia.Bus.RabbitMQ`. How the library works inside is in the README of each package: [the transport](https://github.com/JorgeCostaMacia/bus-rabbitmq-dotnet/blob/main/src/JorgeCostaMacia.Bus.RabbitMQ/README.md) (configuration, retries, park queues, topology, shutdown, guarantees), [the health check](https://github.com/JorgeCostaMacia/bus-rabbitmq-dotnet/blob/main/src/JorgeCostaMacia.Bus.RabbitMQ.HealthChecks/README.md) and [the Quartz retry store](https://github.com/JorgeCostaMacia/bus-rabbitmq-dotnet/blob/main/src/JorgeCostaMacia.Bus.RabbitMQ.Retry.Quartz/README.md). This skill tells what a service decides.

## Exchanges and queues

- **An exchange is a route**: a command's route names a `direct` exchange, an event's route a `fanout` exchange. The route carries the contracts package's major, as on every transport (see `bus-dotnet`, under *Routes and the maps*).
- **A queue is named after its handler's or its subscriber's route** (`{command route}.handler`, `{…}.on.{event route}.subscriber`). The service passes that name when it registers the handler; the library does not derive it. The queue is durable and bound to its exchange. Each subscriber has its own queue, so the fanout gives every subscriber a copy of every event. The queue name is a **stable contract**: a renamed route declares a new, empty queue, and the old queue keeps its messages with nobody to read them.
- **The services declare their own topology at startup.** The producer declares every exchange that it maps, and each consumer declares its exchange and its queue. Every declare is idempotent. There is no Admin console and no topology step in a pipeline.
- **Stop and ask before a change that moves queues.** A new contracts major or a renamed route (a module's, a handler's, a subscriber's) declares new exchanges and queues. Messages left on the old queues stay there unread. Let the old consumers drain them before the move, then delete the old queues, or accept the loss. Tell the person what the change moves and let them decide; never make it as a side effect of another change.
- **An agent never acts on the broker itself.** It never purges, deletes or moves a queue or its messages, never replays a parked message, and never changes a binding, a policy or a user. It gives the person the command, and the person runs it.

## Deploy order

- **Commands are sent `mandatory`.** A command has one handler, so a `Send` to an exchange that no queue is bound to fails with the `PublishReturnException` of RabbitMQ.Client; the broker does not drop it. So **the consumer of a command deploys before its senders**: its first start binds the queue. On a new major, the handler's service deploys first.
- **Events are not `mandatory`.** An event that nobody subscribes to yet is dropped, and that is not an error. A new subscriber receives only the events published after its queue exists. If it needs earlier ones, the producer sends them again; the bus has no replay from the past.

## Prefetch and parallelism

- Each handler takes a `prefetchCount`: the most deliveries its queue hands over to one instance without an ack, `10` by default. It is a buffer, not parallelism: an instance handles one delivery of a handler at a time.
- Raise it for fast handlers with much traffic. Lower it to `1` for slow or heavy handlers, so that one instance does not hold messages that another instance could handle.
- **The parallelism is the number of instances.** More instances of a service share each queue, and the broker spreads the deliveries across them. More than one instance mixes the order, and so does a retry: the consumer defends the order with the version in the data (see `messaging`).

## Parked messages

- **`<queue>.error`** takes a message after a `ValidationException` or after the last step of the ladder, with the whole failure chain.
- **`<queue>.fault`** takes a message that the consumer cannot read, and a message whose error lane cannot go on (a retry count header that is missing or bad, as on a message from a publisher outside the bus).
- **The park queues are born on the first park**, durable and not bound to any exchange. So a `.error` or `.fault` queue that exists means a failure happened. When the person has read and drained it, the person can delete it; the next failure creates it again.
- **A failure that no lane can take is not lost**: when the broker does not take the retry or the park, the delivery goes back to the broker for redelivery after a second.
- **The retry store has a dead-letter of its own**: a retry that still fails after its last attempt stays in Quartz as a job with no trigger (see `bus-dotnet` and the Retry.Quartz README).
- A park queue is as sensitive as its source queue: give it the same virtual host and the same user permissions. The `.error` record copies the exception's `Data`, so never put a secret there.
- An agent reads a parked message and says why it failed. To replay it or to delete a park queue, it gives the person the command.

## Credentials

- `Bus:Connection` carries `HostName`, `UserName` and `Password`, and both sides share that one connection. The password is a secret — user secrets locally, the deployment's secret in production — never in `appsettings*.json`.
- **One broker user per service**: a service never connects with another's credentials, so the permissions and the broker's logs name the real client. The user may configure, write and read the exchanges and queues of the service, its park queues included, since the service declares them.
- **TLS comes from each environment's configuration**, never from code. The library's default is `Ssl` `true` on port `5671`. A development or test broker may use `Ssl` `false`, and then it needs an explicit `Port` (`5672`).
- Set `ClientProvidedName` to the service's name, so that the management UI shows which service holds each connection.

## Health and shutdown

- **The health check reads the one connection of the bus**: Healthy while it is open, Degraded while the broker blocks it (a memory or disk alarm holds every publish), and the failure status while it is closed. The client reconnects on its own. Tag it for readiness (`"ready"`), as on Kafka.
- **The shutdown timeout is longer than the slowest handler**: `Configure<HostOptions>(o => o.ShutdownTimeout = ...)`. A delivery in progress finishes and is acked before the channel closes. When the timeout runs out, the broker redelivers what was not acked.
