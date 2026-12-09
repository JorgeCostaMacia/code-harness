# Changelog

Every released version, newest first. Each entry starts with what someone who installs these skills has to do, when there is something, then lists every change that reaches them. Changes to the docs, CI, tests or build alone are not listed. Up to 2.3.0, an entry listed only what to act on, and versions with nothing to act on were not listed.

## [4.2.3](https://github.com/JorgeCostaMacia/code-harness/compare/v4.2.2...v4.2.3) (2026-12-09)


### Fixed

* **build-dotnet:** pin the lowest house-library version in a library ([8e65540](https://github.com/JorgeCostaMacia/code-harness/commit/8e6554045a5c5935e72d7507d92e5bf460153eb9))
* **bus-dotnet:** state the route shape, what context.Transport carries and the schema of WithPostgresDefaults ([8e65540](https://github.com/JorgeCostaMacia/code-harness/commit/8e6554045a5c5935e72d7507d92e5bf460153eb9))
* **bus-kafka-dotnet:** keep the description under 1,024 characters ([8e65540](https://github.com/JorgeCostaMacia/code-harness/commit/8e6554045a5c5935e72d7507d92e5bf460153eb9))
* **bus-rabbitmq-dotnet:** describe the prefetch as a buffer and the instances as the parallelism ([8e65540](https://github.com/JorgeCostaMacia/code-harness/commit/8e6554045a5c5935e72d7507d92e5bf460153eb9))
* **code-style-dotnet:** name the forms that the collection-expression grep misses ([8e65540](https://github.com/JorgeCostaMacia/code-harness/commit/8e6554045a5c5935e72d7507d92e5bf460153eb9))
* **ddd-dotnet:** build the aggregate's validator from the validators it receives ([8e65540](https://github.com/JorgeCostaMacia/code-harness/commit/8e6554045a5c5935e72d7507d92e5bf460153eb9))
* **logging-dotnet:** show IDiagnosticContext for a property on the request line ([8e65540](https://github.com/JorgeCostaMacia/code-harness/commit/8e6554045a5c5935e72d7507d92e5bf460153eb9))
* **logging:** the code that drives the work writes the success line ([8e65540](https://github.com/JorgeCostaMacia/code-harness/commit/8e6554045a5c5935e72d7507d92e5bf460153eb9))
* **testing-dotnet:** name the framework xUnit v4 everywhere ([8e65540](https://github.com/JorgeCostaMacia/code-harness/commit/8e6554045a5c5935e72d7507d92e5bf460153eb9))
* **validation-dotnet:** give a closed list its error code ([8e65540](https://github.com/JorgeCostaMacia/code-harness/commit/8e6554045a5c5935e72d7507d92e5bf460153eb9))

## [4.2.2](https://github.com/JorgeCostaMacia/code-harness/compare/v4.2.1...v4.2.2) (2026-12-08)


### Fixed

* **logging-dotnet:** drop the RequestCrash exception, as http-dotnet 7.0.0 logs RequestFail by level ([#57](https://github.com/JorgeCostaMacia/code-harness/issues/57)) ([fc5f91d](https://github.com/JorgeCostaMacia/code-harness/commit/fc5f91d38fe6815205b32d256b0d069a8fb6bdfa))

## [4.2.1](https://github.com/JorgeCostaMacia/code-harness/compare/v4.2.0...v4.2.1) (2026-12-08)


### Fixed

* **ddd-dotnet:** let a layer that only stores keep every value of the type ([#55](https://github.com/JorgeCostaMacia/code-harness/issues/55)) ([a6a3326](https://github.com/JorgeCostaMacia/code-harness/commit/a6a33262888d4781a9b2c886d4565d962127f4e1))

## [4.2.0](https://github.com/JorgeCostaMacia/code-harness/compare/v4.1.0...v4.2.0) (2026-12-08)


### Added

* **testing-dotnet:** give every test on real infrastructure a timeout ([#53](https://github.com/JorgeCostaMacia/code-harness/issues/53)) ([cdbbc3d](https://github.com/JorgeCostaMacia/code-harness/commit/cdbbc3d4093fda29f312cdc993c574b20d3f9c61))

## [4.1.0](https://github.com/JorgeCostaMacia/code-harness/compare/v4.0.2...v4.1.0) (2026-12-08)


### Added

* **bus:** add the RabbitMQ skill and match the skills to the libraries ([#50](https://github.com/JorgeCostaMacia/code-harness/issues/50)) ([ae2db37](https://github.com/JorgeCostaMacia/code-harness/commit/ae2db375267a192f117c975471fc34a9c3a27c62))

## [4.0.2](https://github.com/JorgeCostaMacia/code-harness/compare/v4.0.1...v4.0.2) (2026-12-03)


### Fixed

* settle the contradictions that the full review found ([#47](https://github.com/JorgeCostaMacia/code-harness/issues/47)) ([7872dea](https://github.com/JorgeCostaMacia/code-harness/commit/7872deae24dd770266a2a31d62bfd35544293374))

## [4.0.1](https://github.com/JorgeCostaMacia/code-harness/compare/v4.0.0...v4.0.1) (2026-12-03)


### Fixed

* release only for changes that reach consumers, and check pull requests to release branches ([#45](https://github.com/JorgeCostaMacia/code-harness/issues/45)) ([7d94c83](https://github.com/JorgeCostaMacia/code-harness/commit/7d94c83e375d7009a34977342aafa97ae4fa05b6))

## [4.0.0](https://github.com/JorgeCostaMacia/code-harness/compare/v3.0.0...v4.0.0) (2026-12-03)


### ⚠ BREAKING CHANGES

* a service and its contracts now version apart, so remove any check that ties the service's major to the contracts' major. Name a new migration `database/migrations/<YYYYMMDDHHmm>-<what-changes>.sql`, sort the migrations by name in the test fixture, and mark a pull request whose migration must run before the deploy as a breaking change that names it. Publish npm prereleases under the dist-tag `dev`.

### Added

* version a service apart from its contracts, and align the skills with release-please ([#43](https://github.com/JorgeCostaMacia/code-harness/issues/43)) ([c03d0f6](https://github.com/JorgeCostaMacia/code-harness/commit/c03d0f66f9cc739babd7f211c8d57f94630d317d))


### Maintenance

* pin github-workflows to v3 ([c5ba532](https://github.com/JorgeCostaMacia/code-harness/commit/c5ba532ab0649f945db4d1a346e9021e8da81129))

## [3.0.0](https://github.com/JorgeCostaMacia/code-harness/compare/v2.3.0...v3.0.0) (2026-12-03)


### ⚠ BREAKING CHANGES

* **build-dotnet:** a service repository drops its VersionPrefix and releases by tag; a read model no longer shares the service's major.

### Added

* **build-dotnet:** version a service by its tag and a read model by its own SemVer, and move to main only ([#39](https://github.com/JorgeCostaMacia/code-harness/issues/39)) ([1987776](https://github.com/JorgeCostaMacia/code-harness/commit/198777612999b512dd1b97f1ca5e71d5087aa787))
* release with release-please, and grow versions as Conventional Commits says ([#40](https://github.com/JorgeCostaMacia/code-harness/issues/40)) ([cc2ad24](https://github.com/JorgeCostaMacia/code-harness/commit/cc2ad24562a605585fc42ccc2c42cc972a9a2c5b))

## 2.3.0

`clean-architecture-dotnet`: each layer that registers services has its own context. `<Module>ApplicationContext` registers the use-case services, `<Module>InfrastructureContext` keeps only the DbContext, the clients and the port implementations, and `Add<Module>Context` calls both. In an existing module, move the `AddScoped<XService>()` calls from the Infrastructure context to a new `Application/<Module>ApplicationContext.cs`.

## 2.1.0

`build-dotnet`: a repository that deploys (a worker, an API) restores from lock files. Add `RestorePackagesWithLockFile` true and `RestoreLockedMode` true when `'$(CI)' == 'true'` to its root `Directory.Build.props`, run `dotnet restore`, commit every `packages.lock.json`, and pass `--locked-mode` to a restore in its Dockerfile. A library, the contracts and a read model keep no lock file.

## 2.0.1

The agents install only from the lockfile, also on your machine (`pnpm install --frozen-lockfile`). When the lockfile does not match `package.json`, they stop and tell you instead of regenerating it. They add or bump a package only when you ask, with the exact version and its age taken from the registry or the feed, never from memory.

## 2.0.0

The skill `pnpm` is now `build-node`, the Node realization of build. Reinstall the `node` plugin, and replace any mention of the `pnpm` skill in your `AGENTS.md` with `build-node`. The `node` plugin adds `code-style-node` (Prettier, ESLint, strict TypeScript) and `testing-node` (Vitest, Playwright, axe), and now depends on `principles`. `astro` is rewritten: it reads environment variables through `astro:env` without `PUBLIC_` names, puts `noindex` on every build that is not in production mode, and no longer covers hosting, going live or consent. `messaging` moved from `bus` to `principles`; an installed `bus` still brings it.

A contracts package or a read model lives in a repository of its own and shares only its major with the service. If your contracts carried the service's full version, keep the major and let the minor and the patch move on their own. The database schema changes only as SQL in `database/`, run by hand by a person with the rights. Remove `UseCollation` and `HasIndex` from your contexts, and do not add EF migrations: they act only when EF creates the database. The indexes live in the schema scripts: one on each id column that queries filter or join on, and a unique index behind each uniqueness rule. Any other index needs a measured plan. The test fixture now runs `database/seed.sql` after the other state scripts, so add it (the fixed rows, or a comment only). An HTTP host sets `RespectRequiredConstructorParameters` to `true` in `ConfigureHttpJsonOptions`, so a request with a missing key fails.

A deploy of an Astro site that is not production builds with `astro build --mode <name>` (for example `--mode development`). Remove any variable that switched indexing: without the mode, the development site is indexable. Move the fixed site data (navigation, address, phone) out of content collections into typed TypeScript modules in `src/data/`.

The Node skills are now the standard for every Node repository, including the ones that exist. Add ESLint with the flat config of `code-style-node`, a `lint` script that CI runs, a `tsconfig.json` that extends the strictest preset (`astro/tsconfigs/strictest` on Astro) with `"types": ["node"]`, `typescript` pinned to `^6` (TypeScript 7 ships no API, so `typescript-eslint` and `astro check` do not run on it yet), and the dependency audit in CI (`audit.level: low` in `pnpm-workspace.yaml`, then `pnpm audit`). Review every `true` in `allowBuilds`: each one is your decision, and most packages do not need their build (`esbuild` does not). A private registry's token goes in the environment, and `.npmrc` reads it (`${NPM_TOKEN}`); remove any committed token.

A log never holds a secret, in any store. Mark each secret field of a request or a message (passwords, tokens, API keys, connection strings) so that the log masks it: `[NotLogged]` from `Destructurama.Attributed` with `.Destructure.UsingAttributes()` in the logger configuration, or a destructuring transform. The payload still goes on the lines of a failure, a retry and a parking, but only to a private log store with restricted access and a defined retention. Without such a store, mark the personal fields too.

State each HTTP API's exposure in the service's `AGENTS.md`: public (internet) or internal (a private network, your own services only), and whether a browser calls it. Without it, the agents ask before they add an endpoint. A public API requires authentication by default, with `AllowAnonymous` only where a comment says why, and has a rate limiter on its public routes. CORS lists explicit origins, and only where a browser calls the API. A 500 never returns the exception's message or its stack trace, only its status and the ids that find it in the logs. Input from outside the service is always validated for shape and size, and a public webhook authenticates its sender.

Kafka: production brokers run over SASL_SSL (`SaslSsl`), and the security protocol comes from each environment's configuration (`SecurityProtocol` in `Bus:Producer`, `Bus:Consumer` and `Bus:Admin`), never from code. A development or test broker may use `Plaintext`.

The agents now stop and ask, or give you the command, where they acted before. They do not publish (`dotnet nuget push`, `pnpm publish`), run DDL or a migration, make a change that moves Kafka topics or consumer groups, replay a parked message, or reset or move offsets. They do not add an exception to the release-age wait, suppress an audit advisory, or add `true` to `allowBuilds`: they propose it with its reason, and you decide. `build-node` no longer asks the agent to run the pnpm codemod: it gives you the command.

## 1.0.0

The skills for how code is written come from [agent-harness](https://github.com/JorgeCostaMacia/agent-harness). Up to its 2.2.0, each skill was a plugin of its own (`solid`, `ddd-dotnet`, `pnpm`…). Uninstall those plugins of `jorgecostamacia-agent-skills`, add this marketplace (`/plugin marketplace add JorgeCostaMacia/code-harness`) and install the plugins that hold the skills you use: `principles`, `dotnet`, `bus` and `node`. The skills keep their names. The Markdown style skill (`code-style-md`) stays in agent-harness.
