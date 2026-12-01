# Layout and plugins

Every skill lives once in this repository. The marketplace groups the skills into a few plugins that a person installs by topic. Those plugins hold no files of their own: they only list the skills that they include.

## Layout

```text
.agents/skills/<skill>/SKILL.md      the skill, with the frontmatter of frontmatter.md
.agents/skills/<skill>/references/   optional: longer material that the skill links to
.claude-plugin/marketplace.json      the plugins and what each one holds
```

Several agents read `.agents/skills/` directly (Cursor among them), so the same skills serve them without the marketplace.

## Plugins

Each plugin is an entry in `.claude-plugin/marketplace.json` with `"source": "./"`, the shared `version`, `author` and `license`, and a `skills` list of skill folders (`./.agents/skills/testing`). It can add `dependencies` on other plugins, such as `dotnet` on `principles`.

The plugins are `principles`, `dotnet`, `bus` and `node`.

## Rules

- **Every skill belongs to exactly one plugin.** A new skill goes into the plugin of its topic, or into a new plugin when no topic fits.
- **The folder name and the skill's `name` are the same.**
- **A file that a skill links to lives inside its own folder**, with a relative link (`references/template.md`). Never link into the folder of another skill: a skill must make sense alone.
- **The README lists every plugin and every skill.** A plugin has the description of its marketplace entry. A skill has one short sentence that says when to use it ("You want to…"). Its frontmatter holds the full description that the agent reads.

## Why

One copy of each skill means that no copy can drift. Plugins by topic keep installs to a few commands.

**Enforced by:** `claude plugin validate .`; the rest is checked in review.
