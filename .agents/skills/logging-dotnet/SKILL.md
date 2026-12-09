---
name: logging-dotnet
description: >-
  The .NET realization of the logging principles (see the `logging` skill for
  the why) — Serilog is the accepted coupling. Use when writing or reviewing
  ANY log statement in .NET (ILogger calls, LogInformation/Warning/Error),
  pushing properties into the log context, adding logging to handlers,
  services, consumers or jobs, or configuring Serilog. It encodes: the
  message as GetType().Name, LogContext.PushProperty for single statements
  and one PushProperties helper per class when the same set serves several,
  destructureObjects for payloads, secret fields marked for masking
  ([NotLogged] or a destructuring transform), the exception as LogError's
  first argument, correlation properties in every scope, the
  JorgeCostaMacia.Serilog pipeline packages, a 500 with only its status
  and the ids that find it in the log, and minimum levels set in
  configuration.
---

# Logging in .NET (Serilog)

The .NET *how* of `logging` (load it for the *why*). **Serilog is the accepted core coupling** — not wrapped, not replaced. Code logs through an injected `ILogger<T>`; Serilog is the provider behind it.

**The libraries:** the baseline (`JorgeCostaMacia.Serilog`) lives in [serilog-dotnet](https://github.com/JorgeCostaMacia/serilog-dotnet), and the HTTP request and exception logging (`JorgeCostaMacia.Http.Serilog`, `JorgeCostaMacia.Http.Exception.Serilog`) in [http-dotnet](https://github.com/JorgeCostaMacia/http-dotnet). How they work inside is their READMEs'; this skill is how the code logs.

## The message

```csharp
_logger.LogInformation(GetType().Name);
```

The class's own name is the grouping key: fixed, unique, and never typed by hand. Use a literal (`"UserLoad"`) only where one class logs more than one event. The literal is the event's name in PascalCase, with no spaces and no full stop (`"ProducerFailed"`, `"RequestEnd"`). So every message, a class name or a literal, has one shape in the log store. If a library wraps a framework whose events already have names, it keeps those names (`JobToBeExecuted`, Quartz's own callbacks).

- No interpolation (`$"…"`), no `{Placeholder}` templates. Serilog keeps the template and its properties apart, but the store groups on the rendered line. The value of a placeholder lands in that line (see `logging`).
- Failure: `_logger.LogError(exception, GetType().Name)` — **the exception is the first argument**, so Serilog captures it structured. The message is the same as on the success path; the level tells them apart. The libraries do the same with their failure events: the HTTP exception handler logs `RequestFail` at Warning for an expected exception and at Error for any other, and the bus logs `HandlerFailed` at Warning or Error.
- Levels keep `logging`'s names through `ILogger` (`Information`, `Warning`, `Error`, `Critical`). Serilog writes `Critical` as `Fatal`. It is the same level, so a `MinimumLevel` of `Fatal` in configuration is `Critical` in code.

## Properties — through the log context

Push every property into `Serilog.Context.LogContext` around the statement. The line carries every property that the context holds when Serilog writes the line.

**One log statement — push each property in its own `using`:**

```csharp
using (LogContext.PushProperty("PageSize", context.Message.PageSize))
using (LogContext.PushProperty("Commands", commands.Count))
using (LogContext.PushProperty("AggregateId", context.Message.AggregateId))
using (LogContext.PushProperty("CorrelationId", context.Message.AggregateCorrelationId))
{
    _logger.LogInformation(GetType().Name);
}
```

It reads at a glance, and a generated handler stays uniform with every other.

**The same set in several statements — one `PushProperties` helper per class**, so the list lives once and the statements cannot drift apart. Today only the libraries' own loggers log several lines with one set, and the bus's logger does it this way. An application class logs one line:

```csharp
private static IDisposable PushProperties(
    UserLoadRequest request,
    Guid correlationId
)
    => LogContext.Push(
        new PropertyEnricher("AggregateId", request.AggregateId),
        new PropertyEnricher("CorrelationId", correlationId),
        new PropertyEnricher("UserId", request.UserId),
        new PropertyEnricher("Request", request, destructureObjects: true));
```

```csharp
using (PushProperties(request, correlationId))
{
    _logger.LogInformation(GetType().Name);
}
```

- `PropertyEnricher` lives in `Serilog.Core.Enrichers`; `LogContext.Push` takes them all and returns one disposable.
- **`destructureObjects: true`** for a complex payload — logged as a structured object, not its `ToString()`.
- **Mark every secret field so that the log masks it.** This is the rule, not an option: a secret never reaches a line, in any store (see `logging`). The marks act only on an object that the log destructures (`destructureObjects: true`); the raw body of an HTTP request or a bus message is text, and they do not reach it (see *HTTP hosts* and *Bus hosts*). A secret field of a payload that the code logs (a password, a token, an API key, a connection string) carries `[NotLogged]` or `[LogMasked]` from `Destructurama.Attributed`, and the host's logger configuration adds `.Destructure.UsingAttributes()`. For a type that you cannot mark, the host registers a destructuring transform (`.Destructure.ByTransforming<T>(…)`) that leaves the secret out. Without one of the two, `destructureObjects: true` logs every field. A project without a private log store marks the personal fields the same way.
- **`AggregateId` and `CorrelationId` in every scope**, under those names, so every service's lines join on them.
- If another library in the project ships its own `LogContext`, alias Serilog's: `using LogContext = Serilog.Context.LogContext;`.

## Wiring — the host

Every host registers Serilog the same way, in its `ProgramBuilder`:

```csharp
if (builder.Environment.IsDevelopment())
{
    Serilog.Debugging.SelfLog.Enable(Console.Error);   // Serilog's own errors (a broken sink, a bad config)
}

builder.Services.AddSerilog((services, config) => config
    .ReadFrom.Configuration(builder.Configuration)      // levels, overrides and sinks from appsettings
    .WithDefaults());                                   // JorgeCostaMacia.Serilog
```

A host that uses EF Core passes the destructurer of `DbUpdateException` (`Serilog.Exceptions.EntityFrameworkCore`): `.WithDefaults(new DbUpdateExceptionDestructurer())`. Without it, a failed save writes every tracked entity into the line, more than 1 MB for one batch.

`WithDefaults()` (`JorgeCostaMacia.Serilog.Infrastructure`) adds what every line needs: `FromLogContext`, the thread and process ids, structured exception details, and the entry assembly's `Version` and `Application`. Without `FromLogContext`, no pushed property reaches the line. Don't re-add those enrichers by hand; anything a service needs on top is configuration, or a destructurer passed to `WithDefaults`. `Version` and `Application` are reserved names: a property of your own with one of those names replaces the value on its line.

### HTTP hosts

The request and exception logging come from `JorgeCostaMacia.Http.Serilog` and `JorgeCostaMacia.Http.Exception.Serilog`:

```csharp
// ProgramBuilder
builder.Services.Configure<ForwardedHeadersOptions>(o => o.WithDefaults()); // only behind a proxy that terminates TLS
builder.Services.AddProblemDetails(o => o.WithDefaults());     // required: without it the host fails at start
builder.Services.AddExceptionHandler<ExceptionHandler>();      // only logs the exception; the status-code mapping answers

// ProgramApplication — order matters
app.UseForwardedHeaders();                                      // first, only behind a proxy that terminates TLS
app.UseBodyBufferMiddleware();                                  // lets the request body be read for the log
app.UseEnrichRequestMiddleware();                               // pushes the request's properties around the rest
app.UseSerilogRequestLogging(options => options.WithDefaults());
app.UseExceptionHandler(new ExceptionHandlerOptions().WithDefaultStatusCodes());
app.UseStatusCodePages();
app.UseRouting();
app.UseAuthentication();
app.UseEnrichAuthenticationMiddleware();                        // pushes the authenticated user
app.UseAuthorization();
```

**The request log wraps the exception handler and authorization**. Then it logs a failed request with the status it really got (400, 500), and it logs a refused one (401, 403) too. If the request log is inside the exception handler, it logs every failure as a 500. The request log carries the status and the properties that the middlewares pushed around it; what an endpoint pushes in its own scope does not reach it. So the endpoint writes its own success line (see `logging`). A middleware after the request log that must put a property on the request line too sets it on Serilog's `IDiagnosticContext` as well as in the `LogContext` (`IDiagnosticContext.Set("Tenant", tenant)`); the README of `JorgeCostaMacia.Http.Serilog` shows it.

- **Forwarded headers come first** when the host is behind a proxy that terminates TLS (`JorgeCostaMacia.Http.ForwardedHeaders`). Then the request log records the client's address and scheme, not the proxy's. The defaults trust only the loopback and Docker's default bridge; a proxy at another address goes in `KnownProxies`.
- **The request body goes only to a private log store**, like every payload (see `logging`). The HTTP logging library logs no header but `User-Agent` and `X-Request-ID`, so `Authorization` and `Cookie` never reach a line. It reads a text body only, up to 1 MB, and masks a secret **by its field name** (a name with `password`, `secret`, `token`, `apikey`, `authorization`, `credential`…) in a JSON body, a form body and the query string. An XML or plain-text body is logged as it is. So a secret field of a request has a name that the masker knows, and an endpoint that takes a secret in XML or plain text keeps its body out of the log.
- **A 500 returns only its status and the ids that find it in the log** (`instance`, `requestId`, `traceId`, `nodeId`). The rule is in `clean-architecture-dotnet`, where the endpoint is composed. The exception goes to the log.
- This sample is the logging part of the pipeline. What the API's exposure adds (authentication by default, CORS, HSTS, a rate limiter) is in `clean-architecture-dotnet`.

### Bus hosts

The bus pipeline logs a failed message, its retry and its parking. The payload is required on those lines, and recommended on the success line (see `logging`). It goes only to a private log store, and its secret fields are marked so that the log masks them (see *Properties* above). The bus transports push the message `Body` into the log context of the whole delivery, so every line of a delivery carries it: the pipeline's lines, and the handler's own success line too. A handler therefore never logs the payload itself. The `Body` is the raw text of the message, so no mark masks it: a bus message never carries a secret; it carries a reference to one. It logs only its own success line, with its parameters and counts. It lets an exception propagate: a second log of the exception in the handler would log one failure twice.

## Configuration

Serilog reads its configuration from `appsettings` (`Serilog:MinimumLevel`). To turn a source up or down, use **`MinimumLevel:Override`**; never delete statements. A `Default` of `Error` can hide the expected-failure `Warning`s of a library. If the default is stricter than a package's own logs, override that package's namespace instead of lowering the default.
