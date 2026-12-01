# Skill frontmatter

Every `SKILL.md` starts with a YAML frontmatter that holds `name`, `description` and, only for a skill that changes things before it asks, `disable-model-invocation: true`. Nothing else: author, license and version are in the plugin entries of `.claude-plugin/marketplace.json`.

```markdown
---
name: testing-dotnet
description: >-
  The .NET realization of the testing principles: xUnit v3 on
  Microsoft.Testing.Platform, the test project layout, and running the suites.
  Use when writing or reviewing .NET tests.
---
```

## Rules

- **`name`** is the name of the skill's folder in `.agents/skills/`: lowercase letters, digits and hyphens, 1 to 64 characters, no hyphen at the start, at the end or twice in a row.
  - A skill that **describes how things are done** has its subject as name, a noun: `testing`, `ddd`, `messaging`. A family shares its prefix (`efcore-dotnet`, `efcore-postgres-dotnet`).
  - A stack realization adds the stack, its runtime, as a suffix: `testing-dotnet`, `testing-node`.
  - A skill that **does something** when someone invokes it has its action as name, verb then object, as in agent-harness (`create-plan`).
- **`description`** says what the skill does and when to use it, with the words that a person would say ("add a value object", "map this column"). The agent picks skills by this text alone, so a vague description is a skill that never runs. Keep it at 1,024 characters or fewer (the agentskills.io limit), as a folded block (`>-`) wrapped like YAML.
- **`disable-model-invocation: true`** only for a skill whose first steps change things without a question to the person. Then only the person can start it. A skill that only states how something is done leaves the field out.

## Why

The name ties the folder, the plugin and the `/name` command together, so none of them drifts. The description is the only thing that the agent reads before it decides to load a skill.

**Enforced by:** not enforced; checked in review.
