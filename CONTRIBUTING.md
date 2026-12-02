# Contributing

This repository is a Claude Code plugin marketplace. Every skill lives once in `.agents/skills/`, and the marketplace groups the skills into plugins by topic. The conventions are in [`docs/`](docs), one file each. [`AGENTS.md`](AGENTS.md) lists them and says when each one applies.

## Add a skill

1. Decide whether it is generic, a stack realization (`-dotnet`, `-node`) or a framework skill such as `astro`: [docs/skills/kinds.md](docs/skills/kinds.md).
2. Create `.agents/skills/<name>/SKILL.md`, with a `references/` folder if it needs one: [docs/skills/plugins.md](docs/skills/plugins.md).
3. Write the frontmatter: [docs/skills/frontmatter.md](docs/skills/frontmatter.md).
4. Add its path to the `skills` of the plugin of its topic in `.claude-plugin/marketplace.json`. Add its row to the README table of that plugin: one short sentence that says when to use it. When the plugin's description lists what the plugin holds, update it in `marketplace.json` and in the README plugin table too.

## Check the marketplace

```bash
pnpm install --frozen-lockfile
pnpm run validate
```

`pnpm run validate` runs `claude plugin validate .` with the Claude Code CLI that `pnpm-lock.yaml` pins. The package's postinstall stays denied (`allowBuilds` in `pnpm-workspace.yaml`), so the script runs the CLI through its `cli-wrapper.cjs`. A new CLI version is a dependency update: pick one at least 3 days old. Dependabot (`.github/dependabot.yml`) proposes the updates of the lockfile and of the workflows, with the same 3-day wait.

## Formatting

UTF-8, LF, two-space indent (see `.editorconfig`). Write Markdown as the `markdown` skill says: one paragraph per line, never wrapped by hand.

## Test locally

```text
/plugin marketplace add ./
/plugin install <plugin>@jorgecostamacia-code-skills
```
