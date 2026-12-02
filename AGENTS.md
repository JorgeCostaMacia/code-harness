# code-harness

A Claude Code plugin marketplace: skills for how code is written. Every skill lives once in `.agents/skills/`, and the marketplace groups the skills into plugins by topic.

## Always

- **Workflow:** this repository follows the `git-workflow` skill of [agent-harness](https://github.com/JorgeCostaMacia/agent-harness) for every branch, pull request, release and tag. `main` is the default branch and holds what is released, because Claude Code installs the marketplace from it. Every pull request names its base.
- **Push:** this repository's settings make `git push` ask first, and the person can deny it. If the push is denied, do every local step, then give the person the exact `git push` command.
- **Commits:** with the identity that git already has for this repository, in the format of the `git-commit` skill.
- **Markdown:** every doc and every `SKILL.md` body follows the `markdown` skill, one paragraph per line. A `SKILL.md` frontmatter is YAML, and its folded `description` is wrapped as YAML.
- **Check before a pull request:** `pnpm install --frozen-lockfile`, then `pnpm run validate` (`claude plugin validate .` with the CLI that `pnpm-lock.yaml` pins). CI runs it on every pull request too (the `claude-plugin / Validate` check), so run it locally first.

## Docs

Read only the one that the task needs.

| Doc | Read it when |
| --- | --- |
| [docs/skills/frontmatter.md](docs/skills/frontmatter.md) | You write or change a `SKILL.md` frontmatter: `name`, `description`, `disable-model-invocation`. |
| [docs/skills/kinds.md](docs/skills/kinds.md) | You decide whether a skill is generic, a stack skill (`-dotnet`, `-node`) or a framework skill (`astro`), its dependencies, and what it may name. |
| [docs/skills/plugins.md](docs/skills/plugins.md) | You add a skill, or change which plugin holds what. |
| [docs/releases.md](docs/releases.md) | You cut a release or touch a plugin version. |

## Skills this repository uses

All but one are in [agent-harness](https://github.com/JorgeCostaMacia/agent-harness). Read each one from its file there, `.agents/skills/<name>/SKILL.md`. An installed plugin can hold an older version.

- `git-workflow`: branches, pull requests, releases and tags.
- `git-commit` and `create-pull-request`: commit messages and pull request bodies.
- `changelog`: when a version needs a `CHANGELOG.md` entry.
- `simplified-technical-english`: every English text in the repository.
- `markdown`: the docs and every `SKILL.md` body.
- `create-rule`: when a convention of this repository should become a check, and the shape of the docs in `docs/`.
- `skill-creator` (from Anthropic, not from agent-harness): to write or change a skill and its `description`. Where it disagrees with `docs/skills/frontmatter.md`, the doc wins.
