---
layout: post
title: "Tool calling, MCP or Skills: choosing the right integration for a .NET AI feature"
description: "One invoice feature built three ways in .NET 11, as function tools, an MCP server and an Agent Skill, with Microsoft Agent Framework 1.29.0, measured token by token."
date: 2026-12-15 12:00:00 +0530
tags: [dotnet, csharp, ai, mcp, agents, architecture]
image: /assets/images/2026/tools-mcp-skills.png
---

A .NET team adding an AI feature now has three ways to give the model what it needs: function tools, an MCP server, or an Agent Skill. They are often presented as competitors. They are not. Tools and MCP give the model **capabilities**, Skills give it **know-how**, and the real decision is about who owns the code, who else needs it, and what you pay in context on every request. This article builds one feature all three ways in .NET 11 and measures the difference.

## The problem: one feature, three integration styles

The feature is ordinary line-of-business work: *"Draft a payment reminder for Northwind Traders."* To do it well, the assistant needs two different things:

1. **Data and actions:** which invoices are overdue, by how many days, how much is still outstanding, and the customer's billing email.
2. **Policy:** how firmly to chase at 10 days overdue versus 45, what the subject line says, what the assistant must never promise, and who approves a final notice.

The first is a job for code. The second is a job for instructions. Most confusion about "tools vs MCP vs Skills" comes from treating those as the same kind of thing.

| Option | Gives the model | Runs where | Reusable by |
| --- | --- | --- | --- |
| Function tools | Capabilities | Your process | Your app only |
| MCP server | Capabilities | Behind a protocol (stdio or HTTP) | Any MCP host |
| Agent Skill | Instructions, references, optional scripts | Loaded into context when relevant | Any host that reads `SKILL.md` |

### Versions used

| Component | Version | Notes |
| --- | --- | --- |
| [.NET](https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/) | 11.0 (SDK 11.0.101) | STS, released 10 November 2026. The sample was first written on .NET 10 LTS; the code and the token counts are the same on both |
| [Microsoft Agent Framework](https://www.nuget.org/packages/Microsoft.Agents.AI) (`Microsoft.Agents.AI`) | 1.29.0 | Released 7 December 2026. Includes the Agent Skills provider |
| [Microsoft.Extensions.AI](https://www.nuget.org/packages/Microsoft.Extensions.AI) | 11.1.0 | `IChatClient`, `AIFunctionFactory` |
| [ModelContextProtocol](https://www.nuget.org/packages/ModelContextProtocol) (C# SDK) | 2.4.1 | Same SDK as the [previous article](/building-a-production-ready-mcp-server-in-dotnet/) |
| [Microsoft.ML.Tokenizers](https://www.nuget.org/packages/Microsoft.ML.Tokenizers) | 3.0.0 | Used only to count tokens |

## Architecture

All three options plug into the same `ChatClientAgent` from Microsoft Agent Framework. Tools, whether local or from MCP, go into `ChatOptions.Tools`. Skills go in through an `AIContextProvider`, which adds a short skill list to the instructions and three small tools the model uses to load more.

![One agent, three ways to give it what it needs](/assets/images/2026/tools-mcp-skills.png)

The sample keeps one switch for the setup so the rest of the code stays identical:

```csharp
public enum ToolSource { None, Functions, Mcp, McpFiltered }

public sealed record AssistantSetup(ToolSource Tools, bool UseSkill);
```

## Implementation

The complete sample is in the companion repository (link at the end). The billing data is an in-memory ledger with synthetic customers; in a real system it is your EF Core or Dapper repository.

### 1. Function tools: the model calls your C# directly

`AIFunctionFactory` turns a delegate into a tool. The parameter names, types and `[Description]` attributes become the JSON schema the model sees.

```csharp
public static class BillingFunctions
{
    public static IList<AITool> Create(BillingLedger ledger) =>
    [
        AIFunctionFactory.Create(
            ([Description("Part of the customer name. Leave empty for all customers.")] string? customer) =>
                ledger.GetOverdue(customer),
            name: "list_overdue_invoices",
            description: "Lists unpaid invoices that are past their due date, most overdue first."),

        AIFunctionFactory.Create(
            ([Description("Customer id, for example C-100.")] string customerId) =>
                ledger.GetCustomer(customerId) is { } c
                    ? (object)c
                    : $"Customer '{customerId}' was not found.",
            name: "get_customer",
            description: "Gets a customer's billing email and payment terms."),
    ];
}
```

This is the shortest path from idea to working feature. There is no extra process, no extra network hop, and you debug it like any other method. The tool also lives and dies with this one application: no other agent, IDE or chat assistant in your company can use it.

### 2. MCP: the same capabilities behind a protocol

The MCP version is the same logic with MCP attributes, so any MCP host can discover and call it. A shared server usually exposes a whole area of the API, so this one has five tools, including a write tool:

```csharp
[McpServerToolType]
public sealed class BillingMcpTools(BillingLedger ledger)
{
    [McpServerTool(Name = "list_overdue_invoices", ReadOnly = true, Idempotent = true, OpenWorld = false)]
    [Description("Lists unpaid invoices that are past their due date, most overdue first.")]
    public IReadOnlyList<OverdueInvoice> ListOverdueInvoices(
        [Description("Part of the customer name. Leave empty for all customers.")] string? customer = null) =>
        ledger.GetOverdue(customer);

    // get_customer, search_invoices, get_invoice and record_payment follow the same pattern.
}
```

On the agent side, an `McpClientTool` already is an `AIFunction`, so MCP tools drop straight into the same list as local tools:

```csharp
var mcpTools = await mcpClient.ListToolsAsync(cancellationToken: ct);

ChatOptions.Tools = [.. mcpTools];
```

In the sample, the server runs in-process over two `System.IO.Pipelines` pipes, with `StreamServerTransport` and `StreamClientTransport`, so it runs without a network or a sign-in. In production you connect with `HttpClientTransport` to a remote server, such as the multi-tenant server from the previous article, which takes tenant and scopes from the user's access token.

**Filter what you hand to the model.** Most MCP hosts load every tool a server lists. Your own agent does not have to. The reminder feature needs two tools, so the sample sends only those two:

```csharp
public static readonly IReadOnlySet<string> ReminderToolNames =
    new HashSet<string>(StringComparer.Ordinal) { "list_overdue_invoices", "get_customer" };

ChatOptions.Tools = [.. mcpTools.Where(t => ReminderToolNames.Contains(t.Name))];
```

This is a context saving and a safety measure. The model cannot call `record_payment` if it never sees it. Keep the server-side checks anyway: filtering on the client is a convenience, while scopes on the server are the real boundary.

### 3. Agent Skill: the policy, loaded only when needed

A skill is a folder with a `SKILL.md` file, in the open [Agent Skills format](https://agentskills.io/). The YAML front matter holds a `name` and a `description`. The body holds the instructions, and optional folders hold references, assets and scripts.

```text
skills/
  payment-reminders/
    SKILL.md
    references/
      reminder-policy.md
```

```markdown
---
name: payment-reminders
description: Company policy for chasing overdue invoices. Use when asked to draft a payment reminder, decide how firmly to chase a customer, or when to escalate an unpaid invoice.
---

# Payment reminders

## Steps

1. Get the overdue invoices for the customer, and the customer's billing email.
2. Read the `references/reminder-policy.md` resource and pick the stage from the
   invoice that is most overdue.
3. Draft one email that covers every overdue invoice for that customer.
4. List each invoice with its id, due date, days overdue and outstanding amount.
5. Never promise a discount, a payment plan or a waiver of late fees.
6. Show the draft to the user. Do not send it.
```

The policy file holds the three stages (friendly, firm, final), their tone and subject lines, and the rule that a final notice goes to the finance lead first.

Microsoft Agent Framework loads skills with `AgentSkillsProvider`, attached as a context provider:

```csharp
var options = new ChatClientAgentOptions
{
    Name = "invoice-assistant",
    ChatOptions = new() { Instructions = Instructions, Tools = tools },
    AIContextProviders =
    [
        new AgentSkillsProvider(
            Path.Combine(AppContext.BaseDirectory, "skills"),
            options: new AgentSkillsProviderOptions
            {
                // Our own skill, shipped with the app, and these two tools are read-only.
                DisableLoadSkillApproval = true,
                DisableReadSkillResourceApproval = true,
            }),
    ],
};

AIAgent agent = chatClient.AsAIAgent(options);
```

This is **progressive disclosure**. On every request the model sees only the skill's name and description. When the task matches, it calls `load_skill` to get the body, and then `read_skill_resource` for the policy. The tests in the sample check this directly: the first request contains `payment-reminders` and its description, and does not contain "Never promise a discount" or "Final notice".

Notice what the skill cannot do. It has no data. "Skill only" can explain the policy, but it cannot tell you that INV-1001 is 45 days overdue. The useful setup is **the skill plus the two filtered MCP tools**: the skill says how, the tools say what.

### 4. Measure it: what each option costs before the user types

Every tool schema and every line of instructions goes to the model on every request. The sample measures that with a scripted stand-in model that records exactly what the agent sends, and counts tokens with the `o200k_base` tokenizer from `Microsoft.ML.Tokenizers`:

```csharp
private static readonly Tokenizer Tokenizer = TiktokenTokenizer.CreateForEncoding("o200k_base");

var tools = request.Options?.Tools?.OfType<AIFunctionDeclaration>() ?? [];
var toolTokens = tools.Sum(t => Tokenizer.CountTokens(ToWireFormat(t))); // name, description, JSON schema
```

Run it with `dotnet run`, no API key needed. These are the numbers from the sample:

| Setup | Tools sent | Instruction tokens | Tool schema tokens | Fixed tokens per request | Skill tokens when used |
| --- | --- | --- | --- | --- | --- |
| Function tools | 2 | 27 | 124 | **151** | - |
| MCP, all tools | 5 | 27 | 380 | **407** | - |
| MCP, filtered | 2 | 27 | 123 | **150** | - |
| Skill only | 3 | 234 | 168 | **402** | 428 |
| MCP filtered + skill | 5 | 234 | 291 | **525** | 428 |

What the numbers say:

- **The transport does not change the cost.** Two tools cost the same, 124 or 123 tokens, whether they are local functions or come from MCP. What you pay for is the schema.
- **Taking the whole server costs about three times as much.** Five tools cost 380 tokens against 123 for the two the feature uses. On a server with 40 tools that gap becomes thousands of tokens on every turn, plus more chances for the model to pick the wrong tool.
- **One small skill is not cheaper than putting it in the prompt.** The framework's skill instructions and its three tools (`load_skill`, `read_skill_resource`, `run_skill_script`) add about 375 tokens before any skill is used, while this skill's body and policy together are 428 tokens. Progressive disclosure pays off when you have **many** skills or **large** ones: each extra skill adds only its name and description, and the bodies stay on disk until needed.
- In version 1.29.0, `run_skill_script` was sent even though this skill has no scripts. That schema is 61 tokens you might trim later; it is not a security issue, because no script runner is configured.

These are counts for one tokenizer and one set of descriptions. Use them to compare the options with each other, and rerun the measurement on your own tools.

## Choosing: a decision guide

| Question | If yes |
| --- | --- |
| Does the model need to **read or change data** in a system you own, inside one app? | Function tools |
| Will **more than one agent or host** need the same capability, such as your app, an IDE assistant and a support bot? | MCP server |
| Does the capability need its **own identity, scopes and audit**, or a different team owns it? | MCP server |
| Is the missing piece **how** to do a task: a policy, a procedure, a template, a house style? | Skill |
| Do you have **many** procedures and only a few apply to any one request? | Skills, for progressive disclosure |
| Is it one short rule that applies to every request? | Put it in the system instructions |

In practice most features combine them. A good default for a business assistant is: capabilities in an MCP server owned by the team that owns the data, a filtered set of those tools per feature, and the procedures in skills that the business can review like any other document.

## Security considerations

- **Tools are code that acts on your data.** The model chooses the arguments, so validate them as you would for any public API. Keep tenant and user out of tool arguments; take them from the authenticated context, as in the previous article.
- **MCP adds a boundary you must secure.** Remote servers need OAuth, per-tool scopes and rate limits. Client-side filtering reduces exposure but does not replace server-side authorization.
- **Skills are instructions, and instructions are code for a model.** A skill from an unknown source can carry prompt injection just as easily as a web page. Review skills like code, load them from a trusted location, and keep them under source control.
- **Skill scripts run on your machine.** Microsoft Agent Framework asks for approval before `load_skill`, `read_skill_resource` and `run_skill_script` by default. The sample turns approval off only for the two read-only tools, for a skill it ships itself. The subprocess script runner in the framework is described as for demonstration only; sandbox any script with CPU, memory and time limits.
- **Detailed errors can leak.** `IncludeDetailedErrors` forwards script exception messages to the model. Leave it off in production.

## Performance and trade-offs

| | Function tools | MCP server | Skill |
| --- | --- | --- | --- |
| Latency per call | In-process call | Extra hop (stdio or HTTP) | `load_skill` and `read_skill_resource` round trips with the model |
| Fixed context cost | Schema of each tool | Schema of each tool you pass on | Skill list and three small tools |
| Deployment | Ships with the app | Separate service, versioned on its own | Files, versioned with the app or a shared repository |
| Who can change it | Developers | Owning team, through releases | Anyone who can edit Markdown, through review |
| Testing | Unit tests | Integration tests through a real client | Tests that check what is loaded, plus evaluations of model output |

### Limitations of this sample

- The tests use a scripted model, so they prove the wiring (which tools are sent, what each returns, what is loaded and when), not the quality of the drafted email. For that, run `dotnet run -- chat mcp-skill` against your model and add evaluations.
- Token counts are for the `o200k_base` tokenizer. Other model families tokenize differently.
- The MCP server runs in-process. A remote server adds network latency and authentication, which the measurement does not include.

## Conclusion

Tool calling, MCP and Skills answer different questions. Function tools are the fastest way to give one app a capability. MCP is how you share that capability across agents and hosts, with its own security boundary. Skills package know-how the model loads only when it needs it. The measurement shows two practical rules: pass the model only the tools a feature needs, because schemas are paid on every request, and reach for skills when you have enough procedures that loading them on demand beats loading them always.

If you are starting today:

1. Build the first version with function tools to learn what the feature needs.
2. Move capabilities to an MCP server when a second consumer appears, and filter tools per feature.
3. Move policies and procedures out of prompts into skills once there are several of them, and review them like code.
4. Measure your own context cost with the sample's `ContextFootprint` before and after each change.

The complete sample, with tests that run without an API key, is in [dotnet-agentic-ai-samples](https://github.com/xts-velkumars/dotnet-agentic-ai-samples/tree/main/samples/tools-mcp-skills) on my GitHub. Questions and pull requests are welcome.

## References

- [Agent Skills in Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/agents/skills) (Microsoft Learn)
- [Give your agents domain expertise with Agent Skills in Microsoft Agent Framework](https://devblogs.microsoft.com/agent-framework/give-your-agents-domain-expertise-with-agent-skills-in-microsoft-agent-framework) (Agent Framework blog)
- [Agent Skills specification](https://agentskills.io/)
- [Microsoft.Agents.AI on NuGet](https://www.nuget.org/packages/Microsoft.Agents.AI)
- [Microsoft.Extensions.AI on NuGet](https://www.nuget.org/packages/Microsoft.Extensions.AI)
- [MCP C# SDK on GitHub](https://github.com/modelcontextprotocol/csharp-sdk)
- [Announcing .NET 11](https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/) (.NET Blog)
- [Microsoft.ML.Tokenizers on NuGet](https://www.nuget.org/packages/Microsoft.ML.Tokenizers)
- [Building a production-ready MCP server in .NET](/building-a-production-ready-mcp-server-in-dotnet/) (previous article)
