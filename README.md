<h1 align="center">Gabriel Belisario</h1>

<p align="center">
  <b>AI Engineer</b> · Custom AI agents and engineering autopilot for B2B SaaS<br>
  In your stack: .NET, Python, TypeScript/Node.js, Go.<br>
  Guardrails, evals and fail-closed controls from day one.
</p>

<p align="center">
  <a href="https://gabrielbels.github.io"><img alt="Website" src="https://img.shields.io/badge/website-gabrielbels.github.io-4338ca?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/gabrielbels/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-gabrielbels-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:gabriel.mhb@gmail.com"><img alt="Email" src="https://img.shields.io/badge/email-gabriel.mhb%40gmail.com-111827?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

---

## 🚀 Featured work

| Project | What it is | Proof |
|---|---|---|
| **[Integridens](https://gabrielbels.github.io/case-study-integridens.html)** | AI agents in production at a dental-insurance billing SaaS I co-founded. The model navigates; deterministic code does everything that has to be exact. | Zero claim statuses set by hand · every agent run reports to Discord, with screenshots on failure · zero reviews triggered by hand · 800+ tests on the agent pipeline · US$0.21 per agent run |
| **Mira** | Autonomous AI engineering agent I built: picks up tickets, investigates the codebase, writes the change in an isolated worker and opens the pull request. | Deterministic kernel holds every permission · independent AI review gates each PR · people only approve the merge |
| **[Integricode](https://github.com/GabrielBels/integricode)** | AI pull-request reviewer in .NET 10 on Microsoft Agent Framework. A finding is published only if it points at a real changed line and quotes the requirement. | [Catches an off-by-one that 8 passing tests missed →](https://github.com/GabrielBels/integricode-demo/pull/1) |
| **[agent-ready-mcp-dotnet](https://github.com/GabrielBels/agent-ready-mcp-dotnet)** | Reference MCP server in .NET 10 for agent-ready B2B products. | Tenant isolation · fail-closed writes · PII-free audit · 93 tests and offline evals in CI |

## 🤖 AI agents I run in production

| | |
|---|---|
| **1,600+ statements** | Pulled from 9 insurer portals by AI agents in two months |
| **99.2%** | Of 31,000+ claim records ingested without error |
| **−24% denied value** | Billed value denied by insurers since adoption (21% → 16%) |
| **63 tickets** | Taken from approved spec to merged pull request by agents in 3 weeks, up to 9 at once |
| **15× pull requests** | Merged per week since agents run implement, review, fix and merge (3.8 → 57) |
| **34 posts** | Published on LinkedIn and Instagram by agents in 8 weeks, each approved by a person |

## 🛡️ How I build AI features

> **The model proposes; code decides.** Amounts, permissions and findings are checked in plain code before anyone sees them.

- 🔒 **Untrusted input stays data.** Tickets, pull requests, emails and web pages never become instructions.
- ⛔ **Off by default, fail closed.** New actions start disabled; a run that doesn't add up stops.
- 📏 **Evals before release.** A model change is a measured decision, not a hope.
- 🔁 **Provider-agnostic.** Azure OpenAI, OpenAI and Anthropic behind one `IChatClient`.

## 📈 Production impact

| | |
|---|---|
| **99% failures → reliable** | Reworked a failing saga into an event-driven flow that handles thousands of concurrent provisioning requests |
| **500+ instances** | Migrated customer-specific services into a multi-tenant clustered architecture with demand-based scaling |
| **−95% manual work** | Built migration automation for comparison and merging during platform adoption |
| **−70% latency** | Redesigned the DataLoader strategy of a GraphQL permission layer |
| **−90% infra cost** | Modernized .NET Framework 4.7.2 to .NET 9 on Docker, Linux and PostgreSQL |
| **5 min → 40 s** | Re-engineered a 300k-record CSV ingestion pipeline |
| **7,000+ tests · 37 analyzer rules** | Keep Integridens safe to change with continuous deployment |

## 🤝 Work with me

Start with an Assessment sized to your codebase, then build in two-week sprints you can reprioritize or stop. Directly with me.

| Engagement | Scope | Price |
|---|---|---|
| **[Agent-Ready Assessment](https://gabrielbels.github.io/assessment.html)** | Where AI agents pay off in your product, operations or engineering workflow: architecture, risk review, eval plan and a fixed quote for the build | from **US$2,500** |
| **[Engineering Autopilot](https://gabrielbels.github.io/#autopilot)** | AI agents take your approved tickets to merged pull requests: implement, independent review, fix and test gate, several tickets in parallel | from **US$4,000/sprint** |
| **[Custom AI agents](https://gabrielbels.github.io/#custom-agents)** | RAG agents, autonomous agents, assistants, chatbots and MCP servers, built for your workflow | from **US$4,000/sprint** |
| **Fractional AI Engineer** | Ongoing agent work, eval regression and cost control | from **US$1,800/mo** |
| **Custom project** | Something bigger or different, scoped with you | **on request** |

Free: **[the 8-point Agent-Ready checklist](https://gabrielbels.github.io/agent-ready-checklist.html)** I run before an agent or MCP server goes live.

## 🧰 Toolbox

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET 10](https://img.shields.io/badge/.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Microsoft Agent Framework](https://img.shields.io/badge/Microsoft_Agent_Framework-0078D4?style=flat-square)
![MCP](https://img.shields.io/badge/MCP_C%23_SDK-111827?style=flat-square)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-0078D4?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=flat-square&logo=anthropic&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![MassTransit](https://img.shields.io/badge/MassTransit-1E3A8A?style=flat-square)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
