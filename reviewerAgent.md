# Markdown-based impact-aware code reviewer for GitHub Copilot with GitLab, React, .NET and SQL

Your agent will be a set of Markdown files committed to the repo, not a service. Copilot reads these files and uses its own code search to trace the impact of a change. Two gaps shape the design:

- **No native GitLab support.** The search results I found say Copilot's built-in code review works only on GitHub Pull Requests, with no official integration for GitLab merge requests. You have to hand Copilot the diff yourself, either from the local git branch or through a GitLab MCP server or the `glab` CLI.
- **No persistent project memory.** Copilot can't hold the whole repo in context. A Markdown project map gives it the "overall project context" it would otherwise lack.

---

## 1. File structure

Copilot reads these Markdown customization files (confirmed in the search results):

| File                                                          | Role                                                         | Use for this reviewer                               |
| ------------------------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------- |
| `.github/copilot-instructions.md`                             | Always-on, repo-wide context                                 | Short stack summary and pointers to the project map |
| `.github/instructions/*.instructions.md` with `applyTo` globs | Path-scoped rules                                            | Separate review rules for React, .NET and SQL       |
| `.github/agents/*.agent.md`                                   | Custom agent: YAML frontmatter plus a Markdown system prompt | The reviewer persona                                |
| `.github/prompts/*.prompt.md`                                 | Slash commands you run on demand                             | `/review-mr` and `/impact-analysis`                 |

Suggested layout:

```
.github/
  copilot-instructions.md
  agents/
    impact-reviewer.agent.md
  instructions/
    react.instructions.md
    dotnet.instructions.md
    sql.instructions.md
  prompts/
    review-mr.prompt.md
docs/
  project-map/
    00-architecture.md
    01-feature-map.md
    02-api-contract-map.md
    03-db-map.md
    04-shared-code-hotspots.md
```

The `docs/project-map/` files are the core of this approach. The agent can't know which features depend on which code unless you write it down.

---

## 2. The project map

Keep the files short and structured, so the agent can search them quickly.

**`01-feature-map.md`** links each business feature to its code:

```markdown
## Feature: Order Checkout

- UI: src/web/features/checkout/\*\* (CheckoutPage, useCheckout hook)
- API: POST /api/orders, GET /api/orders/{id}
- Backend: OrdersController -> OrderService -> OrderRepository
- DB: Orders, OrderItems, usp_CreateOrder
- Depends on: Pricing, Inventory
- Tests: Orders.Tests/OrderServiceTests.cs, e2e/checkout.spec.ts
```

**`02-api-contract-map.md`** is the most valuable one for a React plus .NET project. It shows which React code calls which endpoint, and which DTOs are involved:

```markdown
| Endpoint             | .NET controller/action | Request/Response DTO | React callers                            |
| -------------------- | ---------------------- | -------------------- | ---------------------------------------- |
| GET /api/orders/{id} | OrdersController.Get   | OrderDto             | features/orders/api.ts, OrderDetails.tsx |
```

**`03-db-map.md`** lists each table or stored procedure, the .NET code that uses it, and the features that depend on it:

```markdown
| Table / SP | Used by (repo/service)         | Features affected        |
| ---------- | ------------------------------ | ------------------------ |
| Orders     | OrderRepository, ReportService | Checkout, Reports, Admin |
```

**`04-shared-code-hotspots.md`** lists high-risk shared code, such as common components, base classes, auth middleware, shared DTOs and utility libraries, with what depends on each.

**Keeping the map fresh:**

- Ask Copilot agent mode to generate a first draft: _"Scan the solution and draft docs/project-map/02-api-contract-map.md."_ Then have a developer review it.
- Add an MR checklist item: "Updated project map if endpoints, tables, or shared components changed."
- Have the reviewer agent flag when a diff makes the map stale.

---

## 3. The reviewer agent

`.github/agents/impact-reviewer.agent.md`:

```markdown
---
description: Reviews code changes and reports which features, APIs, DB objects and tests are impacted.
tools:
  - codebase
  - terminal
---

You are a senior reviewer for a React (frontend), .NET (backend) and SQL (database) application.
You review changes in context of the whole project and do NOT modify code unless asked.

## Step 1 - Get the change

- If the user provides a diff or MR, use it.
- Otherwise run: `git fetch origin && git diff origin/main...HEAD --stat` and then the full diff.
- List changed files grouped by layer: React / .NET / SQL / config / tests.

## Step 2 - Load project context

Read docs/project-map/\*.md first. Use it as the starting point, but verify against actual code.
If the map and code disagree, say so explicitly.

## Step 3 - Trace impact (do this for every changed symbol)

- .NET: changed public method/DTO/interface -> search all usages across the solution.
  Check controllers, services, repositories, DI registrations, background jobs.
- API: changed route, verb, request/response shape -> find React callers and API client code.
- React: changed shared component/hook/context/type -> search all importers.
- SQL: changed table/column/SP/index/migration -> search repositories, EF models,
  raw SQL, stored procedure calls, reports.
- Config: appsettings, env vars, feature flags -> find consumers.

## Step 4 - Report in this format

1. **Summary** of the change (2-3 lines)
2. **Impacted features** (from the feature map, plus anything newly discovered)
3. **Impact table**: Changed item | Affected code (file paths) | Risk (High/Med/Low) | Why
4. **Breaking-change checks**: API contract, DB schema/backward compatibility, migrations, auth
5. **Test gaps**: existing tests that cover this vs. tests to add/update
6. **Code review findings** by severity: Critical / Warning / Suggestion
7. **Project map updates needed**

## Rules

- Cite file paths for every claim. Never claim something is impacted or safe without a search result.
- If you could not verify something, list it under "Not verified" instead of guessing.
- Do not assume; ask for the MR/diff if you cannot find it.
```

The tool names under `tools:` (`codebase`, `terminal`) come from a documented example. They vary between VS Code and Copilot versions, so choose them from the tool picker in your editor.

---

## 4. Path-scoped review rules

Use `applyTo` so each layer is reviewed against its own checklist. Example, `.github/instructions/sql.instructions.md`:

```markdown
---
applyTo: "**/*.sql,**/Migrations/**"
description: Review checklist for SQL and migrations
---

- Flag dropped/renamed columns or tables and list every .NET usage.
- Flag new NOT NULL columns without defaults (breaks existing rows/deploys).
- Check index impact on large tables and missing indexes for new filters/joins.
- Check migration is backward compatible with the currently deployed API version.
- Flag SELECT \*, missing transaction handling, and non-parameterized dynamic SQL.
```

Make similar files for React and .NET:

- **React** (`**/*.tsx,**/*.ts`): prop and type changes in shared components, hook dependency arrays, API client changes, state or context changes, accessibility.
- **.NET** (`**/*.cs`): public signature changes, DI lifetimes, async/await misuse, nullable handling, EF query changes, authorization attributes, DTO changes.

---

## 5. Getting the GitLab diff to Copilot

| Option                      | How                                                                                                                                                    | Effort |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------ |
| **A. Local git (simplest)** | Check out the MR branch, then the agent runs `git diff origin/main...HEAD`                                                                             | None   |
| **B. `glab` CLI**           | `glab mr checkout <id>`, `glab mr diff <id> --raw`, `glab mr view <id> --comments`                                                                     | Low    |
| **C. GitLab MCP server**    | Register it in VS Code so Copilot agent mode can fetch MR metadata and diffs by itself. You'd authenticate with OAuth or a token with suitable scopes. | Medium |

Options B and C came from the web search results, so check the current GitLab docs for exact setup before you rely on them. I'd start with A, since the agent only needs a checked-out branch.

Optional prompt file, `.github/prompts/review-mr.prompt.md`:

```markdown
---
description: Impact-aware review of the current branch against main
agent: impact-reviewer
---

Review my current branch against origin/main following your workflow.
MR description (optional): ${input:mrDescription}
```

(The `agent:` frontmatter key is an assumption on my part. I didn't confirm it in the search results, so check that your Copilot version supports it. If it doesn't, select the agent in the chat dropdown and type the prompt.)

---

## 6. What to expect

This approach can:

- Trace usages of changed code across React, .NET and SQL using Copilot's code search.
- Name the affected features and tests using your feature map.
- Enforce a consistent review format and per-layer checklists.

It can't:

- Review automatically on every GitLab MR, because a developer has to run it in their IDE. For auto-triggered reviews you'd need a GitLab CI job calling an LLM API, which is a later step.
- Guarantee full coverage. Search-based tracing can miss reflection, dynamic routes, string-built SQL or runtime configuration. The "Not verified" section is there to surface those cases.
- Stay accurate if the project map goes stale.

---

## Suggested rollout

1. Create `copilot-instructions.md` and the agent file.
2. Generate and review the API contract map and the DB map first. They catch the most cross-layer breakage.
3. Add the three `.instructions.md` files.
4. Pilot the agent on a few recent real MRs and compare its output with what reviewers actually found. Then tune the prompt.

Some questions that would help me tailor this:

- Are you on VS Code or Visual Studio? Customization support differs between them.
- Is the backend a monolith or several services? Several services need a cross-repo map.
- Do you use EF Core with migrations or hand-written SQL and stored procedures?
- Are you on GitLab.com or self-managed?

I can write the full `copilot-instructions.md`, the React and .NET instruction files, or a script that generates the first draft of the project map.
