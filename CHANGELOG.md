# Changelog

What someone who installs these skills has to act on, newest first. Versions that only refined what a skill says are not listed.

## 1.0.0

The skills for how code is written come from [agent-harness](https://github.com/JorgeCostaMacia/agent-harness), where they were the `principles`, `dotnet` and `node` plugins up to 2.2.0. Add this marketplace (`/plugin marketplace add JorgeCostaMacia/code-harness`), install the plugins of the skills that you use, and uninstall `principles`, `dotnet` and `node` of `jorgecostamacia-agent-skills`. The skills keep their names. `messaging`, `bus-dotnet` and `bus-kafka-dotnet` are now in the `bus` plugin, which depends on `dotnet`. `code-style-md` stays in agent-harness.
