# Review levels

How hard a pull request in this repository is to review. The highest level that any criterion reaches is the level of the pull request.

## High

Something changes for everyone who has the plugins installed.

- A rule changes in a way that can break code that already follows it: a layer, a naming rule, a build gate, a messaging guarantee.
- The marketplace manifest, the plugin versions or the release process change.

## Medium

A new skill, or an existing skill that changes what it tells the agent to do.

- A new skill or plugin.
- A change of rules inside an existing skill.
- A new convention in `docs/`.

## Low

Nothing changes in what an agent does.

- Wording, examples, typos, links in a skill or a doc.
- README, CONTRIBUTING or assets.
