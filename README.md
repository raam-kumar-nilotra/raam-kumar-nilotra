<div align="center">

# Raam Kumar S

**Product Owner · Platform & Group PM**

Owned product and delivery decisions for a European deep-tech company across 50+ concurrent projects — and kept building the tools my own product process needed. That's the part that stuck: closing the gap between a problem and a shipped fix, usually by building the tool rather than asking for it.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect%20or%20DM-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raamkumar-nilotra/)
[![Email](https://img.shields.io/badge/Email-raam.kumar%40nilotra.org-D14836?style=flat&logo=gmail&logoColor=white)](mailto:raam.kumar@nilotra.org)
[![Portfolio](https://img.shields.io/badge/Portfolio-nilotra.org-000000?style=flat&logo=cloudflare-pages&logoColor=white)](https://main.raamkumar-portfolio.pages.dev/)

</div>

---

## Projects

### [docsync-ai](https://github.com/raam-kumar-nilotra/docsync-ai)
**Problem:** documentation rots because it's a manual step nobody has time for after a push.
**What it does:** a multi-agent doc pipeline. On every push, it classifies the diff/commit messages, then runs four specialist LLM agents in parallel — API reference, user guide, changelog, architecture doc — synthesizes and validates their output, commits it to a `docs` branch, builds the MkDocs site, and pushes it to `gh-pages`. No GitHub Actions in the loop; the whole thing is orchestrated in Python via FastAPI + `asyncio.gather` + PyGitHub.
**Stack:** Python, FastAPI, LlmAgent (Gemini / Ollama / OpenRouter), MkDocs, Docker.

### [claude-loop-engineering](https://github.com/raam-kumar-nilotra/claude-loop-engineering)
**Problem:** dev feedback loops still route through a human relaying error output back to the tool that produced it.
**What it does:** Claude Code hooks + slash commands that close the loop directly — a `Stop` hook runs the test suite when Claude finishes and rewakes it to fix failures with zero input from me; a `PostToolUse` hook runs `tsc --noEmit` on edited TS files and does the same for type errors. `/greenloop` starts a session that won't stop until everything's green. Token cost on success: zero — output is suppressed unless something fails.
**Stack:** Shell, Claude Code hooks/skills config.

### [raamkumar-portfolio](https://main.raamkumar-portfolio.pages.dev/)
**What it is:** this profile's companion site — the case-study-driven hiring pitch version of this same work, deployed on Cloudflare Pages.
**Stack:** TypeScript, React, CSS.

---

## How I approach building these

- **If a task doesn't require judgment, it shouldn't require a person.** Building the tool is usually faster than repeating the task — see `claude-loop-engineering` and the automation half of `docsync-ai`.
- **Signal beats status.** Tools that answer "what's actually true right now" beat another dashboard someone has to remember to check.
- **Own the connective layer, not just the feature.** The highest-leverage work is usually the plumbing between systems that don't talk to each other yet.

---

<div align="center">

Hiring for Product Owner, Platform PM, or Group PM roles — especially where technical depth and hands-on AI tooling experience matter?

[📧 Email](mailto:raam.kumar@nilotra.org) · [💼 LinkedIn](https://www.linkedin.com/in/raamkumar-nilotra/) · [📅 15-min intro call](https://meetings-na2.hubspot.com/agileraam)

</div>
