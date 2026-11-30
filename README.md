# code-harness

Agent skills for how code is written, for AI coding agents. You install them as a Claude Code plugin marketplace ([agentskills.io](https://agentskills.io) standard).

Every skill lives once, in `.agents/skills/`, and the marketplace groups the skills into plugins by topic. The stack-agnostic skills (`ddd`, `testing`, `logging`…) hold the principles. Each `-dotnet` skill is their .NET realization. The `dotnet` plugin depends on `principles`, so its installation brings the principles that it builds on. Agents that read `.agents/skills/` directly, such as Cursor, can use the same skills without the marketplace.

The skills for how work moves (git, pull requests, plans, guards, writing rules) are in [agent-harness](https://github.com/JorgeCostaMacia/agent-harness).

## Plugins

| Plugin | What it holds |
| --- | --- |
| `principles` | Stack-agnostic engineering principles: SOLID and simple design, clean architecture with hexagonal boundaries, tactical DDD, testing and the TDD loop, and logging. |
| `dotnet` | The .NET realization of the principles: build, versioning and restore, the C# code style enforced as build errors, clean architecture, DDD building blocks and validation, testing, logging with Serilog, and EF Core on PostgreSQL. |
| `bus` | Asynchronous messaging: the principles for any stack and broker, and their .NET realization with the JorgeCostaMacia.Bus family and its Kafka transport. |
| `node` | Node.js work: pnpm with supply-chain hardening (reviewed build scripts, minimum release age, no one-off downloads) and static websites built with Astro. |

### Skills in `principles`

| Skill | Description |
| --- | --- |
| [solid](.agents/skills/solid/SKILL.md) | Transversal software-engineering principles: SOLID, simple design, clean code, code smells and complexity management — applied with judgment, not dogma. |
| [clean-architecture](.agents/skills/clean-architecture/SKILL.md) | Clean architecture layering with hexagonal (ports & adapters) boundaries, stack-agnostic and canon-anchored: the four layers inside each bounded context, the inward dependency rule, ports for external capabilities, and the name mapping to Evans, Uncle Bob, Microsoft and Jason Taylor. |
| [ddd](.agents/skills/ddd/SKILL.md) | Tactical Domain-Driven Design, stack-agnostic and canon-anchored: ubiquitous language, aggregates, factories & hydration, value objects, validation principles, per-aggregate data accessors, domain events and domain errors. |
| [testing](.agents/skills/testing/SKILL.md) | Testing principles and the pragmatic TDD loop, stack-agnostic and canon-anchored: done means tested, the test pyramid, one test file per unit, names as specification, AAA and independence, classicist test doubles, behavior over implementation, and rule coverage over line coverage. |
| [logging](.agents/skills/logging/SKILL.md) | Application logging principles for any stack: the message as a fixed grouping key, all variable data as structured properties, the level as the outcome, correlation in every scope, a failure logged once where it is handled, and observability over log volume. |

### Skills in `dotnet`

| Skill | Description |
| --- | --- |
| [build-dotnet](.agents/skills/build-dotnet/SKILL.md) | How a .NET repository is built, versioned and restored: the three-tier Directory.Build.props, one VersionPrefix per repo and the separately released piece that keeps its own, Central Package Management, a three-day minimum age for third-party versions, the NuGet vulnerability audit as a build gate, global.json, packing metadata for libraries, and a NuGet configuration without credentials. |
| [code-style-dotnet](.agents/skills/code-style-dotnet/SKILL.md) | How C# is written, enforced as build errors: explicit types (no var, no target-typed new(), no collection expressions) as a stated departure from Microsoft's defaults, braces always, a 120-column width with all-or-nothing wrapping and growing lists kept vertical, naming and modifier conventions, is null outside expression trees, comments only where the code cannot speak, CRLF, dotnet format before committing, and no NoWarn or pragma. |
| [clean-architecture-dotnet](.agents/skills/clean-architecture-dotnet/SKILL.md) | The .NET realization of clean architecture: one project per module with the layer folders it needs, internal by default with one public *Context per module, the static Add<Module>Context / Map<Module>…Context composition, the host as composition only (ProgramBuilder / ProgramApplication), the published Contracts and Query and the internal Shared kernels, and the composition test. *(depends on `clean-architecture`)* |
| [ddd-dotnet](.agents/skills/ddd-dotnet/SKILL.md) | The .NET realization of tactical DDD: the JorgeCostaMacia.DDD.* base types, value objects with their four factories and Convert, no coercion or defaults, aggregates (From cascades, Create seals), the exception family with fixed codes, events collected on the root, and one DbContext per aggregate as its accessor. *(depends on `ddd`, `validation-dotnet`)* |
| [validation-dotnet](.agents/skills/validation-dotnet/SKILL.md) | The .NET realization of validation with FluentValidation, for anything that gets validated: one validator and one exception per validated thing, per-call validators from DI or static Create() chains, composition with Include/SetValidator, every rule evaluated (no Cascade), rule and message conventions, optional boundary validators, and use-case preconditions in Application. *(depends on `ddd`)* |
| [testing-dotnet](.agents/skills/testing-dotnet/SKILL.md) | The .NET realization of the testing principles: xUnit v3 on Microsoft.Testing.Platform, test project layout and shared props, InternalsVisibleTo, naming, TestContext cancellation (xUnit1051), Testcontainers fixtures built from the repo's own scripts, test-data helpers, the clock, the host composition test, WebApplicationFactory host tests with hand-written fakes, and running the suites. *(depends on `testing`)* |
| [logging-dotnet](.agents/skills/logging-dotnet/SKILL.md) | The .NET realization of the logging principles with Serilog: GetType().Name as the message, LogContext properties (a using per property for one statement, a PushProperties helper per class for a reused set), destructured payloads, the exception first in LogError, correlation properties in every scope, the pipeline packages, and minimum levels in configuration. *(depends on `logging`)* |
| [efcore-dotnet](.agents/skills/efcore-dotnet/SKILL.md) | EF Core conventions for any provider: value objects as ComplexProperty over .Value, keys, explicit column names, a column date kind stated in the mapping, != null in expression trees, sargable half-open date ranges, the token on every call and the FindAsync trap, scoped contexts, and the schema built from the real scripts. |
| [efcore-postgres-dotnet](.agents/skills/efcore-postgres-dotnet/SKILL.md) | EF Core on PostgreSQL with Npgsql: xmin as a shadow row version for optimistic concurrency, the legacy timestamp switch with timestamp without time zone kept on purpose, microsecond precision, the database collation, one schema per bounded context, and indexes only on foreign keys. *(depends on `efcore-dotnet`)* |

### Skills in `bus`

| Skill | Description |
| --- | --- |
| [messaging](.agents/skills/messaging/SKILL.md) | Asynchronous messaging principles for any stack and broker: commands vs events, contracts with the major in the topic, every message assumed duplicated and out of order, the version in the data with a strict newer-wins guard, optimistic concurrency on the write, retries owned by the broker, and malformed messages parked, not retried. |
| [bus-dotnet](.agents/skills/bus-dotnet/SKILL.md) | The .NET realization of the messaging principles with the JorgeCostaMacia.Bus family, for every transport: Command/Event records with their two constructors, thin CommandHandler/EventSubscriber adapters, Send/Publish with the incoming transport, the standard retry ladder with ValidationException excluded, retries parked in Quartz and run by a separate jobs worker, routes and the producer/admin/consumer maps. *(depends on `messaging`)* |
| [bus-kafka-dotnet](.agents/skills/bus-kafka-dotnet/SKILL.md) | How the services use the Kafka transport of the JorgeCostaMacia.Bus family: the topic as the route with the contracts major, partitions declared per service in the admin map, no message key on purpose, the consumer group as a stable contract named after the handler, parked messages in .error, and one broker user per service. *(depends on `bus-dotnet`)* |

### Skills in `node`

| Skill | Description |
| --- | --- |
| [pnpm](.agents/skills/pnpm/SKILL.md) | Package-management baseline for any Node.js work: pnpm 12 with dependency build scripts denied unless reviewed (allowBuilds), a strict 3-day minimum release age, no exotic transitive sources, pinned package manager and Node 26, frozen lockfile in CI, no one-off dlx/npx downloads, and the Prettier baseline every Node repo formats with (120 columns, single quotes, Markdown one paragraph per line). |
| [astro](.agents/skills/astro/SKILL.md) | How a static website is built with Astro and served as plain files: clean URLs with real redirects, scoped CSS in cacheable files, custom elements, a strict hash-based CSP, build-time configuration, self-hosted fonts, images sized to their boxes, SEO and JSON-LD, languages, content link tests, the server's headers and caching whatever the server, and testing on the real domain before the DNS moves. |

## Install

In Claude Code, add the marketplace once, then install the plugins that you want:

```text
/plugin marketplace add JorgeCostaMacia/code-harness
/plugin install principles@jorgecostamacia-code-skills
/plugin install dotnet@jorgecostamacia-code-skills
/plugin install bus@jorgecostamacia-code-skills
/plugin install node@jorgecostamacia-code-skills
```

Then `/skills` lists them. [CHANGELOG.md](CHANGELOG.md) says what an update asks of you, when it asks anything. To update:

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
