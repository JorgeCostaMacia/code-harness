# Generic skills and stack skills

This repo keeps two kinds of skill apart on purpose. A **generic** skill states principles, or how to use a tool or a process, for any stack. A **stack** skill (`-dotnet`, `-node`) is how one stack realizes a generic skill. The stack is the runtime, not a framework. A **framework** skill (`astro`) is how a project of one stack uses a framework.

## Rules

- A generic skill never names a stack skill, a framework skill, or a type of a stack. It names another generic skill only when it cannot be understood without it. Prefer to say where the answer comes from (the repo's `AGENTS.md`, its workflow), so each skill stands alone.
- A `-dotnet` skill goes in the `dotnet` plugin, which depends on `principles`. Its installation then brings the principles that it builds on. The bus skills are the one exception: see the `bus` rule below.
- A `-dotnet` skill with no generic counterpart (`build-dotnet`, `code-style-dotnet`, `efcore-dotnet`, `efcore-postgres-dotnet`, `bus-kafka-dotnet`) can name other `-dotnet` skills.
- A `-node` skill goes in the `node` plugin, which depends on `principles`, by the same rule as a `-dotnet` skill. A `-node` skill can name the principle skill it realizes (`testing-node` names `testing`) and other `-node` skills.
- A framework skill goes in the plugin of its stack (`astro` in `node`) and builds on that stack's skills: it names them and adds only what the framework changes (`astro` adds its test setup to `testing-node`). A `-node` skill names no framework skill; it says that a framework's skill adds the rest.
- The `bus` plugin holds the .NET realization of messaging (the JorgeCostaMacia.Bus family and its transports) and depends on `dotnet`. The messaging principles are in `principles`, like every generic skill.
- A library's README describes the library's mechanics (what a `JorgeCostaMacia.*` package does inside). A skill says how the code uses the library.

## Why

A generic skill that names a stack, or another skill, breaks as soon as a repo uses a different stack or workflow. When principles and realizations stay apart, a new stack adds its realizations and does not touch the principles.

**Enforced by:** not enforced; checked in review.
