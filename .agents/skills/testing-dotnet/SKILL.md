---
name: testing-dotnet
description: >-
  The .NET realization of the testing principles (see the `testing` skill for
  the why). Use when creating or reviewing .NET test projects or tests:
  xUnit v4 on Microsoft.Testing.Platform, test project layout and shared
  test props, InternalsVisibleTo, test naming, cancellation tokens in tests
  (xUnit1051), Testcontainers fixtures, collections and timeouts, building the test
  database from the repository's own scripts, test-data helpers, the host
  composition test, WebApplicationFactory host tests with hand-written fakes,
  and running the suites. It encodes the stack, the layout, the fixture
  patterns and the conventions that keep suites deterministic.
---

# Testing in .NET

The .NET *how* of `testing` (load it for the *why*). xUnit v4 (the `xunit.v3` package, 4.x) is the framework; doubles are hand-written fakes — no mocking library.

## The stack

- **xUnit v4** (the `xunit.v3` package, 4.x, plus `xunit.runner.visualstudio` for IDE discovery) on **Microsoft.Testing.Platform** v2, which the root `global.json` selects as the test runner (see `build-dotnet`).

  A test project is an executable (`<OutputType>Exe</OutputType>`), so every suite can also run on its own.
- **Testcontainers** for real infrastructure (`Testcontainers.PostgreSql`, `.MariaDb`, `.Kafka`…), **`Microsoft.AspNetCore.Mvc.Testing`** for HTTP hosts, and **`Microsoft.AspNetCore.TestHost`** for a library, which has no `Program` (see *HTTP hosts*).
- Versions through Central Package Management like everything else; a test `.csproj` lists packages without versions.

## Layout

- `test/<Project>.Tests/` — one test project per production project, its folders mirroring the production tree (`Domain/`, `Application/`…). An API whose modules are endpoints only has instead one suite for the host, with a file per endpoint (`Endpoints/<Module>EndpointTests.cs`). **One file per unit**: `<Unit>Tests.cs`, a `public sealed class <Unit>Tests`. A suite that needs real infrastructure (a broker, a database) can be a project of its own, `test/<Project>.IntegrationTests/`, so the unit suite runs without Docker. A project with nothing to test on its own (a marker, a base type that another package tests) has no suite.
- `test/<Project>.Tests/Support/` — fixtures, test-data helpers and fakes, next to the tests that use them.
- `test/Directory.Build.props` — the configuration every test project shares. It imports the root props (and inherits `IsPackable` false from them), sets `IsPublishable` false and `OutputType` `Exe`, and references `xunit.v3` and the runner. It also adds `<Using Include="Xunit" />` and copies whatever the suites run against (the schema scripts) to the output. If every suite needs a helper, compile it in with `<Compile Include="…\Shared\X.cs" Link="Shared\X.cs" />`; do not copy it into each project.
- The production project exposes its internals to its own suites only: `<InternalsVisibleTo Include="<Project>.Tests" />`. A library also opens them to the packages of the same repository that release with it, and to their suites. The domain stays `internal`; nothing becomes public for a test's sake.
- The test namespace shadows the aggregate the way the module's does (`Shop.Pedidos.Tests` against the type `Pedidos`). So a test file that needs the type aliases it once: `using PedidosAggregate = Shop.Pedidos.Domain.Pedidos;`.

## Names

`Method_StateUnderTest_ExpectedBehavior`, the method being the unit's public entry point: `Extract_WithoutADate_ReturnsTheCountOfTheTable`, `Load_WithAnEmptyCorrelationId_ThrowsValidationExceptionAndDeactivatesNothing`. One act per test: an "And" joining two acts is two tests; one joining facets of a single outcome (`Load_WithNoIds_ReturnsEmptyAndDeactivatesNothing`) is one.

## Cancellation

Pass **`TestContext.Current.CancellationToken`** to every async call a test makes — the run's own token, so an aborted run stops its queries. Analyzer **xUnit1051** flags a call that omits it (an error under `TreatWarningsAsErrors`).

xUnit1051 only sees calls written in a test method. A helper that calls the code under test takes the token as a **required** parameter (no `= default`) and passes it on. Otherwise, propagation stops silently at exactly the seam that every test goes through. The token is required and **last**, so such a helper has no optional parameter. C# puts the optionals after every required one (`CS1737`), and the token does not move. That is CA1068's rule, which the repository holds by convention: the gates don't enforce it. Variation lives in the mother instead — see *Test data*.

## Integration tests on real infrastructure — Testcontainers

```csharp
public sealed class PostgreSqlFixture : IAsyncLifetime
{
    // the image tag that production runs: take it from the repository (its AGENTS.md or its deploy files)
    private readonly PostgreSqlContainer _container = new PostgreSqlBuilder("postgres:<tag>").Build();

    public async ValueTask InitializeAsync()
    {
        await _container.StartAsync(TestContext.Current.CancellationToken);

        await using XContext context = NewContext();
        foreach (string script in new string[] { "schema.sql", "tables.sql", "indexes.sql", "seed.sql" })
        {
            string sql = await File.ReadAllTextAsync(
                Path.Combine(AppContext.BaseDirectory, "database", script),
                TestContext.Current.CancellationToken);
            await context.Database.ExecuteSqlRawAsync(sql, TestContext.Current.CancellationToken);
        }

        // The migrations run after the state, in name order: the date prefix (202612031600-…) keeps the order they were written in.
        string migrations = Path.Combine(AppContext.BaseDirectory, "database", "migrations");
        if (Directory.Exists(migrations))
        {
            foreach (string script in Directory.GetFiles(migrations, "*.sql")
                .Order(StringComparer.Ordinal))
            {
                string sql = await File.ReadAllTextAsync(script, TestContext.Current.CancellationToken);
                await context.Database.ExecuteSqlRawAsync(sql, TestContext.Current.CancellationToken);
            }
        }
    }

    public async ValueTask DisposeAsync() => await _container.DisposeAsync();

    internal XContext NewContext()
        => new XContext(new DbContextOptionsBuilder<XContext>()
            .UseNpgsql(_container.GetConnectionString())
            .Options);

    internal async Task ResetAsync()
    {
        await using XContext context = NewContext();
        await context.XRepository.ExecuteDeleteAsync(TestContext.Current.CancellationToken);
    }
}

[CollectionDefinition(nameof(PostgreSqlCollection))]
public sealed class PostgreSqlCollection : ICollectionFixture<PostgreSqlFixture>;
```

- **The schema comes from the repository's own scripts**, never from `EnsureCreated`: the state scripts, then `database/migrations/` in name order (see `efcore-dotnet`). `test/Directory.Build.props` copies the scripts to the output. `EnsureCreated` would build whatever the model says, so a mapping that drifted from the real tables would still pass. A new column goes into the model and the script together.
- **One container per collection**: the fixture is an `ICollectionFixture`, each test class carries `[Collection(nameof(PostgreSqlCollection))]` and takes the fixture in its constructor. xUnit runs a collection's classes one at a time, so the fixture starts the container once and the classes share it safely. Where each class must have a broker or a store of its own (a library's integration suite, whose classes change the broker's state), the fixture is an `IClassFixture` instead, and the classes run in parallel. A suite whose tests share process-wide state runs in a collection with `DisableParallelization = true`.
- **Each test resets what it uses** (`ResetAsync`, through `ExecuteDeleteAsync` — no raw SQL) and seeds its own data, so counts and slices are exact.
- **A fresh context per step** (`NewContext()`): the Arrange, the Act and the Assert each use their own. Then the change tracker never answers a question that the database should answer.
- **Mirror the host's process-wide switches** in `InitializeAsync` (an `AppContext.SetSwitch` the host's `Program` sets), or the suite runs under different rules than production.
- **Every test on real infrastructure has a timeout**: `[Fact(Timeout = TestTimeout.Milliseconds)]`, with one `internal static class TestTimeout` per suite and the reason for its value in its comment. The value is above the longest wait that a test sets itself, so that wait fails first with its own message; three minutes is the usual value. A test that hangs then fails with its name and the run goes on, instead of the CI job ending at its own limit with no log. A unit test has no timeout.
- A test with a timeout uses `TestContext.Current.CancellationToken` in its own body (xUnit1069): it passes the token to its helpers, as *Cancellation* says. Do not silence xUnit1069.
- Docker must be running; the suites start their own containers.

## Test data

A static `<Unit>TestDatabase` (or mother) in `Support/` gives the Arrange its vocabulary:

- the **canonical values** every seeded row carries: an instant, a seeded and a changed value of the field under test. A test can place its input before or after them;
- **`Entity(id, …)`** — one valid row, the module's **one** list of literals, with optional parameters only for the axes that tests vary. A test names them at the call site (`Entity(4, metaActive: false)`), so a reader sees what the test varies and nothing else. Each one defaults to the **seeded** value, never to null: absence reaches a test only when it writes it (`Entity(1, estado: null)`). Those parameters are the builder `testing` describes, without a fluent type. **`Rows(count)`** for slices asserted by id;
- built through **`From`**, not `Create`, so a seeded row never trips a field rule unrelated to the test;
- a service whose arguments **are the aggregate's fields** (a load with fifty of them) gets a helper that unpacks the aggregate the mother built. For example, `Load(service, payload, cancellationToken)` calls `service.Load(payload.Id, payload.Estado?.Value, …, cancellationToken)`. The literals live once, in `Entity`, and a new field is one optional parameter there: no overload, no test touched. If the list is short, the test calls the service directly. A long list that is *not* an aggregate takes a test-side parameter object (`init` properties defaulting to the seeded values). A helper that takes the token and bare axes keeps them all required. If some tests need a variation, add an overload that delegates to the full one: an optional cannot precede the token.

## Convention tests

A rule that holds for every type of a kind is one test over the assembly (see `testing`), not a file per type:

- **Every value object declares its four factories** — `Domain/<Module>ValueObjectsTests.cs`, a `[Theory]` whose `MemberData` lists the module's `IValueObject` types. It has one case per type, so a failure names the VO. For each type, `GetMethod(name, BindingFlags.Public | BindingFlags.Static | BindingFlags.DeclaredOnly)` finds `From`, `FromOrNull`, `Create` and `CreateOrNull` **on the type itself**, and each returns the type. `DeclaredOnly` is the point: an inherited factory is the base's, and it answers wrongly. The same file pins the layer's `Convert` policy for the kind that has one. It calls `From("  x  ")` on every string VO: a layer that keeps the source's text keeps the value as is, and any other layer trims it. A VO with a rule or a `Convert` of its own keeps its own file beside it.
- **Every exception carries a distinct code** — in the host's suite, which references every module. The test constructs each type that derives `DomainException` through its convenience constructor (an empty failure list where it takes one). It reads each `AggregateCode` and asserts that the set has no duplicates. Solution-wide on purpose: a generator copies a code across modules.

## Time

When the code reads the clock itself, assert against a window: capture `DateTime.UtcNow` before and after the call and check the stamped instant falls inside. To prove *ordering* against the store — "stamped before it read" — record with a `DbCommandInterceptor` when each query reached the server. Override `ReaderExecutingAsync` and `ScalarExecutingAsync`, and add the interceptor in `NewContext()`. Then compare with the last read.

## The composition test

The host has one test that builds its container the way production does, against fake settings, with both checks on:

```csharp
[Fact]
public void AddBuilder_ComposesAValidContainer()
{
    HostApplicationBuilderSettings settings = new HostApplicationBuilderSettings { DisableDefaults = true };
    HostApplicationBuilder builder = Host.CreateApplicationBuilder(settings);
    builder.Configuration.AddInMemoryCollection(_settings);

    builder.AddBuilder();

    ServiceProviderOptions options = new ServiceProviderOptions { ValidateOnBuild = true, ValidateScopes = true };
    using ServiceProvider provider = builder.Services.BuildServiceProvider(options);
}
```

In an API, `AddBuilder` extends `WebApplicationBuilder`: build it with `WebApplication.CreateBuilder(new WebApplicationOptions())` instead, and the rest stays the same.

This test catches a registration that does not resolve, or a scoped service that a singleton captures, before a deploy. It also lets thin adapters go without tests of their own (see `testing`).

## HTTP hosts — through the real pipeline

- A `WebApplicationFactory<Program>` subclass, shared through an `ICollectionFixture`: one host for every endpoint suite, not one per class.
- A library has no `Program`: its test builds a minimal `WebApplication` with `builder.WebHost.UseTestServer()` (`Microsoft.AspNetCore.TestHost`), maps the endpoints that the test needs, and calls it through `GetTestClient()`.
- A test host whose logs can be large (a big body, a long payload) calls `builder.Logging.ClearProviders()`, so the console logger does not slow the run or fill its output.
- Replace the outbound ports with **hand-written fakes** in `ConfigureTestServices` (`services.AddSingleton<IBus>(Bus)`). The fake records what the code published, and the test asserts on it.
- Test the endpoints through the host: routing, binding, authentication, the exception handler and the request log all run as in production.

## Running

`dotnet test` runs the suites through Microsoft.Testing.Platform, once per target framework: a multi-target suite needs the runtime of each target (the .NET 10 runtime next to the .NET 11 SDK). Run one suite with `dotnet test --project test/<Project>.Tests`, and one class with `-- --filter-class <Namespace>.<Class>`. `--logger` is a VSTest option, and MTP refuses it (`MTP0001`). Each built suite is also an executable: when a machine's `dotnet test` discovers nothing, run `test/<Project>.Tests/bin/<Configuration>/<tfm>/<Project>.Tests` directly (`<Project>.Tests.exe` on Windows, or `dotnet <Project>.Tests.dll` on any system) — same tests, same exit code.
