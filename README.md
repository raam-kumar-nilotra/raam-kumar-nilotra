<h1 align="center">Raam Kumar S</h1>

<p align="center">
  <strong>Product Owner → Product Manager</strong> · Deep-tech · Applied AI tooling
</p>

<p align="center">
  4 years turning ambiguous problems into shipped product in a deep-tech startup-scaleup —<br/>
  as Product Owner, Scrum Master, and delivery lead across 50+ concurrent projects.<br/>
  <em>When the tool my process needed didn't exist, I built it. That became the more interesting problem.</em>
</p>

<p align="center">
  <a href="https://main.raamkumar-portfolio.pages.dev/"><img src="https://img.shields.io/badge/Portfolio-nilotra.org-000000?style=flat&logo=cloudflare-pages&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/raamkumar-nilotra/"><img src="https://img.shields.io/badge/LinkedIn-Connect%20or%20DM-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:raam.kumar@nilotra.org"><img src="https://img.shields.io/badge/Email-raam.kumar%40nilotra.org-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://meetings-na2.hubspot.com/agileraam"><img src="https://img.shields.io/badge/Book-15--min%20intro%20call-FF7A59?style=flat&logo=hubspot&logoColor=white" alt="Intro call"/></a>
  <img src="https://img.shields.io/badge/PSPO%20II-Scrum.org-009FDA?style=flat&logo=scrumalliance&logoColor=white" alt="PSPO II"/>
</p>

---

## How I work

I try to solve the *right* problem before I solve the problem well. In practice that's a repeatable loop, and it's the through-line in everything below:

**Discover** the real problem — separate the symptom from the cause · **Validate** it's worth solving — with signal, not opinion · **Prioritize** ruthlessly — decide what *not* to build and why · **Build** the smallest thing that tests the bet · **Deliver** measurable value — and kill it if the signal doesn't hold.

> *Most product problems aren't roadmap problems. They're systems problems wearing a roadmap costume. When a backlog is unclear, the reflex is "write more detailed tickets." When status is opaque, the reflex is "add a meeting." Both treat the symptom. I look for where the cause actually lives — usually the plumbing between the customer and the first artifact of what they meant.*

---

## Selected work

Each project below is written as a product decision, not a feature list: *what was broken, how I knew, why I built this and not that, and what it changed.*

### 🔧 docsync-ai — self-healing documentation pipeline <sub>(private repo)</sub>

<!-- DEMO GIF: record docsync-ai regenerating docs on a push, save as assets/docsync-demo.gif, then uncomment ↓ -->
<!-- <p align="center"><img src="assets/docsync-demo.gif" alt="docsync-ai regenerating docs on push" width="80%"/></p> -->

| | |
|---|---|
| **Problem** | Documentation rots. Not because engineers don't care — because updating it is a manual step that lands *after* the push, when attention has already moved on. The cost is invisible until an onboarding dev or a customer hits stale docs. |
| **Discovery & validation** | The tell wasn't "our docs are bad" — it was *when* they went stale: always right after a merge, never during. That located the failure at the hand-off, not the writing. If the trigger is a `git push`, the fix has to live at the push, not in someone's calendar. |
| **Prioritization / decision** | The obvious build is a GitHub Action that regenerates one doc. I rejected that: one doc type doesn't cover the real surface (API, guides, changelog, architecture each rot differently), and CI-coupling makes it brittle and hard to reason about. I chose a **standalone multi-agent orchestrator** — four specialist agents run *in parallel*, output is synthesized and validated before anything ships. Higher upfront cost, but it treats docs as a system, not a file. |
| **Build** | Python + FastAPI orchestration; `asyncio.gather` fans out four LLM agents (API reference, user guide, changelog, architecture); a synthesis-and-validation pass gates the output; PyGitHub commits to a `docs` branch, builds the MkDocs site, and pushes to `gh-pages`. Model-agnostic (Gemini / Ollama / OpenRouter), Dockerized. No GitHub Actions in the loop. |
| **Value delivered** | Docs regenerate on *every* push with zero human step — the manual bottleneck is designed out entirely. The architecture generalizes: any push-triggered, multi-perspective content problem drops into the same pipeline. |

<sub>**Stack:** Python · FastAPI · asyncio · multi-agent LLM (Gemini/Ollama/OpenRouter) · PyGitHub · MkDocs · Docker</sub>

### ⚙️ [claude-loop-engineering](https://github.com/raam-kumar-nilotra/claude-loop-engineering) — zero-copy-paste agentic dev loop

<!-- DEMO GIF: record /greenloop closing the test→fix loop, save as assets/greenloop-demo.gif, then uncomment ↓ -->
<!-- <p align="center"><img src="assets/greenloop-demo.gif" alt="/greenloop closing the loop" width="80%"/></p> -->

| | |
|---|---|
| **Problem** | Even with AI coding tools, the feedback loop still routes through a human: the tool errors, *you* read the error, *you* paste it back. The human is a message-relay in a loop that could close itself. |
| **Discovery & validation** | Dogfooded on my own workflow — I measured where my attention actually went during agentic sessions and it was overwhelmingly relaying test/type output back to the model. That's judgment-free work sitting in a judgment-holder's seat. Textbook signal for automation. |
| **Prioritization / decision** | I deliberately scoped *out* a heavyweight framework. The leverage was in two hooks, not a platform. Constraint that shaped the design: **zero token cost on success** — the loop must be free when things pass, or nobody keeps it on. |
| **Build** | Claude Code hooks + slash commands. A `Stop` hook runs the test suite when the agent finishes and re-wakes it to fix failures with no input from me; a `PostToolUse` hook runs `tsc --noEmit` on edited TS and does the same for type errors. `/greenloop` opens a session that won't stop until everything's green. Output suppressed unless something fails (~15 tokens on failure, zero on pass). |
| **Value delivered** | The human moves from error-relay to goal-setting. Framed as loop tiers — inner (edit→typecheck→fix), outer (task→test→fix), meta (plan→implement→verify) — so the pattern is teachable, not just a personal hack. |

<sub>**Stack:** Shell · Claude Code hooks/skills · stack-agnostic test/typecheck config</sub>

### 🌐 [raamkumar-portfolio](https://main.raamkumar-portfolio.pages.dev/) — the case-study version of this work

The companion hiring site: the same builds told as full product case studies, plus the on-the-job outcomes below. <sub>**Stack:** TypeScript · React · CSS · Cloudflare Pages</sub>

---

## What the work produced on the job

Four years as Product Owner / Scrum Master in a deep-tech startup-scaleup. The repos above are how I build; these are what the building was *for* — real delivery outcomes across 50+ concurrent projects:

| Outcome | What it was |
|---|---|
| **12–20 hrs/mo saved** per project admin | Replaced manual tool upkeep and weekly status compilation with an agentic CLI — redirecting hours from admin to judgment. |
| **4 fragmented systems → 1 signal layer** | Unified HR, project management, code quality, and repo data into a single delivery-signal surface, so prioritization ran on shared truth instead of four stale exports. |
| **Requirements intake, re-designed** | Built a direct customer intake tool (text/voice) that interrogates an idea into a PRD with acceptance criteria — closing the gap where customer intent degrades before it reaches the roadmap. |
| **50+ concurrent projects** | Scope of the product and delivery decisions the above tooling supported. |

---

## Long-term direction

Alongside product work, I'm building toward something bigger: an open, evergreen research infrastructure — a system that closes the loop from *reality → evidence → knowledge → research → decision → outcome → learning*, so that reasoning and provenance compound instead of evaporating in someone's chat history.

The thesis: most "AI research tools" today answer *what's similar* (vector search) or *what's related* (a graph). Very few answer *what's true, traceable, and worth remembering* — decisions that carry their evidence and assumptions with them, knowledge that updates instead of rotting, all on open standards (Markdown, Git, structured metadata) instead of vendor lock-in. It's the same instinct behind docsync-ai and claude-loop-engineering above, aimed at a bigger target.

📖 **[rk-product-sense-site](https://github.com/raam-kumar-nilotra/rk-product-sense-site)** — the public build log: articles, teardowns, and research artifacts, published as the system gets built, each one evidence-backed and traceable to its sources.

---

## Operating principles

- **Ship the decision, not the deck.** A status update that doesn't change what happens next is overhead.
- **The backlog is a hypothesis, not a to-do list.** If it isn't testable against a real outcome, it isn't ready to build.
- **Signal beats status.** If you need a meeting to know what's shipping, the data layer is broken.
- **Say no with a reason.** A clear no beats a vague maybe — ambiguity is the expensive option.
- **Build what you'd otherwise have to ask for.** If the tool doesn't exist yet, that's usually the real problem to solve.

---

<p align="center">
  Hiring for <strong>Product Owner, Product Manager, or Platform PM</strong> roles —<br/>
  especially where technical depth and hands-on AI tooling actually matter?
</p>

<p align="center">
  <a href="mailto:raam.kumar@nilotra.org">📧 Email</a> ·
  <a href="https://www.linkedin.com/in/raamkumar-nilotra/">💼 LinkedIn</a> ·
  <a href="https://meetings-na2.hubspot.com/agileraam">📅 15-min intro call</a> ·
  <a href="https://main.raamkumar-portfolio.pages.dev/">🗂️ Full case studies</a>
</p>
