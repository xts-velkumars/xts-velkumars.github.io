---
layout: post
title: "Building a production-ready MCP server in .NET"
description: "Tenant isolation, per-tool OAuth scopes and human confirmation for an MCP server on .NET 10 with the official C# SDK 2.4.1 and the stateless 2026-07-28 protocol."
date: 2026-12-15 10:00:00 +0530
tags: [dotnet, csharp, mcp, ai, security, aspnetcore]
image: /assets/images/2026/mcp-server-architecture.png
---

An MCP server is a new public API, and the AI agent calling it is an untrusted client that can be talked into anything. This article builds one in .NET 10 with the official MCP C# SDK 2.4.1 that keeps the agent inside three hard lines: it only sees its own tenant's data, it only gets the tools its token allows, and it cannot do anything destructive without a human saying yes.

## The problem: giving an agent access to a multi-tenant line-of-business API

Most of us run some kind of multi-tenant SaaS: billing, inventory, bookings, tickets. Users now ask for an assistant that can answer "which invoices for Acme are still unpaid this quarter?" and, sometimes, act: "void that duplicate invoice".

The Model Context Protocol (MCP) is the standard way to expose those capabilities to AI coding assistants, chat clients and your own agent applications. Writing a tool that returns invoices takes ten minutes. Writing one you would put in front of paying customers takes more thought, because the model chooses the arguments. Anything the model can type, a prompt injection hidden in an email or a customer name can type too.

So the design goal is simple to state:

- **Tenant isolation:** the tenant is never a tool argument. It comes from the validated access token.
- **Least privilege:** read and write are separate OAuth scopes, enforced per tool, and a read-only user does not even see the write tool.
- **Human in the loop:** destructive actions need an explicit confirmation from the user, enforced by the server, not by a sentence in the prompt.
- **Horizontal scale:** no sticky sessions, so it runs behind any load balancer on Azure Container Apps or App Service.

The sample is an invoice assistant with three tools: `search_invoices`, `get_invoice` and `void_invoice`. The full source is in the companion repository (link in the conclusion).

### Versions used

| Component | Version | Notes |
| --- | --- | --- |
| [.NET](https://devblogs.microsoft.com/dotnet/announcing-dotnet-10/) | 10.0 (SDK 10.0.116) | LTS. .NET 11 shipped in November 2026 as STS; this article targets the LTS release. |
| [ModelContextProtocol.AspNetCore](https://www.nuget.org/packages/modelcontextprotocol.aspnetcore) | 2.4.1 | Official C# SDK, maintained with Microsoft. Released 4 December 2026. |
| [MCP specification](https://modelcontextprotocol.io/specification/latest/changelog) | 2026-07-28 | Stateless protocol, Multi Round-Trip Requests. The SDK falls back to 2025-11-25 clients. |

## Architecture

The MCP server is a normal ASP.NET Core application. MCP is one endpoint inside it, behind the same authentication, authorization and rate limiting you would put in front of any public API.

![Every request clears identity, scope and rate checks before a tool runs](/assets/images/2026/mcp-server-architecture.png)

The client gets a token from your identity provider, discovered through the server's Protected Resource Metadata. Each request then passes authentication, a scope policy and a per-user rate limit before the SDK routes it to a tool. Tools never receive the tenant as an argument; they read it from the validated token, and the store filters every query by it. `void_invoice` (highlighted) needs the write scope and a confirmation the user gives in a form shown by the client.

Three design choices shape everything else:

1. **Stateless transport.** SDK 2.x defaults to the stateless mode of the 2026-07-28 protocol. There is no `Mcp-Session-Id` and no sticky routing, so the server scales like any other API.
2. **Security in the host, not the tools.** Authentication and authorization use standard ASP.NET Core middleware and policies. Tool code contains business logic only.
3. **Confirmation as protocol, not prompt.** "Always ask the user before voiding" in a system prompt is a suggestion to the model. A server that refuses to act until it receives the user's answer is a guarantee.

## Implementation

Three files carry the design: the host wiring in `Program.cs`, a `TenantContext` that reads identity from the token, and the tool class. The data store is an interface with an in-memory implementation; swap it for EF Core or Dapper and keep `tenantId` in every query.

### 1. Create the project

```bash
dotnet new web -n InvoiceMcp
cd InvoiceMcp
dotnet add package ModelContextProtocol.AspNetCore --version 2.4.1
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.16
```

`ModelContextProtocol.AspNetCore` brings in `ModelContextProtocol` and `ModelContextProtocol.Core`. When I built this, restore flagged a transitive `Microsoft.Bcl.Cryptography` 10.0.2 with a high-severity advisory, so the sample pins 10.0.16. Run `dotnet list package --vulnerable` on your own build rather than trusting my snapshot.

### 2. Host wiring: authentication first, MCP second

```csharp
using System.Threading.RateLimiting;
using InvoiceMcp.Data;
using InvoiceMcp.Tools;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Authorization;
using ModelContextProtocol.AspNetCore.Authentication;

var builder = WebApplication.CreateBuilder(args);

var authority = builder.Configuration["Auth:Authority"]!;   // e.g. your Entra ID tenant
var audience  = builder.Configuration["Auth:Audience"]!;    // the API's App ID URI
var serverUrl = builder.Configuration["Mcp:PublicUrl"]!;    // e.g. https://invoices-mcp.example.com/mcp

// 1. Authentication: validate bearer tokens, and let the MCP handler publish
//    Protected Resource Metadata so clients can discover the authorization server.
builder.Services
    .AddAuthentication(options =>
    {
        options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
        options.DefaultChallengeScheme = McpAuthenticationDefaults.AuthenticationScheme;
    })
    .AddJwtBearer(options =>
    {
        options.Authority = authority;
        options.Audience = audience;
        options.MapInboundClaims = false;
    })
    .AddMcp(options =>
    {
        options.ResourceMetadata = new()
        {
            Resource = serverUrl,
            AuthorizationServers = { authority },
            ScopesSupported = ["invoices.read", "invoices.write"],
        };
    });

// 2. Authorization: one policy per capability, not per tool.
//    Entra ID puts all delegated scopes in ONE space-separated "scp" claim, so split it.
static bool HasAnyScope(AuthorizationHandlerContext ctx, params string[] scopes) =>
    ctx.User.FindAll("scp").SelectMany(c => c.Value.Split(' ')).Intersect(scopes).Any();

builder.Services.AddAuthorizationBuilder()
    .AddPolicy("invoices.read",  p => p.RequireAssertion(ctx => HasAnyScope(ctx, "invoices.read", "invoices.write")))
    .AddPolicy("invoices.write", p => p.RequireAssertion(ctx => HasAnyScope(ctx, "invoices.write")));

// 3. Per-user rate limiting. Agents retry and loop; your database should not pay for it.
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddPolicy("per-user", ctx => RateLimitPartition.GetTokenBucketLimiter(
        ctx.User.FindFirst("oid")?.Value ?? "anonymous",
        _ => new TokenBucketRateLimiterOptions
        {
            TokenLimit = 30,
            TokensPerPeriod = 30,
            ReplenishmentPeriod = TimeSpan.FromMinutes(1),
            QueueLimit = 0,
        }));
});

builder.Services.AddDataProtection();
builder.Services.AddSingleton<IInvoiceStore, InMemoryInvoiceStore>();
builder.Services.AddHttpContextAccessor();
builder.Services.AddScoped<TenantContext>();

// 4. The MCP server: stateless Streamable HTTP (the 2.x default, stated explicitly).
builder.Services
    .AddMcpServer()
    .WithHttpTransport(options => options.Stateless = true)
    .AddAuthorizationFilters()
    .WithTools<InvoiceTools>();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();
app.UseRateLimiter();

app.MapMcp("/mcp")
   .RequireAuthorization("invoices.read")
   .RequireRateLimiting("per-user");

app.Run();
```

What each block does:

- `AddMcp(...)` registers the SDK's authentication handler. On a 401 it returns `WWW-Authenticate: Bearer resource_metadata=".../.well-known/oauth-protected-resource/mcp"` and serves the Protected Resource Metadata document. That is how an MCP client finds your Entra ID tenant and starts the OAuth flow.
- `AddAuthorizationFilters()` makes the SDK honour `[Authorize]` on individual tools. It also filters `tools/list`, so a caller without the write scope never sees `void_invoice`.
- `MapMcp("/mcp").RequireAuthorization(...)` is the outer gate: no valid token with at least the read scope, no MCP traffic.
- `Stateless = true` is already the default in SDK 2.x. I set it explicitly because it is an architectural decision your team should see in code review.

### 3. The tenant comes from the token, never from the model

```csharp
using System.Security.Claims;

namespace InvoiceMcp.Data;

/// <summary>
/// The only place the tenant comes from: the validated access token.
/// Never from a tool argument the model can fill in.
/// </summary>
public sealed class TenantContext(IHttpContextAccessor accessor)
{
    private ClaimsPrincipal User =>
        accessor.HttpContext?.User ?? throw new InvalidOperationException("No HTTP context.");

    public string TenantId =>
        User.FindFirst("tid")?.Value ?? throw new UnauthorizedAccessException("Token has no tenant.");

    public string UserId =>
        User.FindFirst("oid")?.Value ?? throw new UnauthorizedAccessException("Token has no user id.");
}
```

No tool has a `tenantId` parameter. If one did, it would appear in the tool's JSON schema, and the model could be persuaded to fill it with someone else's tenant. The claim names (`tid`, `oid`, `scp`) are Entra ID's; map them to your identity provider. If your tenant is your own application concept rather than the Entra directory, put it in a custom claim and read that instead.

### 4. The tools

```csharp
using System.ComponentModel;
using System.Text.Json;
using InvoiceMcp.Data;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.DataProtection;
using ModelContextProtocol;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

namespace InvoiceMcp.Tools;

[McpServerToolType]
public sealed class InvoiceTools(
    IInvoiceStore store,
    TenantContext tenant,
    IDataProtectionProvider protection,
    ILogger<InvoiceTools> logger)
{
    private const int MaxResults = 25;
    private readonly IDataProtector _stateProtector =
        protection.CreateProtector("InvoiceMcp.VoidInvoice.RequestState.v1");

    public sealed record InvoiceSummary(string Id, string Customer, DateOnly IssuedOn,
        decimal Total, string Currency, string Status);

    public sealed record SearchResult(IReadOnlyList<InvoiceSummary> Invoices, bool Truncated);

    [McpServerTool(Name = "search_invoices", Title = "Search invoices",
        ReadOnly = true, Idempotent = true, OpenWorld = false, UseStructuredContent = true)]
    [Description("Searches the caller's invoices. Returns at most 25 results, newest first. " +
                 "Use get_invoice for full details of one invoice.")]
    public async Task<SearchResult> SearchInvoices(
        [Description("Part of the customer name, case-insensitive.")] string? customer = null,
        [Description("Draft, Issued, Paid or Void.")] InvoiceStatus? status = null,
        [Description("Earliest issue date, yyyy-MM-dd.")] DateOnly? from = null,
        [Description("Latest issue date, yyyy-MM-dd.")] DateOnly? to = null,
        CancellationToken ct = default)
    {
        if (from > to)
            throw new McpException("'from' must be on or before 'to'.");

        // Ask for one more than we return, so we can tell the model the list was cut.
        var rows = await store.SearchAsync(tenant.TenantId, customer?.Trim(), status, from, to, MaxResults + 1, ct);

        return new SearchResult(
            rows.Take(MaxResults).Select(ToSummary).ToList(),
            Truncated: rows.Count > MaxResults);
    }

    [McpServerTool(Name = "get_invoice", Title = "Get invoice",
        ReadOnly = true, Idempotent = true, OpenWorld = false, UseStructuredContent = true)]
    [Description("Gets one invoice by id.")]
    public async Task<InvoiceSummary> GetInvoice(
        [Description("Invoice id, for example INV-2026-0042.")] string invoiceId,
        CancellationToken ct = default)
    {
        var invoice = await store.GetAsync(tenant.TenantId, invoiceId, ct)
            ?? throw new McpException($"Invoice '{invoiceId}' was not found.");
        return ToSummary(invoice);
    }

    [Authorize(Policy = "invoices.write")]
    [McpServerTool(Name = "void_invoice", Title = "Void invoice",
        ReadOnly = false, Destructive = true, Idempotent = true, OpenWorld = false)]
    [Description("Voids an issued invoice. The user is always asked to confirm and give a reason.")]
    public async Task<string> VoidInvoice(
        McpServer server,
        RequestContext<CallToolRequestParams> context,
        [Description("Invoice id to void.")] string invoiceId,
        CancellationToken ct = default)
    {
        var invoice = await store.GetAsync(tenant.TenantId, invoiceId, ct)
            ?? throw new McpException($"Invoice '{invoiceId}' was not found.");

        if (invoice.Status is not InvoiceStatus.Issued)
            return $"Invoice {invoiceId} is {invoice.Status}; only issued invoices can be voided.";

        // Second round trip: the client is retrying with the user's answer.
        if (context.Params?.RequestState is { } state)
        {
            ValidateState(state, invoiceId);

            ElicitResult? answer = null;
            if (context.Params.InputResponses?.TryGetValue("confirm_void", out var response) == true)
                answer = response.Deserialize(InputResponse.ElicitResultJsonTypeInfo);

            string? reason = null;
            if (answer is { IsAccepted: true } &&
                answer.Content?.TryGetValue("reason", out var value) == true &&
                value.ValueKind == JsonValueKind.String)
            {
                reason = value.GetString()?.Trim();
            }

            if (reason is not { Length: >= 5 })
                return $"Invoice {invoiceId} was not voided: the user declined or gave no reason.";

            if (!await store.VoidAsync(tenant.TenantId, invoiceId, reason, tenant.UserId, ct))
                return $"Invoice {invoiceId} changed meanwhile; check it and try again.";

            logger.LogInformation("Invoice {InvoiceId} voided by {UserId} in {TenantId}",
                invoiceId, tenant.UserId, tenant.TenantId);
            return $"Invoice {invoiceId} is now void.";
        }

        // First round trip: no destructive action without a human in the loop.
        if (!server.IsMrtrSupported)
            return "This client cannot ask the user for confirmation, so voiding is disabled here.";

        throw new InputRequiredException(
            inputRequests: new Dictionary<string, InputRequest>
            {
                ["confirm_void"] = InputRequest.ForElicitation(new ElicitRequestParams
                {
                    Message = $"Void invoice {invoice.Id} for {invoice.CustomerName}, " +
                              $"{invoice.Total:N2} {invoice.Currency}? This cannot be undone.",
                    RequestedSchema = new()
                    {
                        Properties =
                        {
                            ["reason"] = new ElicitRequestParams.StringSchema
                            {
                                Title = "Reason",
                                Description = "Why is this invoice being voided?",
                                MinLength = 5,
                                MaxLength = 200,
                            },
                        },
                        Required = ["reason"],
                    },
                }),
            },
            requestState: ProtectState(invoiceId));
    }

    // requestState goes to the client and comes back. Treat it like a cookie:
    // encrypt it, bind it to tenant, user and invoice, and give it a short life.
    private string ProtectState(string invoiceId) =>
        _stateProtector.ToTimeLimitedDataProtector().Protect(
            $"{tenant.TenantId}|{tenant.UserId}|{invoiceId}", TimeSpan.FromMinutes(5));

    private void ValidateState(string state, string invoiceId)
    {
        string payload;
        try
        {
            payload = _stateProtector.ToTimeLimitedDataProtector().Unprotect(state);
        }
        catch (System.Security.Cryptography.CryptographicException)
        {
            throw new McpException("The confirmation expired or is invalid. Start again.");
        }

        if (payload != $"{tenant.TenantId}|{tenant.UserId}|{invoiceId}")
            throw new McpException("The confirmation does not match this request.");
    }

    private static InvoiceSummary ToSummary(Invoice i) =>
        new(i.Id, i.CustomerName, i.IssuedOn, i.Total, i.Currency, i.Status.ToString());
}
```

Points worth calling out:

- **Annotations are honest.** `ReadOnly`, `Destructive`, `Idempotent` and `OpenWorld` are hints that clients may use to decide when to ask the user. They are not security controls; the policy and the confirmation are.
- **Structured output.** `UseStructuredContent = true` publishes an output schema, so clients get typed JSON instead of parsing prose. The `Truncated` flag tells the model to narrow its search rather than assume it has everything.
- **Errors the model can act on.** `McpException` messages go back to the client as tool errors. Keep them short and actionable, and never put stack traces or SQL in them.
- **Confirmation with Multi Round-Trip Requests (MRTR).** The 2026-07-28 protocol is stateless, so the server cannot hold a connection open while it waits for the user. Instead `void_invoice` throws `InputRequiredException` with an elicitation form. The client shows the form, then retries the same `tools/call` with the answer in `inputResponses` and the server's `requestState` echoed back. Any instance behind the load balancer can handle the retry.

### 5. Try it

I ran the server and a small `McpClient` console app against it with test tokens for one tenant. The output, as printed (one line shortened):

```text
read tools: search_invoices,get_invoice
search: {"invoices":[{"id":"INV-1","customer":"Acme Traders",...,"status":"Issued"}],"truncated":false}
cross-tenant get: err=True An error occurred invoking 'get_invoice': Invoice 'INV-2' was not found.
reader void threw: Request failed (remote): Access forbidden: This tool requires authorization.
  ELICIT: Void invoice INV-1 for Acme Traders, 1,180.00 INR? This cannot be undone.
declined: Invoice INV-1 was not voided: the user declined or gave no reason.
  ELICIT: Void invoice INV-1 for Acme Traders, 1,180.00 INR? This cannot be undone.
accepted: Invoice INV-1 is now void.
```

The read-only token sees two tools, cannot read another tenant's invoice (INV-2 belongs to a different tenant), and is refused the write tool. The write token gets a confirmation every time, and nothing changes when the user declines. To connect a real client, add the server URL to your MCP host's configuration (for example an `mcp.json` file); the host follows the `resource_metadata` link and signs you in.

The repository turns these checks into seven automated integration tests. They host the real server with `WebApplicationFactory`, swap only token validation for locally signed test tokens, and drive it with the SDK's `McpClient`, so `dotnet test` proves the 401 challenge, tool visibility, tenant isolation and both confirmation paths on every pull request.

## Security considerations

Treat every tool argument as attacker-controlled input, because a prompt injection anywhere in the model's context can choose it. The SDK's own documentation says the same: argument data is "unvalidated and untrusted", and data annotations shape the schema but are not enforced at runtime.

| Threat | Control in this sample | What to add in production |
| --- | --- | --- |
| Cross-tenant data access | Tenant read from the `tid` claim; every store call filters by it | Row-level security in PostgreSQL or SQL Server as a second line |
| Over-privileged agent | `invoices.read` and `invoices.write` scopes; `[Authorize]` per tool hides write tools from readers | Separate app registrations for agent hosts; short token lifetimes |
| Destructive action from injected text | MRTR elicitation; no confirmation, no change | An audit table with who, what, why and the client id |
| Forged or replayed `requestState` | Data Protection encryption, bound to tenant, user and invoice, five-minute expiry | Persist Data Protection keys to shared storage, protected by Key Vault |
| Token passthrough to downstream APIs | The server never forwards the caller's token | Use on-behalf-of flow or a managed identity for downstream calls |
| Agent loops and scraping | Token-bucket limit of 30 calls per user per minute; 25-row cap per search | Per-tenant quotas and alerting on unusual call patterns |

Two details are easy to miss:

1. **`requestState` is a round trip through the client.** The spec calls it opaque, but opaque to the client does not mean trusted by the server. Without the Data Protection wrapper, a malicious client could send a `requestState` it made up, together with a fake "accept", and skip the human entirely.
2. **Elicitation is not authentication.** It proves a client showed a form and something answered it. For high-value actions such as refunds above a threshold, combine it with step-up authentication. The 2026-07-28 specification adds scope step-up guidance and URL-mode elicitation for exactly this, and the SDK exposes `UrlElicitationRequiredException` for it.

The `MapInboundClaims = false` line matters too: it keeps claim names as they appear in the token (`scp`, `tid`, `oid`) so the policies match what Entra ID actually issues.

## Performance and trade-offs

Stateless is the right default for a business API, but it moves work from the transport into your design. The main decisions and what each one costs:

| Decision | What you gain | What it costs |
| --- | --- | --- |
| Stateless Streamable HTTP | Any instance serves any request; plain round-robin load balancing; scale to zero works | No server-to-client messages outside a request; cross-call state must travel as explicit handles |
| MRTR for confirmation | Human-in-the-loop without a held-open connection | Two HTTP round trips per destructive call; clients on older protocol versions cannot confirm, so the tool refuses |
| Encrypted `requestState` | Tamper-proof, server-side validation with no database | Every instance must share Data Protection keys, or the retry fails on a different instance |
| Capped results (25 rows) | Bounded database load and token cost per call | The model needs more calls for broad questions; the `Truncated` flag tells it to filter |
| Tenant from the token | Isolation cannot be bypassed by argument injection | Service-to-service or admin scenarios need a separate, explicitly designed path |

### Performance notes

- **The database is the bottleneck, not MCP.** Each tool call is one JSON-RPC request handled by ordinary ASP.NET Core middleware. Index the columns your tools filter on, starting with `(tenant_id, issued_on)`, and use projection queries that return only the summary fields.
- **Small results are cheaper twice.** Every byte a tool returns is read by the model, so trimming fields cuts both your egress and the caller's token bill. Return summaries from search and full detail only from `get_invoice`.
- **Deterministic tool order.** The 2026-07-28 specification asks servers to return `tools/list` in a stable order so clients can cache it. Check the order your registration produces, and add a test that pins it.
- **Cancellation flows through.** Every tool takes a `CancellationToken`, which the SDK cancels when the client cancels the request. Pass it to every database call so abandoned agent requests stop consuming connections.
- **Observability.** Use OpenTelemetry for ASP.NET Core and your data access library, and log tool name, tenant and user on every call. The new specification documents trace context propagation through `_meta`, so a trace can span the agent host and your server.

I have not published load test figures here on purpose. Measure on your own data and hosting tier before you size anything.

### Limitations of this sample

- The in-memory store does not record the void reason or user. A real implementation writes both to an audit table in the same transaction.
- Data Protection keys are in memory. For more than one instance, call `PersistKeysToAzureBlobStorage` and `ProtectKeysWithAzureKeyVault` (or the equivalent for your platform).
- The rate limiter is per instance. Use a distributed limiter, or limits at the gateway, for a global budget.

## Conclusion

An MCP server for a business system is an API with a new kind of caller, and the usual API rules apply with more force. Take identity and tenant from the token, split read and write into scopes the SDK can enforce per tool, and make destructive tools ask the human through MRTR rather than trusting the model to ask. With SDK 2.x on .NET 10 that takes about 250 lines, runs stateless behind any load balancer, and still holds when the model is having a bad day.

If you are starting today:

1. Begin with read-only tools on one bounded area of your API.
2. Put the server behind your existing identity provider from day one; retrofitting auth is harder than starting with it.
3. Add write tools only with a confirmation step and an audit trail.
4. Test with a deliberately hostile prompt: ask the agent to read another customer's data and see what stops it.

The complete sample, with integration tests that run the real server and a real MCP client in memory, is in [dotnet-agentic-ai-samples](https://github.com/xts-velkumars/dotnet-agentic-ai-samples) on my GitHub. Questions and pull requests are welcome.

## References

- [Model Context Protocol specification, 2026-07-28 changelog](https://modelcontextprotocol.io/specification/latest/changelog)
- [MCP authorization specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)
- [Announcing v2.0 of the official MCP C# SDK](https://devblogs.microsoft.com/dotnet/announcing-v20-of-the-official-mcp-csharp-sdk/) (.NET Blog)
- [MCP C# SDK on GitHub](https://github.com/modelcontextprotocol/csharp-sdk) and [releases](https://github.com/modelcontextprotocol/csharp-sdk/releases)
- [ModelContextProtocol.AspNetCore on NuGet](https://www.nuget.org/packages/modelcontextprotocol.aspnetcore)
- [Announcing .NET 10](https://devblogs.microsoft.com/dotnet/announcing-dotnet-10/) (.NET Blog)
- [ASP.NET Core rate limiting middleware](https://learn.microsoft.com/aspnet/core/performance/rate-limit) (Microsoft Learn)
- [ASP.NET Core Data Protection overview](https://learn.microsoft.com/aspnet/core/security/data-protection/introduction) (Microsoft Learn)
