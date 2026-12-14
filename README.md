📍 **Milan, Italy** · **Rust + TypeScript + Python** · **Co-founder of [Loopback](https://loopback.so): from ticket to release, verified**
 
![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/-MCP_Protocol-000000?style=flat-square&logo=anthropic&logoColor=white)
![VS Code](https://img.shields.io/badge/-VS_Code-007ACC?style=flat-square&logo=visual-studio-code&logoColor=white)
 
> For seven years my day job has been keeping mission-critical capital markets systems running at one of Europe's largest banks. Most of software's cost isn't writing new code. It's the ticket that lands at 9am and has to become a safe, tested release. Models can now write the fix. What's missing is the layer that makes their work trustworthy on real codebases: the right context going in, verified work coming out. That's what we're building.
 
## What we're building
 
### [Loopback](https://loopback.so) · The AI support engineer for software teams
 
A ticket comes in. Loopback diagnoses the cause in your code and logs, drafts the reply to the customer, and prepares the fix on its own branch. Before any pull request opens, the fix has to pass mechanical verification and your test suite. You approve the release once; Loopback merges, tags, ships, and tells the customer which version fixes their issue.
 
Co-founded with **Antonio Verdiglione** (founder of [Litlyx](https://litlyx.com)). Free for public repositories, with plans for SaaS teams, solo developers, and software houses.
 
**Powered by vexp ↓**
 
---
 
### [vexp](https://vexp.dev) · The local-first context & verification engine under Loopback
 
AI agents burn most of their budget exploring a codebase before writing a line, then "finish" tasks while leaving broken references three files away. vexp fixes both ends. It builds a live AST-level dependency graph of your code and feeds any agent only what the task touches, then checks the agent's work mechanically against that same graph when it says it's done. No model grades anything: the verdict comes from git, tree-sitter, and the code graph.
 
Native Rust daemon and code-graph engine, MCP server, VS Code extension with an LSP bridge, and a self-hosted SDK.
 
| | |
|--------|-------|
| **Traction** | **$130K+ gross sales** on AppSumo · **33,000+ installs** (VS Code Marketplace, npm, Open VSX) |
| **Benchmark** | **81.7% resolved on SWE-bench Pro** at $1.52 per task |
| **Context** | 74% fewer tokens on a public example (8,247 → 2,140) |
| **Coverage** | 17 agents (Claude Code, Cursor, Copilot, Windsurf, Zed, Codex, Cline, Aider…) · 34 languages via tree-sitter |
| **Architecture** | Single native binary · 100% local · zero network calls |
 
**→** [vexp.dev](https://vexp.dev) · [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=Vexp.vexp-vscode) · [Open VSX](https://open-vsx.org/extension/Vexp/vexp-vscode) · [npm CLI](https://www.npmjs.com/package/vexp-cli)
 
---
 
### [Brain0](https://github.com/Brain0-ai/brain0) · The black box for AI-written code *(open source, with Antonio)*
 
A passive decision graph that links every commit to the agent prompts behind it. It detects drift between what an agent said it did and what it actually changed, audits what agents read (DLP), scores risk from evidence, gives coding agents MCP memory, and signs provenance attestations. One command, offline by default. Rust core (14 crates), TypeScript/PixiJS graph GUI, Apache-2.0. **278 ⭐**
 
### [Horizon](https://github.com/Vexp-ai/horizon) · Verification-first local models *(open-source research)*
 
A verification layer that lets a 7B open-weight model on a 16 GB consumer machine check its own coding and STEM answers before returning them: sandboxed test execution, symbolic math checking, best-of-N selection, and an agentic repair loop. Average across six benchmarks: **64.9 → 79.2** (HumanEval 79 → 99, MBPP 72 → 92), close to a 671B teacher at 82.1.
 
---
 
## Other things I've shipped
 
### [Quibo](https://quibo.cc) · Write nothing. Approve everything.
 
Agentic SEO engine: a twelve-stage pipeline that plans a month of articles, drafts each one in your brand voice, and publishes to your CMS (WordPress, Shopify, Webflow, Wix, Ghost, HubSpot, Sanity, Framer, Blogger) after you approve it. Dogfooded on vexp.dev over six months: **4.67K Google clicks at 3.1% CTR and 3.3K AI citations**.
 
### [VaultScan](https://vaultscan.site) · Find the security holes in your AI-built app
 
Upload a project built with Lovable, Replit, Bolt, or Cursor; get back a security scan, a database connection audit, and one paste-ready fix prompt for the tool that built it.
 
### [Lumigo](https://lumigo.tv) · AI-powered entertainment discovery
 
Movie and TV discovery with a mood-based AI search agent. **500K+ page views and 30K users with €0 marketing.** Co-founded; owned product, architecture, and go-to-market end to end.
 
---
 
## The pattern
 
Find a real problem, ship fast, get users without a marketing budget.
 
| Year | Project | What happened |
|------|---------|---------------|
| 2026 | **[Loopback](https://loopback.so)** | AI support engineer: from ticket to verified release, co-founded with Antonio Verdiglione |
| 2026 | **[vexp](https://vexp.dev)** | Context & verification engine for AI coding agents: $130K+ AppSumo sales, 33K+ installs |
| 2026 | **[Brain0](https://github.com/Brain0-ai/brain0)** | Open-source black box for AI-written code (278 ⭐), built with Antonio Verdiglione |
| 2026 | **[Horizon](https://github.com/Vexp-ai/horizon)** | Open research: 7B local model from 64.9 to 79.2 avg with verification |
| 2026 | **[Quibo](https://quibo.cc)** | Agentic SEO engine: 3.1% CTR, 3.3K AI citations in six months on vexp.dev |
| 2026 | **[VaultScan](https://vaultscan.site)** | Security scanner for AI-built apps |
| 2025 | **[Lumigo](https://lumigo.tv)** | AI entertainment discovery: 500K page views, 30K users, €0 marketing |
| 2022 | **Fantagoverno** | Political engagement game: MVP in 4 weeks, 6K users in 3 months |
| 2021 | **Clicmon** | Gen Z sustainable marketplace: 9-person team, 42% waitlist conversion, €1.32 CAC, featured in Politecnico di Milano's Circular Economy Report 2023 |
 
## Day job (7 years)
 
**Software Analyst → Team Leader** at **Intesa Sanpaolo** (via Exprivia S.p.A.), capital markets
 
Seven years on mission-critical financial markets systems at one of Europe's largest banks. Started on enterprise integrations across trading, front-office, and core banking (IBM MQ, WebSphere, SQL, Python, Unix), cutting deployment time 40% with CI/CD. Promoted to Team Leader: I now lead application maintenance with a team of 6, owning SLAs, budgets, and direct relationships with trading desks. 99.9% uptime. ECB/ECMS regulatory reporting delivered on schedule.
 
Every day I see the gap between a ticket and a safe release. Loopback is built from that.
 
## Connect
 
[![Loopback](https://img.shields.io/badge/-loopback.so-000000?style=flat-square&logo=safari&logoColor=white)](https://loopback.so)
[![vexp](https://img.shields.io/badge/-vexp.dev-000000?style=flat-square&logo=safari&logoColor=white)](https://vexp.dev)
[![LinkedIn](https://img.shields.io/badge/-Nicola_Alessi-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nicolalessi)
