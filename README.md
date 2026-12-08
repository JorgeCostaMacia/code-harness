<p align="center">
  <img src="https://raw.githubusercontent.com/JorgeCostaMacia/code-harness/main/assets/social-preview.png" width="100%" alt="code-harness" />
</p>

# code-harness

Tooling for how AI coding agents write code: skills with the principles and their .NET and Node realizations. You install them as a Claude Code plugin marketplace ([agentskills.io](https://agentskills.io) standard).

Every skill lives once, in `.agents/skills/`, and the marketplace groups the skills into plugins by topic. The stack-agnostic skills (`ddd`, `testing`, `logging`…) hold the principles. Each `-dotnet` skill is their .NET realization, and each `-node` skill their Node realization. The `dotnet` and `node` plugins depend on `principles`, so their installation brings the principles that they build on. Agents that read `.agents/skills/` directly, such as Cursor, can use the same skills without the marketplace.

The tooling for how agents work (git, pull requests, plans, guards, writing rules) is in [agent-harness](https://github.com/JorgeCostaMacia/agent-harness).

## Plugins

| Plugin | What it holds |
| --- | --- |
| `principles` | Stack-agnostic engineering principles: SOLID and simple design, clean architecture with hexagonal boundaries, tactical DDD, testing and the TDD loop, logging, and asynchronous messaging. |
| `dotnet` | The .NET realization of the principles: build, versioning and restore, the C# code style enforced as build errors, clean architecture, DDD building blocks and validation, testing, logging with Serilog, and EF Core on PostgreSQL. |
| `bus` | The .NET realization of the messaging principles with the JorgeCostaMacia.Bus family and its Kafka and RabbitMQ transports. |
| `node` | The Node.js realization of the principles: the build with pnpm and supply-chain hardening, the TypeScript code style (Prettier, ESLint, strict types), testing with Vitest and Playwright, and Astro sites. |

### Skills in `principles`

| Skill | Use it when |
| --- | --- |
| [solid](.agents/skills/solid/SKILL.md) | You design or review code, and want to judge its responsibilities, abstractions, duplication and smells. |
| [clean-architecture](.agents/skills/clean-architecture/SKILL.md) | You decide where code goes: the layers, the ports and adapters, and the direction of the dependencies. |
| [ddd](.agents/skills/ddd/SKILL.md) | You model a domain: aggregates, value objects, domain events and domain errors. |
| [testing](.agents/skills/testing/SKILL.md) | You decide what to test, at which level, and how to write the tests. |
| [logging](.agents/skills/logging/SKILL.md) | You add or review log lines, their levels and their structured properties. |
| [messaging](.agents/skills/messaging/SKILL.md) | You design commands or events between services, or a consumer that must survive duplicates and retries. |

### Skills in `dotnet`

| Skill | Use it when |
| --- | --- |
| [build-dotnet](.agents/skills/build-dotnet/SKILL.md) | You set up or change how a .NET repository builds, versions, restores or packs. |
| [code-style-dotnet](.agents/skills/code-style-dotnet/SKILL.md) | You write or review C#, and want the style that the build enforces. |
| [clean-architecture-dotnet](.agents/skills/clean-architecture-dotnet/SKILL.md) | You create or change the structure of a .NET service: its modules, projects, host and composition. |
| [ddd-dotnet](.agents/skills/ddd-dotnet/SKILL.md) | You write .NET domain types on the JorgeCostaMacia.DDD base types: value objects, aggregates, exceptions and events. |
| [validation-dotnet](.agents/skills/validation-dotnet/SKILL.md) | You validate input or domain rules in .NET with FluentValidation. |
| [testing-dotnet](.agents/skills/testing-dotnet/SKILL.md) | You write or run .NET tests with xUnit v3, Testcontainers or WebApplicationFactory. |
| [logging-dotnet](.agents/skills/logging-dotnet/SKILL.md) | You log from .NET code with Serilog. |
| [efcore-dotnet](.agents/skills/efcore-dotnet/SKILL.md) | You map or query a store with EF Core, whatever the provider. |
| [efcore-postgres-dotnet](.agents/skills/efcore-postgres-dotnet/SKILL.md) | You use EF Core on PostgreSQL: concurrency, dates, precision, schemas and indexes. |

### Skills in `bus`

| Skill | Use it when |
| --- | --- |
| [bus-dotnet](.agents/skills/bus-dotnet/SKILL.md) | You send, publish or handle messages in .NET with the JorgeCostaMacia.Bus family. |
| [bus-kafka-dotnet](.agents/skills/bus-kafka-dotnet/SKILL.md) | A .NET service uses Kafka through the JorgeCostaMacia.Bus family: its topics, partitions, consumer groups and users. |
| [bus-rabbitmq-dotnet](.agents/skills/bus-rabbitmq-dotnet/SKILL.md) | A .NET service uses RabbitMQ through the JorgeCostaMacia.Bus family: its exchanges, queues, deploy order and users. |

### Skills in `node`

| Skill | Use it when |
| --- | --- |
| [build-node](.agents/skills/build-node/SKILL.md) | You set up a Node.js repository, add, update or install its packages with pnpm, pin its Node version, or publish a package. |
| [code-style-node](.agents/skills/code-style-node/SKILL.md) | You write TypeScript or JavaScript, or set up Prettier, ESLint, `tsconfig.json` or the type check of a Node.js repository. |
| [testing-node](.agents/skills/testing-node/SKILL.md) | You write or review tests in a Node.js or TypeScript project: Vitest, Playwright, axe and the CI gates. |
| [astro](.agents/skills/astro/SKILL.md) | You build or change a website with Astro: its components, content, styles, assets, languages, SEO or tests. |

## Install

In Claude Code, add the marketplace once, then install the plugins that you want:

```text
/plugin marketplace add JorgeCostaMacia/code-harness
/plugin install principles@jorgecostamacia-code-skills
/plugin install dotnet@jorgecostamacia-code-skills
/plugin install bus@jorgecostamacia-code-skills
/plugin install node@jorgecostamacia-code-skills
```

`dotnet` and `node` depend on `principles`, and `bus` depends on `dotnet`. So the installation of `bus` brings `dotnet` and `principles` too. Then `/skills` lists them. [CHANGELOG.md](CHANGELOG.md) says what an update asks of you, when it asks anything. To update:

```text
/plugin marketplace update jorgecostamacia-code-skills
```

## Layout

```text
.agents/skills/<skill>/SKILL.md     every skill, once, with its references/
.claude-plugin/marketplace.json     the plugins: which skills each one holds
```

To add a skill, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE).
