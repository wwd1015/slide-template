# Risk Rating MCP: Vision and Design Guide

Nov 30, 2026

# Part 1: The pitch

## The vision

We propose giving AI agents governed access to the commercial risk rating engine through an MCP server, so underwriters, risk managers and model developers can ask questions about ratings in plain English and get answers grounded in the model itself.

Version 1 is read-only and sandboxed: it explains and explores ratings, and never writes back to a system of record.

## What it can do: use cases

Ten use cases span underwriting, risk management and model development. Each example below is illustrative; ratings and figures are placeholders, not real borrowers.

Each use case also notes **where it runs**, because that shapes how its tools are delivered:

- **Embedded:** inside the underwriting platform, through the platform's own agent and tech stack, for underwriters and credit officers in their daily workflow.

- **Analytical:** in a general AI client (desktop, notebook or coding tool), often against a test environment, for analysis, monitoring and testing work.

### 1. Explain the rating

**For:** underwriters and credit officers

**Where it runs:** embedded, with analytical use for reviews

Today, understanding why a borrower carries a given rating means opening the scorecard, reading the inputs, and separately finding the final rating and any override note. The agent pulls these together: the model-implied rating, the factors that drove it, the final rating, and the officer's reason for any override.

> **Underwriter:** Why does the model rate ABC Manufacturing a 7, when the final rating is a 6?
>
> **Agent:** The model-implied rating is 7, driven mainly by leverage and a weaker cash flow coverage ratio; the qualitative scores were neutral. The credit officer upgraded it one notch to 6, citing strong sponsor support and a long-standing relationship. Model version 3, based on FY2025 financials.

**Why it matters:** one answer replaces several lookups, and the model-versus-officer view is visible in every conversation.

### 2. Model reliability check

**For:** credit officers and underwriters, using analysis from [MODELING & DEPLOYMENT TEAM]

**Where it runs:** analytical to build the reliability map; embedded to check each deal

The model is built to be accurate across the portfolio on average, not for every individual deal, which is why credit officers review each rating. This use case makes that limit visible. After a model is built, [MODELING & DEPLOYMENT TEAM] analyzes where it performs well and where it is weak, for example certain industries, very small or very large borrowers, unusual capital structures, or thin financial history. The result is a reliability map: the segments and conditions where the model's rating deserves more or less trust.

When a new deal is rated, the agent checks it against the map and reports a confidence level alongside the model rating, with the reasons. For low-confidence ratings, it points the credit officer to the factors the model tends to miss, and to how officers have adjusted similar ratings before.

> **Credit officer:** How much should I trust the model's 6 on this deal?
>
> **Agent:** Confidence is low. This borrower is an early-stage company with only two years of financials, and the model's accuracy is weakest for borrowers with short histories. In similar cases, officers most often adjusted for sponsor support and liquidity, which the model weighs lightly. Consider reviewing those before accepting or overriding.

**Why it matters:** officers spend their judgment where the model is weakest, overrides become more consistent and better documented, and the model's limits are stated openly instead of discovered case by case.

### 3. What-if analysis

**For:** underwriters

**Where it runs:** embedded

Underwriters often need to know how sensitive a rating is before structuring a deal. The agent changes one or more inputs, reruns the engine in a sandbox, and explains the movement, without touching the borrower's record.

> **Underwriter:** If ABC's EBITDA drops 25% next year, or if we exclude the EBITDA add-backs, where does the rating land?
>
> **Agent:** With a 25% EBITDA decline, the model-implied rating moves from 7 to 9, mainly because leverage crosses a scorecard cutoff. Excluding the add-backs alone moves it to 8. Both are hypothetical model ratings, not ratings of record.

**Why it matters:** sensitivity in seconds supports structuring, covenant setting and pricing conversations.

### 4. Re-rating on new financials

**For:** underwriters and credit officers

**Where it runs:** embedded, triggered by a platform event when new financials are posted

Re-rating is manual today: nothing happens until someone starts it. When new financials arrive, the agent can refresh the quantitative inputs and produce a provisional model rating. Qualitative factors are carried forward from the last approved values and flagged as stale; the agent suggests a change only when it can cite evidence.

> **Agent (notification):** New FY2025 financials posted for ABC Manufacturing. The provisional model rating is 8, down from 7, driven by higher leverage. Qualitative scores are carried forward from the March review and may be stale. Review and accept?

**Why it matters:** ratings stay current with the financials, and people review a ready-made draft instead of starting from scratch.

### 5. Portfolio early warning

**For:** [RISK MANAGEMENT]

**Where it runs:** analytical (batch across the portfolio)

Run use case 4 across the whole book and surface only the borrowers whose model rating would move meaningfully, ranked by size of movement and exposure.

> **Risk manager:** Which borrowers in the middle-market book would move two or more notches on their latest financials?
>
> **Agent:** Fourteen borrowers would move two or more notches; eleven are downgrades. The largest exposure is XYZ Logistics, from 6 to 9, driven by a sharp drop in cash flow coverage. Here is the ranked list.

**Why it matters:** re-rating becomes a prioritized review queue rather than a calendar-driven chore.

### 6. Data quality checks

**For:** underwriters and [MODELING & DEPLOYMENT TEAM]

**Where it runs:** embedded at the point financials are spread; analytical for trend review

Before a rating is run, the agent compares new inputs with prior periods and peer ranges, and flags values that look like spreading or extraction errors.

> **Agent:** Leverage for ABC rose from 2.1x to 6.4x since last quarter, while revenue was flat. This may be a spreading error in total debt. Please confirm before rating.

**Why it matters:** catches input errors before they become ratings, which protects every other use case.

### 7. Override analytics

**For:** [MODELING & DEPLOYMENT TEAM] and [RISK MANAGEMENT]

**Where it runs:** analytical

Overrides are the clearest signal of where the model and expert judgment disagree. The agent compares model-implied and final ratings across the portfolio and summarizes patterns by industry, factor and direction, using the officers' stated reasons.

> **Model developer:** Where do officers override the corporate scorecard most, and in which direction?
>
> **Agent:** Overrides are most frequent in construction and healthcare. In construction they are mostly downgrades, with reasons citing backlog concentration; in healthcare mostly upgrades, citing reimbursement stability. The qualitative market-position factor appears in most override reasons.

**Why it matters:** direct model-monitoring evidence, pointing to where the model may need recalibration.

### 8. Peer comparison

**For:** underwriters

**Where it runs:** embedded

A rating is easier to judge in context. The agent finds comparable borrowers by industry and size band, and shows how they are rated and how their key ratios compare.

> **Underwriter:** How are other mid-sized packaging manufacturers rated?
>
> **Agent:** Twelve comparable borrowers have model ratings mostly between 5 and 8. ABC's leverage is above the peer median, which explains most of the gap to the group.

**Why it matters:** context for the rating discussion and for spotting outliers.

### 9. Model change impact

**For:** [MODELING & DEPLOYMENT TEAM] and [MODEL RISK TEAM]

**Where it runs:** analytical, in a test environment

Before a new model version is released, the agent runs the current and new versions across the portfolio and shows which borrowers migrate and why.

> **Model developer:** Run version 3 and version 4 across the portfolio. Who migrates?
>
> **Agent:** Most borrowers are unchanged under version 4. The migrations are concentrated in highly leveraged borrowers, driven by the recalibrated leverage bins. Here is the migration matrix and the twenty largest movers by exposure.

**Why it matters:** faster validation, and a clear heads-up to the business before a release changes ratings.

### 10. Automated test generation

**For:** [MODELING & DEPLOYMENT TEAM]

**Where it runs:** analytical, in a test environment

Testing a model implementation today means building test cases by hand, which is slow and misses corner cases. The agent generates cases from the model documentation (values at every scorecard cutoff, negative EBITDA, missing or zero denominators, missing qualitative fields, extreme combinations), runs them through the engine in a test environment, and checks the results.

Results are checked three ways: against a reference implementation of the model, against rules that should always hold (higher leverage never improves the rating, all else equal), and for repeatability.

> **Deployment engineer:** Generate edge cases around every cutoff in the corporate scorecard and compare the API with the reference model.
>
> **Agent:** I generated and ran the cases. Most match. A small number differ at the cash-flow coverage cutoff, where the API appears to treat the boundary value as the lower bin. Details and failing cases are attached.

**Why it matters:** broader coverage with less manual effort, and corner cases found before release instead of after.

## Agent vs. MCP server: who does what

The MCP server supplies governed facts and calculations; the agent does the reasoning and the storytelling. Separate teams will build them, so the line between them must be explicit.

**In plain terms:**

- **The MCP server is the hands.** A small set of governed actions, such as "get a borrower's scorecard inputs" or "run the model." Each action works the same way every time and is logged.

- **The agent is the analyst.** It understands the question, picks which actions to use, and explains the answer.

- **Skills are the analyst's playbook.** Written guidance on doing a task well, such as how to run a what-if or explain an override.

![Different analysts, same governed hands](assets/risk-rating-mcp-architecture.png)

different analysts, same governed hands

**The rule:** if it must be the same every time, auditable, or must never go wrong, it belongs in the MCP server. If it takes judgment or interpretation, it belongs with the agent. A playbook is guidance, not a guarantee, so must-always rules (labeling results, read-only access, permissions) are enforced in the server.

|          | MCP server (the hands)                                                   | Agent (the analyst)                                |
|----------|--------------------------------------------------------------------------|----------------------------------------------------|
| Job      | Return governed facts and run the model                                  | Understand the question and explain the answer     |
| Output   | Structured data: inputs, ratings, drivers, model version, dates          | Plain-English explanation and suggestions          |
| Behavior | Same inputs, same answer, every time                                     | Can be wrong, so it must cite the server's results |
| Built by | [PLATFORM TEAM], with intent defined by [MODELING & DEPLOYMENT TEAM] | [AGENT DESIGN TEAM]                              |

For "why is this borrower a 7," the MCP returns the scorecard inputs, each factor's contribution, the final rating and any override reason. The agent turns that into: *"The model says 7, mainly because of leverage; the officer moved it up one notch, citing sponsor strength."*

**Different analysts, same hands.** There will be more than one agent: one built into the underwriting platform, and others that analysts use for testing and analysis. Each asks different questions, but they all use the same governed actions. Only the connection to each platform differs, so there is never a second, drifting version of "run the model."

# Part 2: Working group design guide

## Purpose and roles

The working group meets regularly to agree the MCP design before build starts; once the design is final, each team takes ownership of its part. This section is the starting point for that discussion.

**Goal of the working group:** agree the use cases for version 1, the tool set, the guardrails, and who owns what, and record those decisions here.

| Group                                                                              | Role in design                                                    | Owns after design is final                                                                           |
|------------------------------------------------------------------------------------|-------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| [MODELING & DEPLOYMENT TEAM] (representing the rating owners and [USER GROUP]) | Designer: defines each tool's intent, inputs, outputs and caveats | Tool definitions and descriptions, test strategy and test execution, model-to-tool version alignment |
| [PLATFORM TEAM]                                                                  | Builder: advises on feasibility, wiring and security              | MCP server build and hosting, orchestration integration, authentication, logging, environments       |
| [PRODUCT TEAM]                                                                   | Prioritizer: ranks use cases and sets the roadmap                 | Use-case backlog, release scope, success metrics                                                     |
| [MODEL RISK TEAM] (to invite)                                                    | Reviewer: confirms governance treatment                           | Validation view of MCP outputs                                                                       |

Agent design is handled by [AGENT DESIGN TEAM], which may overlap with this group. This working group defines what the MCP offers; [AGENT DESIGN TEAM] decides how the agent uses it.

## Working list: use cases, tools and endpoints

The working group's first task is to turn the ten use cases into a shared tool list, map each tool to the endpoints behind it, and confirm what exists today. That gives [PLATFORM TEAM] a clear build scope and gives [PRODUCT TEAM] what it needs to prioritize.

**Three levels.** A *use case* is a conversation the agent handles by combining several tools. A *tool* is one task the agent can ask for in a single step. Behind each tool, the MCP may call one endpoint or several and combine the results deterministically. Many use cases share tools, so ten use cases need far fewer than ten sets of endpoints.

**Packaging by channel.** The tools are built once, but each channel (embedded or analytical) needs its own connection layer: transport, sign-in, network location and environment. The working list records, for every tool, which channels it must serve, so tech can see where a tool exists for one channel but not the other.

### Step-by-step guidance

Each step has an owner and a concrete output, so the group always knows what it is producing.

1.  **Confirm the user questions** (owner: [MODELING & DEPLOYMENT TEAM], with [USER GROUP]). For each use case, write two or three real questions users would ask. *Output:* agreed questions per use case.

2.  **Break each question into data needs** ([MODELING & DEPLOYMENT TEAM]). List the facts and calculations each question requires. For example, "Why is the model rating 7 and the final rating 6?" needs current inputs, factor contributions, the final rating and the override reason. *Output:* data needs per use case.

3.  **Group data needs into tools** ([MODELING & DEPLOYMENT TEAM] and [PLATFORM TEAM]). Merge overlapping needs into the draft tool list below. Each tool is one deterministic task; judgment stays with the agent. *Output:* confirmed tool list.

4.  **Map each tool to endpoints** ([PLATFORM TEAM]). For every tool, record the endpoints it needs, the system and owner behind each, and whether each exists, needs changes, or must be built. Confirm in particular: whether the engine can return factor contributions, where the final rating and override reason live, whether what-ifs can run in a sandbox, which shared views feed each scorecard input, and which channels each tool must serve (embedded, analytical or both). *Output:* the Endpoints and Exists columns below, filled in.

5.  **Define each tool's contract** ([MODELING & DEPLOYMENT TEAM]). Inputs, outputs, required labels, the tool description, and test cases. Confirm a runnable reference implementation exists for testing. Check each tool against Appendices A and B. *Output:* a spec per tool.

6.  **Prioritize use cases** ([PRODUCT TEAM]). Score business impact and readiness from the tools' status, note blockers, and assign a phase. *Output:* the priority table below, filled in.

7.  **Governance review** ([MODEL RISK TEAM]). Agree how MCP outputs and agent explanations are treated under model governance, using the risks in Appendix B. *Output:* review outcome and any conditions.

8.  **Finalize ownership and the build plan** (all). Record who builds, tests and maintains each tool, and the phase 1 scope. *Output:* signed-off design.

### Draft tool list

| Tool                               | What it returns                                                                                         | Serves use cases | Endpoints needed ([PLATFORM TEAM]) | Exists today? |
|------------------------------------|---------------------------------------------------------------------------------------------------------|------------------|--------------------------------------|---------------|
| T1. Get scorecard inputs           | A borrower's current quantitative and qualitative inputs, with source and as-of date                    | 1, 2, 3, 4, 6, 8 |                                      | To confirm    |
| T2. Get input history              | Inputs from prior periods                                                                               | 4, 6             |                                      | To confirm    |
| T3. Run model (sandboxed)          | Model-implied rating for a given set of inputs and model version; writes nothing                        | 3, 4, 9, 10      |                                      | To confirm    |
| T4. Get rating drivers             | Each factor's contribution to the model rating                                                          | 1, 3             |                                      | To confirm    |
| T5. Get final rating and overrides | Final rating, override direction, notches and stated reason; single borrower or portfolio               | 1, 2, 7          |                                      | To confirm    |
| T6. Find peer borrowers            | Comparable borrowers by industry and size band, with ratings and key ratios                             | 8                |                                      | To confirm    |
| T7. Run portfolio batch            | Model ratings across a set of borrowers, under one or two model versions                                | 5, 7, 9          |                                      | To confirm    |
| T8. Get model metadata             | Model versions, input definitions and scorecard cutoffs                                                 | 9, 10            |                                      | To confirm    |
| T9. Check model reliability        | Where a borrower falls on the reliability map, a confidence level for its model rating, and the reasons | 2                |                                      | To confirm    |

Use case 4 also needs an event when new financials are posted. That is a trigger for the agent, not a tool.

### Use case readiness and priority

| Use case                        | Tools needed                     | Business impact     | Blockers or dependencies                          | Priority     |
|---------------------------------|----------------------------------|---------------------|---------------------------------------------------|--------------|
| 1\. Explain the rating          | T1, T4, T5                       |  |                                                   |  |
| 2\. Model reliability check     | T1, T5, T9                       |                     | Reliability map must be built and validated first |              |
| 3\. What-if analysis            | T1, T3, T4                       |  |                                                   |  |
| 4\. Re-rating on new financials | T1, T2, T3, new-financials event |  |                                                   |  |
| 5\. Portfolio early warning     | T7                               |  |                                                   |  |
| 6\. Data quality checks         | T1, T2                           |  |                                                   |  |
| 7\. Override analytics          | T5, T7                           |  |                                                   |  |
| 8\. Peer comparison             | T1, T6                           |  |                                                   |  |
| 9\. Model change impact         | T7, T8                           |  |                                                   |  |
| 10\. Automated test generation  | T3, T8                           |  |                                                   |  |

Priority weighs two things: business impact, and how soon a use case can be delivered given which of its tools already exist.

# Appendix

## Appendix A: Design principles

Seven rules every tool should follow:

1.  **Use cases first.** Build only the tools a use case needs; keep the set small.

2.  **Read-only and sandboxed in version 1.** Nothing writes to a system of record.

3.  **Real inputs only.** Inputs come from the system of record; any user change is explicit and flagged.

4.  **Label every output.** Model-implied or final rating, model version, financial statement date.

5.  **Run as the user.** The caller's own permissions, and every call logged.

6.  **Stable contract.** The MCP talks to a versioned interface, with tool definitions generated from the model spec.

7.  **Build once, serve every channel.** Tools live in one shared core and stay free of any one AI vendor's features. Thin adapters handle each channel: an MCP endpoint for AI clients, and a plain API for platforms whose agent cannot speak MCP. Environment, authentication and network location are configuration, not code.

## Appendix B: Traps and side effects

The rating engine only calculates, so it cannot break anything by itself. The risks come from what the MCP connects to, and how people read its answers.

| Risk                | What could happen                                                           | Guardrail                                                                  |
|---------------------|-----------------------------------------------------------------------------|----------------------------------------------------------------------------|
| Made-up inputs      | The agent fills in a missing ratio, and the rating looks official but isn't | Inputs only from the system of record                                      |
| Wrong rating quoted | Someone repeats the model's 7 as the borrower's rating                      | Every output labeled; final rating from a separate tool                    |
| Hidden dependencies | Another team changes a shared view, and a scorecard input silently changes  | Versioned contract, input lineage map, scheduled checks on known borrowers |
| Too much access     | The MCP runs on a broad account and reaches more than the user can          | Run as the user; read-only tools                                           |
| Load on production  | Heavy agent queries slow live systems                                       | Replicas or snapshots for reads; rate limits                               |
| Outdated tools      | A new model version ships, but the tool still describes the old one         | Tool definitions generated from the model spec                             |

The lineage map and versioned contract also close today's gap: changes to shared views that feed scorecard inputs get reviewed with [MODELING & DEPLOYMENT TEAM].

## Appendix C: Placeholder reference

Team and group names in this document are placeholders in square brackets. Before internal use, replace each one with the actual team, group or owner name (a find-and-replace on the bracketed text works).

| Placeholder                    | Replace with                                                                                                    |
|--------------------------------|-----------------------------------------------------------------------------------------------------------------|
| [MODELING & DEPLOYMENT TEAM] | The team that builds, implements and deploys the rating models, and represents the rating owners in this effort |
| [PLATFORM TEAM]              | The technology team that owns the platform, orchestration layer and infrastructure                              |
| [PRODUCT TEAM]               | The product management team that owns priorities and the roadmap                                                |
| [MODEL RISK TEAM]            | The model risk management or validation function                                                                |
| [RISK MANAGEMENT]            | The risk management organization, including the credit officers who own final ratings                           |
| [USER GROUP]                 | The business users of the rating, such as underwriters and credit officers                                      |
| [AGENT DESIGN TEAM]          | The group designing the agent that calls the MCP                                                                |
