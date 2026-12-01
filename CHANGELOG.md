# Changelog

What someone who installs these skills has to act on, newest first. Versions that only refined what a skill says are not listed.

## 2.0.0

The skill `pnpm` is now `build-node`, the Node realization of build. Reinstall the `node` plugin, and replace any mention of the `pnpm` skill in your `AGENTS.md` with `build-node`. The `node` plugin adds `code-style-node` (Prettier, ESLint, strict TypeScript) and `testing-node` (Vitest, Playwright, axe), and now depends on `principles`. `astro` is rewritten: it reads environment variables through `astro:env` without `PUBLIC_` names, puts `noindex` on every build that is not in production mode, and no longer covers hosting, going live or consent. `messaging` moved from `bus` to `principles`; an installed `bus` still brings it.

A contracts package or a read model lives in a repository of its own and shares only its major with the service. If your contracts carried the service's full version, keep the major and let the minor and the patch move on their own. The database schema changes only as SQL in `database/`, run by hand by a person with the rights. Remove `UseCollation` and `HasIndex` from your contexts, and do not add EF migrations: they act only when EF creates the database. The indexes live in the schema scripts: one on each id column that queries filter or join on, and a unique index behind each uniqueness rule. Any other index needs a measured plan. The test fixture now runs `database/seed.sql` after the other state scripts, so add it (the fixed rows, or a comment only). An HTTP host sets `RespectRequiredConstructorParameters` to `true` in `ConfigureHttpJsonOptions`, so a request with a missing key fails.

A deploy of an Astro site that is not production builds with `astro build --mode <name>` (for example `--mode development`). Remove any variable that switched indexing: without the mode, the development site is indexable. Move the fixed site data (navigation, address, phone) out of content collections into typed TypeScript modules in `src/data/`.

The Node skills are now the standard for every Node repository, including the ones that exist. Add ESLint with the flat config of `code-style-node`, a `lint` script that CI runs, a `tsconfig.json` that extends the strictest preset (`astro/tsconfigs/strictest` on Astro), and the dependency audit `pnpm audit --audit-level=low` in CI. Review every `true` in `allowBuilds`: each one is your decision, and most packages do not need their build (`esbuild` does not). A private registry's token goes in the environment, and `.npmrc` reads it (`${NPM_TOKEN}`); remove any committed token.

The agents now stop and ask, or give you the command, where they acted before. They do not publish (`dotnet nuget push`, `pnpm publish`), run DDL or a migration, make a change that moves Kafka topics or consumer groups, replay a parked message, or reset or move offsets. They do not add an exception to the release-age wait, suppress an audit advisory, or add `true` to `allowBuilds`: they propose it with its reason, and you decide. `build-node` no longer asks the agent to run the pnpm codemod: it gives you the command.

## 1.0.0

The skills for how code is written come from [agent-harness](https://github.com/JorgeCostaMacia/agent-harness). Up to its 2.2.0, each skill was a plugin of its own (`solid`, `ddd-dotnet`, `pnpm`…). Uninstall those plugins of `jorgecostamacia-agent-skills`, add this marketplace (`/plugin marketplace add JorgeCostaMacia/code-harness`) and install the plugins that hold the skills you use: `principles`, `dotnet`, `bus` and `node`. The skills keep their names. The Markdown style skill (`code-style-md`) stays in agent-harness.
