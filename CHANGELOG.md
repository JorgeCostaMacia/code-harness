# Changelog

What someone who installs these skills has to act on, newest first. Versions that only refined what a skill says are not listed.

## 2.0.0

The skill `pnpm` is now `build-node`, the Node realization of build. Reinstall the `node` plugin, and replace any mention of the `pnpm` skill in your `AGENTS.md` with `build-node`. The `node` plugin adds `code-style-node` (Prettier, ESLint, strict TypeScript) and `testing-node` (Vitest, Playwright, axe), and now depends on `principles`. `astro` is rewritten: it reads environment variables through `astro:env` without `PUBLIC_` names, puts `noindex` on every build that is not in production mode, and no longer covers hosting, going live or consent. `messaging` moved from `bus` to `principles`; an installed `bus` still brings it.

A contracts package or a read model lives in a repository of its own and shares only its major with the service. If your contracts carried the service's full version, keep the major and let the minor and the patch move on their own. The database schema changes only as SQL in `database/`, run by hand by a person with the rights: the skills no longer ask for `UseCollation`, `HasIndex` or EF migrations. `build-node` no longer asks the agent to run the pnpm codemod: it gives you the command.

## 1.0.0

The skills for how code is written come from [agent-harness](https://github.com/JorgeCostaMacia/agent-harness). Up to its 2.2.0, each skill was a plugin of its own (`solid`, `ddd-dotnet`, `pnpm`…). Uninstall those plugins of `jorgecostamacia-agent-skills`, add this marketplace (`/plugin marketplace add JorgeCostaMacia/code-harness`) and install the plugins that hold the skills you use: `principles`, `dotnet`, `bus` and `node`. The skills keep their names. The Markdown style skill (`code-style-md`) stays in agent-harness.
