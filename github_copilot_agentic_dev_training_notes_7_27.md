# Agentic Development with GitHub Copilot
### Detailed Training Notes — Companion to the Slide Deck

*Audience: developers with mixed prior exposure to GitHub Copilot. These notes go deeper than the slides — read them before or after the session to fill in detail there wasn't time to cover live. The deck has grown to 34 slides to cover your org's internal workflows alongside core Copilot fundamentals; consider whether this now fits better as a slightly longer session or a two-part series.*

---

## Table of Contents

**Foundations**
1. [What is GitHub Copilot?](#1-what-is-github-copilot)
2. [VS Code Extensions](#2-vs-code-extensions)
3. [A Tour of Copilot in VS Code](#3-a-tour-of-copilot-in-vs-code)

**Context & Cost**

4. [Application Context](#4-application-context)
5. [Context Rot](#5-context-rot)
6. [Tokenization & Costing](#6-tokenization--costing)
7. [Model Comparison](#7-model-comparison)

**Modes & Agentic Dev**

8. [Modes of Copilot — Overview](#8-modes-of-copilot--overview)
9. [Chat Mode (Ask)](#9-chat-mode-ask)
10. [Agent Mode](#10-agent-mode)
11. [Plan Mode](#11-plan-mode)
12. [Agentic AI Development](#12-agentic-ai-development)

**Structured & Persistent Workflows**

13. [Spec-Driven Development](#13-spec-driven-development)
14. [Memory Bank Patterns](#14-memory-bank-patterns)

**Your Enterprise Platform**

15. [DevAI Sync](#15-devai-sync)
16. [The Dev/QA Workflow Agent](#16-the-devqa-workflow-agent)

**Customize & Extend**

17. [Copilot Instructions](#17-copilot-instructions)
18. [Copilot Skills](#18-copilot-skills)
19. [Copilot Hooks](#19-copilot-hooks)
20. [Copilot Custom Agents](#20-copilot-custom-agents)
21. [MCP Servers](#21-mcp-servers)

**Working Effectively**

22. [How to Talk to AI (Prompting)](#22-how-to-talk-to-ai-prompting)
23. [Security & Responsible Use](#23-security--responsible-use)
24. [Best Practices & Anti-Patterns](#24-best-practices--anti-patterns)

**Beyond the Editor**

25. [Copilot CLI & Agentic Code Review](#25-copilot-cli--agentic-code-review)

**Wrapping Up**

26. [Next Steps for Your Team's Repositories](#26-next-steps-for-your-teams-repositories)
27. [Trade-Offs & Motivating Factors](#27-trade-offs--motivating-factors)
28. [Glossary](#28-glossary)
29. [Further Reading](#29-further-reading)

> **A note on currency:** GitHub Copilot ships new capabilities frequently. Model names, pricing, and exact UI locations change often. Treat specific figures here as "true as of mid-2026" and always check the linked official docs for the current state before making team-wide decisions. Sections on **DevAI Sync** and the **Dev/QA workflow agent** are based on a brief internal description and are intentionally left partly as fill-in-the-blank — confirm exact mechanics with your DevAI Sync documentation before presenting them as settled fact.

---

## 1. What is GitHub Copilot?

GitHub Copilot is an AI pair programmer that integrates directly into your development environment — editor, terminal, and GitHub.com itself. It has evolved considerably since its 2021 preview:

| Year | Milestone |
|---|---|
| 2021 | Technical preview — single-line/block completions (Codex-based) |
| 2022 | General availability |
| 2023 | Copilot Chat launches — conversational AI in the IDE |
| 2024 | Copilot Workspace (issue-to-code), multi-model support begins |
| 2025 | Agent mode reaches GA in VS Code and JetBrains; MCP support rolls out |
| 2026 | Cloud coding agent (issue → PR), Plan mode, agentic code review |

**Four core capabilities to know:**

1. **Code completions** — the classic "ghost text" inline suggestions as you type. Unlimited on all paid plans; doesn't consume premium requests.
2. **Copilot Chat** — a conversational panel for questions, explanations, and generation. You stay in control of every change.
3. **Agent mode** — autonomous, multi-step task execution *inside your IDE*, synchronous — you watch it work.
4. **Coding agent** — a *cloud-based, asynchronous* agent: assign it a GitHub issue and it works in the background, opening a pull request for your review.

A useful mental model: completions are reactive (you type, it predicts); chat is conversational (you ask, it answers); agent mode and the coding agent are goal-driven (you state an outcome, it plans and executes the steps).

**Why this distinction matters for training:** most confusion in teams adopting Copilot comes from not knowing which of these four things they're actually using at a given moment, and therefore having the wrong expectations for autonomy, review needs, and cost.

---

## 2. VS Code Extensions

Copilot in VS Code is powered by **two separate extensions** that you need to install and keep updated together:

| Extension | What it does |
|---|---|
| **GitHub Copilot** | Core extension — powers inline completions (ghost text) and Next Edit Suggestions |
| **GitHub Copilot Chat** | Powers the Chat view, inline chat, Agent mode, and Plan mode |

### Setup checklist
1. Install both extensions from the VS Code Marketplace.
2. Run **"GitHub Copilot: Sign In"** from the Command Palette (`Ctrl/Cmd+Shift+P`).
3. Confirm you have an active subscription — Free, Pro, Pro+, Max, Business, or Enterprise (see [Model Comparison](#7-model-comparison) for what each tier unlocks).
4. Keep VS Code and both extensions updated — Agent mode and Plan mode are relatively new and evolve quickly; older builds may be missing features entirely. Check your version with `code --version`.

### Related and optional extensions
- **GitHub Pull Requests and Issues** — review PRs and manage issues without leaving VS Code.
- **GitHub Actions** — view workflow runs and logs inline.
- **Language-specific extensions** — Copilot's suggestion quality benefits from a properly configured language server (accurate types, symbols, and diagnostics feed Copilot's context).
- **Remote Development / Dev Containers** — keeps Copilot's workspace context and MCP configuration consistent across environments.

---

## 3. A Tour of Copilot in VS Code

A quick orientation to what you'll actually see on screen:

- **Ghost text** — gray, dimmed inline suggestions as you type. `Tab` to accept, `Esc` to dismiss, `Alt/Option+]` and `Alt/Option+[` to cycle alternative suggestions.
- **Inline chat** (`Ctrl/Cmd+I`) — ask for a change directly at your cursor, without leaving the editor. Good for small, localized edits.
- **Chat view** — the full conversation panel. A mode dropdown at the top lets you switch between **Ask**, **Edit**, **Agent**, and **Plan** (see [section 8](#8-modes-of-copilot--overview)).
- **Next Edit Suggestions (NES)** — a newer capability that predicts your *next* likely edit (not just completing the current line), and lets you jump to and accept it with one keystroke.
- **Status bar icon** — shows Copilot's current status and lets you toggle completions on/off globally or per-language.
- **References panel** — expand a chat response's "references" to see exactly which files, instructions, and context Copilot used to generate that answer. This is the best way to debug "why did it suggest that?"

**Practical tip:** if repository custom instructions were used to shape a response, they'll appear in that references list — click through to confirm Copilot is actually reading your `.github/copilot-instructions.md`.

---

## 4. Application Context

"Context" is everything Copilot can see when it generates a response. The single biggest lever for suggestion quality is *what context Copilot has* — more relevant context generally means better answers, but (see [Context Rot](#5-context-rot)) more is not always better, and context is not free (see [Tokenization & Costing](#6-tokenization--costing)).

Context comes from three sources:

### a) Implicit context (Copilot gathers this automatically)
- Currently open and recently viewed files
- Your cursor position and current selection
- The workspace index — a semantic search index over your codebase that lets Copilot find relevant code without you naming files explicitly
- In Agent mode: terminal output, build errors, and the Problems panel

### b) Explicit context (you add it deliberately)
- `#file`, `#selection`, `#codebase` chat variables/references
- Drag-and-drop files or images directly into the chat input
- `@workspace` and other chat participants
- Manually attaching terminal output or the Problems panel

### c) Standing context (always injected, every request)
- `.github/copilot-instructions.md` and path-specific `*.instructions.md`
- `AGENTS.md`
- Tools and resources exposed by connected MCP servers
- (In orgs using it) content published to a shared registry like **DevAI Sync** — see [section 15](#15-devai-sync)

**Rule of thumb:** for anything non-trivial, prefer explicit context (`#file`, `#selection`) over relying on Copilot to infer the right files from the workspace index. It's faster, cheaper (fewer wasted tokens), and more predictable.

### What actually fills the context window
It's useful to think of "context" not just as *categories of information* but as a literal, finite budget that everything competes for. On every single request, the context window is built from:

1. **System instructions & tool schemas** — the built-in instructions that define how Copilot behaves, plus the JSON schema of *every* available tool (including every MCP tool from every connected server, whether you use it that turn or not). This is fixed overhead present on every request, and it grows as you connect more tools.
2. **Custom instructions** — your loaded `copilot-instructions.md`, applicable path-specific instructions, and `AGENTS.md`, whenever they apply to the current request.
3. **Your messages** — every prompt you've sent in the session.
4. **Copilot's responses** — everything it's said back to you so far.
5. **Tool calls and their results** — when Copilot reads a file, runs a terminal command, or searches your codebase, *both* the request and the full output are added to context. This is frequently the single largest consumer — a command with verbose output, or a large file read, can consume a disproportionate share of the budget in one step.
6. **A reserved buffer** — space held back for the model's own response, and (in tools like Copilot CLI) headroom so in-flight tool calls can keep running while housekeeping happens in the background.

You can inspect this composition directly in Copilot CLI with the `/context` command, which breaks down current usage across System Prompt, Custom Instructions, System Tools, MCP Tools, Messages, Free Space, and Buffer as percentages of the total window. This is worth demonstrating live if you have CLI access — it makes "context is a finite, shared budget" concrete instead of abstract.

### Roughly how big is the window?
Context window size **varies by surface and by model**, and advertised maximums are not always what you can actually use in practice:

| Surface | Typical size | Notes |
|---|---|---|
| **Inline completions** | ~8K–16K tokens | A small, local window around your cursor — not your whole file or project |
| **Chat / Agent mode** | Commonly ~128K tokens; up to ~1M tokens on select models | GitHub rolled out million-token context and configurable reasoning depth on select models in mid-2026, available in VS Code, Copilot CLI, and the GitHub Copilot app |
| **What you can actually send** | Often noticeably less than the advertised maximum | The agent harness reserves space for system instructions, tool schemas, and the response buffer — a model with a 400K "context_window" may still cap your usable input (`max_prompt`) well below that |

**Practical implication:** don't assume "the model supports 1M tokens" means you effectively have 1M tokens of usable space for your own content in every surface — check the actual usable limit for the specific model and surface you're using, since GitHub's harness-level constraints can be tighter than the underlying model's raw capability.

### What happens when the window fills up: compaction
In long-running sessions (most visible in Copilot CLI, but the same principle applies conceptually elsewhere), once the context window reaches roughly **80% full**, Copilot automatically starts **compacting** in the background:

1. It takes a snapshot of the current conversation.
2. It asks the model to generate a structured summary — capturing goals, what was done, key technical details, important files, and next steps.
3. It replaces the old conversation history with that summary (keeping original user instructions and any active plan/to-do list).
4. A **checkpoint** — a saved, numbered copy of that summary — is stored, viewable later (`/session checkpoints` in the CLI).

If the window fills to ~95% before compaction finishes, the session briefly pauses to let compaction complete. Without compaction, the alternative would be simply **dropping old messages outright** with no summary — compaction is specifically designed to avoid that abrupt, silent context loss.

**What compaction does *not* preserve:** it's a summary, not a lossless archive. Exact wording of early messages, full command output, and minor early decisions can get smoothed over. If Copilot seems to have "forgotten" a specific detail from much earlier in a long session, this is very likely why — check `/session checkpoints` to see what the summary actually captured.

**When to let a session run long vs. start fresh:**
- **Keep it running** for multi-phase work (scaffold → implement → test → PR) where continuity has real value, or exploratory work where you're building shared understanding with the agent over time.
- **Start fresh** when switching to an unrelated task, when a conversation has been through many compactions and you sense important detail has eroded, or when earlier decisions went in the wrong direction and reconciling them would be messier than restarting.

This is the mechanical explanation underneath the [Context Rot](#5-context-rot) guidance in the next section: context rot is about response *quality* degrading as input grows; compaction is the *mechanism* systems use to keep sessions running once they'd otherwise hit a hard token ceiling. Both point to the same practical habit — treat session length as a deliberate choice, not a default to leave running indefinitely.

---

## 5. Context Rot

**Context rot** is the (now well-documented) phenomenon where an LLM's output quality *degrades as the input context grows longer* — even well inside the model's advertised context window limit. It's distinct from simply running out of space.

### Why it happens
Research (notably Chroma's 2025 study across 18 frontier models) identified two related but separate failure modes:

1. **Positional degradation ("lost in the middle")** — accuracy follows a U-shape: high for information at the very start or end of the context, and 20-30 points lower for information buried in the middle.
2. **Length degradation (context rot proper)** — accuracy declines as input grows *even when the relevant information is fixed and favorably placed*. Every model tested got measurably worse as input length increased — not near the limit, but at every increment tested.

For coding agents specifically, three properties make this worse:
- **Accumulative context** — every file read, grep result, and tool output stays in the window for the rest of the session.
- **High distractor density** — code search often returns many semantically similar (but not actually relevant) results.
- **Long task horizons** — real agentic coding tasks can run 15-60+ minutes, during which context keeps accumulating noise.

### Practical mitigations
- **Start a new session for a new task.** Don't keep reusing one long-running chat thread across unrelated work.
- **Use "clear" / start fresh** instead of continuing to pile onto one giant conversation.
- **Reference precisely** — `#file` a specific file rather than `#codebase`, which pulls in a broad, noisier slice of context.
- **Let Plan mode scope the task first** so Agent mode executes against a tight, pre-researched plan rather than exploring blindly.
- **Delegate large sub-tasks to skills or sub-agents** that run in an isolated context and return only a summary — keeping the main session's context clean.
- **Externalize durable knowledge into a memory bank** (see [section 14](#14-memory-bank-patterns)) instead of re-explaining it every session.

**Takeaway for the team:** if Copilot's answers seem to get worse the longer a session runs, that's not your imagination — it's a known limitation of current LLMs. The fix is *session hygiene*, not a bigger context window.

---

## 6. Tokenization & Costing

### What is a token?
Models don't read raw text or code — they read **tokens**: sub-word pieces, punctuation, and symbols. As a rough rule of thumb, **1 token ≈ 4 characters of English text**. Code often tokenizes *less* efficiently than prose because of punctuation density, indentation, and unusual identifiers.

Example: `int Add(int a, int b) => a + b;` is roughly 12-14 tokens — noticeably more "expensive" per character than plain English of the same length.

### Why it matters
- Every prompt, plus all injected context, plus the model's response, is billed in tokens.
- Larger context windows (some models now support up to ~1,000,000 tokens) cost more per call when used.
- Agent mode and Plan mode consume **far more tokens** than a single chat turn, because they involve multi-step reasoning and the accumulated output of every tool call (file reads, terminal output, etc.) along the way.

### How Copilot usage is metered (as of mid-2026)
| Layer | How it works |
|---|---|
| **Completions & Next Edit Suggestions** | Unlimited on all paid plans; do **not** consume credits/premium requests |
| **Premium requests / AI credits** | Chat, Agent mode, Plan mode, Copilot CLI, coding agent, and Copilot Spaces/Spark usage draw from a monthly credit allowance |
| **Model multiplier** | Lightweight/fast models cost a small fraction of a credit per call; frontier or extended-context models cost several times more |
| **Overage** | Once your monthly allowance is used, you can enable pay-as-you-go usage (credits are billed at a small fixed rate per credit) or wait for the next monthly cycle |

**Practically:** a quick question to a lightweight model costs a fraction of a credit; a long Agent-mode session on a frontier model across many files, with extended context or higher reasoning enabled, can cost many credits. Teams on a budget should default to lighter/general-purpose models and reserve premium models for tasks that genuinely need the extra reasoning depth.

Check current usage at **github.com/settings/copilot**, and confirm current plan allowances at **github.com/features/copilot/plans** — these numbers change frequently.

---

## 7. Model Comparison

GitHub Copilot is not one model — it's a **portfolio** of models from multiple providers (OpenAI, Anthropic, Google, and others), exposed through a single interface. Which models you can pick from depends on your plan and where you're using Copilot.

### Categories to reason about (rather than memorizing specific model names, which change monthly)

| Category | Best for | Traits |
|---|---|---|
| **General purpose** | Everyday coding, docs, explanations, code review, non-English programming contexts | Balanced quality, speed, and cost — a sensible default |
| **Fast & lightweight** | Repetitive edits, syntax help, quick prototyping, utility functions | Low latency, low cost per request |
| **Deep reasoning** | Complex refactors, architectural decisions, multi-step debugging | Slower and pricier, but stronger step-by-step logic and better use of long context |
| **Multimodal** | Working from screenshots, UI mockups, or diagrams | Accepts image input alongside text |

### Auto model selection
Choosing **Auto** lets Copilot pick an eligible model dynamically based on task complexity, model availability, and your plan/policy restrictions. On paid plans, using Auto also gets you a **discount on the credit multiplier**. It's a safe, low-effort default — start there, and switch to a specific model only when you have a reason to (e.g., you know a task needs deep reasoning, or you want to conserve budget with a fast model).

### Practical guidance
- Start with a general-purpose model for most day-to-day work.
- Step up to a deep-reasoning model for architecture decisions or gnarly multi-file bugs — expect it to be slower and to cost more credits.
- Use a fast/lightweight model when you're iterating quickly on something low-risk (boilerplate, simple syntax questions).
- Reach for a multimodal model when you're working from an image (a design mockup, a screenshot of an error, a diagram).
- Model availability, names, and pricing multipliers change frequently — check the in-product model picker and **docs.github.com** → *AI model comparison* for the current, authoritative list before standardizing your team on a specific model.

---

## 8. Modes of Copilot — Overview

Copilot Chat exposes (up to) four modes, all using the same underlying models but with different levels of autonomy:

| Mode | What it does | Autonomy |
|---|---|---|
| **Ask (Chat)** | Conversational Q&A; you apply any suggested changes yourself | Lowest — you're in the loop for everything |
| **Edit** | Targeted edits to selected code or files, proposed as a reviewable diff | Scoped — edits are proposed, not silently applied |
| **Agent** | Autonomous multi-file edits, runs terminal commands, iterates until done | Highest — plans and executes with your confirmation on risky actions |
| **Plan** | Research + a reviewable plan, before any code changes happen | Structured — maximum control *before* execution begins |

The rest of this section covers Chat/Ask, Agent, and Plan in depth (Edit mode behaves similarly to Ask but scoped to a diff, and is not covered separately here).

---

## 9. Chat Mode (Ask)

Chat (Ask) mode is your everyday conversational partner. Copilot answers, explains, and generates code, but **never edits your files directly** — you review and apply anything it suggests.

### Great for
- Explaining unfamiliar code or a confusing error message
- Drafting a function or test to review before pasting it in
- Answering "how do I…" questions about your stack
- Generating commit messages, docstrings, or regular expressions
- Brainstorming multiple approaches before committing to one

### Key built-in commands
- `/explain` — explain the selected code
- `/fix` — propose a fix for a problem
- `/tests` — generate tests for the selected code
- `/doc` — generate documentation/comments
- `@workspace` — a chat participant scoped to reasoning about your whole workspace

**Key distinction from Agent mode:** Ask mode is inherently *safe by default* — nothing changes until you explicitly accept a suggestion. This makes it the right default for exploratory or sensitive work.

---

## 10. Agent Mode

Agent mode is where Copilot stops being reactive and starts being **goal-driven**. You give it a high-level outcome — not a diff — and it plans, edits across multiple files, runs terminal commands, checks the results, and iterates until the task passes.

### The execution loop
1. **Understand the goal** — parse your natural-language request
2. **Explore the workspace** — find the relevant files, symbols, and conventions
3. **Edit files & run commands** — make changes, install dependencies, run scripts
4. **Check results** — run tests/build, read the output
5. **Iterate until done** — loop back to exploring/editing if checks fail, repeat until the task passes or it needs more input from you

### What makes it different from Ask mode
- It can create and modify files across your whole workspace, not just propose a single response.
- It can run terminal commands — **but typically requires your explicit confirmation** before executing each one (this is a configurable safety boundary, not a guarantee — check your org's policy).
- It self-corrects: if an edit produces a syntax error or a failing test, it reads that output and tries a different approach.

### Practical guardrails
- **Human in the loop.** Don't disable confirmation prompts for terminal commands unless you fully trust the workflow and have reviewed what it can run.
- **Not a replacement for code review.** Treat Agent mode output exactly like a pull request from a new colleague — check naming, edge cases, error handling, and performance-sensitive paths. It produces *functional* code, not always *optimal* code.
- **Costs more per task.** Multi-step reasoning and the accumulated output of every tool call consume significantly more tokens/credits than a single Ask-mode exchange. Scope tasks tightly.
- **Start with Ask to scope, then switch to Agent to execute** on anything where you're not sure Agent mode will interpret the goal correctly the first time — this conserves your premium request budget.

### Agent mode vs. the (cloud) coding agent
It's easy to conflate these two, but they're different:

| | Agent mode | Coding agent |
|---|---|---|
| **Where it runs** | Synchronously, inside your IDE, while you watch | Asynchronously, in the cloud (GitHub Actions) |
| **How you trigger it** | Prompt in Copilot Chat | Assign a GitHub issue to Copilot, or hand off from Agent mode / CLI |
| **What you get back** | Live edits in your editor | A pull request, ready for review, whenever it finishes |
| **Plan requirement** | Included in paid plans (limited on Free) | Requires Pro or higher |

---

## 11. Plan Mode

Plan mode separates **thinking** from **doing**. Instead of jumping straight to execution, Copilot researches your codebase and produces a structured, reviewable plan — and makes **no code changes** until you approve it.

### Workflow
1. Open the Chat view and select **Plan** from the mode dropdown (or type `/plan` followed by your task).
2. Describe a high-level task: a feature, a refactor, a bug fix.
3. The Plan agent researches your codebase and may ask clarifying questions.
4. It generates a plan: a summary plus a step-by-step implementation and verification breakdown.
5. **Review and iterate** — send follow-up prompts to refine the plan until it's right.
6. **Hand off to execution** — continue in the same session, switch to Agent mode, or start a Copilot CLI session to implement the plan (potentially in the background).

### Where the plan lives
The Plan agent automatically saves its implementation plan to a session memory file (`/memories/session/plan.md`), viewable via the **Chat: Show Memory Files** command. Note: session memory clears when the conversation ends, so the plan isn't available in a brand-new session unless you've persisted it elsewhere (e.g., committed as a markdown spec file — see [Spec-Driven Development](#13-spec-driven-development) for a more formalized version of this same idea).

### Why use it
- Makes intent **explicit and reviewable** before anything changes — the plan becomes a durable artifact you can question or refine, rather than a black box.
- Reduces wasted iterations on large or ambiguous tasks (cheaper than discovering scope problems mid-execution in Agent mode).
- You can tailor the planning process: create a custom **planning agent** with your own architectural guidelines, or set different default models for planning vs. implementation (`chat.planAgent.defaultModel` / `github.copilot.chat.implementAgent.model` settings).

### When to reach for it
- **Use Plan mode for:** large features, unfamiliar parts of the codebase, and high-risk changes where getting the approach wrong is expensive.
- **Use Agent mode directly for:** small, well-understood tasks where the "right approach" isn't really in question.

If your team already has strong habits around scoping work before touching code (e.g., through detailed tickets or a disciplined "describe your approach first" prompting habit), Plan mode may add less marginal value — it's making an existing discipline more visible and consistent, not unlocking a capability that wasn't otherwise possible.

---

## 12. Agentic AI Development

"Agentic" describes a shift from *reactive* assistance (you ask, it answers) to *goal-driven* assistance (you state an outcome, it pursues it). Four pillars define what makes a workflow agentic:

1. **Goal decomposition** — breaking a high-level request into concrete, ordered sub-tasks (this is what Plan mode makes explicit, and what Agent mode does implicitly).
2. **Tool use** — calling file edits, terminal commands, test runs, and MCP tools, not just generating text. This is the key difference between a chatbot and an agent.
3. **Iteration & self-correction** — running the result (a build, a test suite), reading the output, and adjusting the approach — a closed feedback loop, not a single forward pass.
4. **Human-in-the-loop** — you set the boundaries: which actions need confirmation, what conventions must be followed, what's off-limits. This is enforced through [instructions](#17-copilot-instructions) and [hooks](#19-copilot-hooks).

### In-editor vs. cloud agentic workflows
- **Agent mode** runs synchronously in your IDE while you watch — best for iterative, hands-on work where you want to stay close to the changes as they happen.
- **Coding agent** runs asynchronously in the cloud: assign a GitHub issue, and it opens a pull request for review while you do something else entirely. This is the closest current analogue to "assign work to a very fast, tireless junior engineer, then review their PR."

### Where agentic development changes your role
Adopting agentic workflows shifts a meaningful share of a developer's day from *writing* code to:
- **Specifying** — writing clear goals, constraints, and acceptance criteria (this is now a first-class skill; see [How to Talk to AI (Prompting)](#22-how-to-talk-to-ai-prompting) and [Spec-Driven Development](#13-spec-driven-development))
- **Reviewing** — reading diffs and PRs critically, the way you'd review a new teammate's work
- **Curating context** — maintaining instructions, skills, and MCP configuration so agents have what they need without being overwhelmed

The next two sections cover two increasingly standard ways teams formalize this shift: **Spec-Driven Development** (formalizing the "specify before you build" discipline) and **memory banks** (formalizing the "remember across sessions" discipline).

---

## 13. Spec-Driven Development

**Spec-Driven Development (SDD)** is a methodology in which a structured, version-controlled **specification** — not the code — is treated as the primary artifact and single source of truth. Code becomes a *regenerable output* produced from that spec, by a human, an AI agent, or both.

### The problem it solves: "vibe coding"
Left unstructured, AI-assisted coding tends toward "vibe coding": you describe what you want, the agent generates code that looks correct and compiles, but subtly misses the actual intent. This works fine for a quick prototype and becomes unreliable for anything mission-critical or built on an existing, complex codebase. The core issue isn't the agent's coding ability — it's that agents are literal-minded pair programmers that need unambiguous instructions, and we've been treating them like search engines instead.

### The SDD workflow
SDD typically moves through a sequence with explicit checkpoints — you don't move to the next phase until the current one is validated:

1. **Constitution** *(optional but recommended)* — define non-negotiable project principles: "enable nullable reference types," "never lower test coverage," "avoid unmaintained NuGet packages." This is project DNA that governs everything downstream.
2. **Specify** — describe *what* you're building and *why*, without prescribing the tech stack. The agent drafts a detailed specification for you to review.
3. **Plan** — the technical approach: architecture, data models, and constraints derived from the spec.
4. **Tasks** — the plan broken into small, independently testable units of work.
5. **Implement** — the agent executes task-by-task, producing focused, reviewable changes rather than one enormous diff.
6. **Analyze** *(optional)* — validate consistency between the spec, plan, and tasks — catching ambiguity, contradictions, and gaps before they become bugs.

### Why it matters
- **Specs stay alive.** When something doesn't make sense, you go back to the spec; when requirements change, you edit the spec and regenerate the relevant code — rather than patching code and letting intent drift.
- **Review gets easier, not harder.** Instead of reviewing thousand-line code dumps, you review focused changes that solve a specific, spec-defined problem.
- **Organizational requirements have somewhere to live.** Security policies, compliance rules, design-system constraints — instead of living in someone's head or a stale wiki page, they go in the spec/constitution where the agent can actually use them.

### GitHub Spec Kit
**GitHub Spec Kit** is GitHub's own open-source toolkit implementing this exact workflow, and it plugs directly into Copilot (as well as Claude Code, Gemini CLI, and 25+ other agents). It provides a CLI (`specify`) plus templates and slash commands:

```
/speckit.constitution   # establish governing principles
/speckit.specify        # generate a detailed specification
/speckit.plan            # produce the technical implementation plan
/speckit.tasks           # break the plan into testable tasks
/speckit.implement       # execute task-by-task
/speckit.analyze         # validate spec/plan/task consistency
```

Early adopter reports from GitHub and AWS (on their own equivalent, Kiro) describe roughly an order-of-magnitude fewer "regenerate from scratch" cycles compared to ad-hoc prompting on non-trivial tasks. Treat these as vendor-reported figures, not independently verified benchmarks, but directionally consistent with why the methodology has gained traction quickly.

**Relationship to your org's tools:** if your team uses the [Dev/QA workflow agent](#16-the-devqa-workflow-agent) published via DevAI Sync, it's described as implementing features "in a spec-driven manner" — worth confirming during the session exactly how closely it follows this Specify → Plan → Tasks → Implement shape, and whether it's built on GitHub Spec Kit directly or a custom equivalent.

---

## 14. Memory Bank Patterns

Agents are **stateless between sessions** — close the chat, and everything they "learned" about your project (conventions, decisions, what you're currently working on) is gone. A **memory bank** solves this by externalizing project memory into a structured set of markdown files that the agent reads at the start of every session — and can update as it learns.

### Anatomy of a memory bank
The pattern originates from Cline's "Memory Bank" documentation system and has since been widely adopted (including for Copilot). A typical structure:

```
memory-bank/
  projectbrief.md      # Foundation: what/who/why — rarely changes
  productContext.md    # Why the project exists; UX goals
  systemPatterns.md    # Architecture, design patterns, key decisions
  techContext.md       # Stack, dependencies, constraints, dev setup
  activeContext.md     # Current focus, recent changes, next steps — changes MOST often
  progress.md          # What works, what's left, known issues
```

Files build on each other in a hierarchy: `projectbrief.md` is the foundation everything else derives from; `activeContext.md` is the one you (and the agent) touch most often and is the highest-leverage file to keep honest.

### Integrating it with Copilot
Reference the memory bank from your standing instructions, for example in `.github/copilot-instructions.md`:
```markdown
This project uses a memory bank for persistent context. Before starting any
task, read the following files:
- memory-bank/projectbrief.md
- memory-bank/systemPatterns.md
- memory-bank/techContext.md
- memory-bank/activeContext.md
Update activeContext.md and progress.md as part of any significant change —
not as a separate, deferred step.
```
For smaller projects, you can embed condensed summaries directly into `copilot-instructions.md` instead of maintaining a separate folder.

### Trade-offs (weigh these explicitly, don't just adopt by default)

**Pros:**
- Continuity across sessions — you stop re-explaining the same project context every time.
- Institutional knowledge becomes reviewable, version-controlled markdown instead of living in Slack threads or someone's head.
- Tool-agnostic — the same files work whether the session is Copilot, Claude Code, or another agent.

**Trade-offs & risks:**
- **Requires discipline.** A stale `activeContext.md` — one that still says "working on X" two weeks after X shipped — will actively mislead the agent into continuing stale work. Treat memory bank updates like code commits: part of the change, not a "someday" chore.
- **Manual maintenance overhead.** Files that grow without structure become worse than no file at all, because the model spends attention weighing irrelevant sections. Split, summarize, and prune once a file crosses roughly two pages.
- **Not a substitute for real retrieval/RAG-based memory at scale.** For very large codebases or long-lived, many-contributor projects, a flat markdown folder eventually hits limits that a proper memory/retrieval architecture is built to solve. Markdown memory banks are a lightweight, high-leverage starting point — not necessarily the end state.

### When to use it vs. skip it
Valuable for long-lived, actively developed repositories with many contributors and many agent sessions. Overkill for short-lived scripts, one-off prototypes, or repos with a single, infrequent contributor.

---

## 15. DevAI Sync

**DevAI Sync** is your organization's internal, shared registry for custom instructions, skills, and agents across teams. It sits **on top of** GitHub Copilot's native customization mechanisms — it does not replace them.

### What it stores
Shared `.instructions.md` files, `SKILL.md` packages, and custom agent definitions — a single place to discover what other teams have already built, instead of every team starting from a blank file.

### Why it exists
Without a shared registry, every team tends to independently reinvent the same instructions, skills, and agents. DevAI Sync gives the org central **discovery**, **versioning**, and **governance** over what's actually in use — turning scattered, repo-local customization into an organizational asset.

### How it relates to native Copilot features
It's important to be precise here: DevAI Sync is a **distribution and governance layer**, not a separate AI system. The underlying mechanics your agents actually run on are still native Copilot:
- `.github/copilot-instructions.md` / `*.instructions.md`
- `AGENTS.md`
- `SKILL.md` (Agent Skills)
- Custom agents
- MCP servers

DevAI Sync's role is making these shareable and discoverable **org-wide** instead of siloed inside individual repositories.

> **Confirm before you present this as settled fact:** exact onboarding steps, the publishing/review process, versioning conventions, and the governance model for DevAI Sync. This section reflects a brief internal description — walk through your team's actual DevAI Sync documentation and current UI during the live session rather than relying solely on this summary, since specifics will evolve as the platform matures.

---

## 16. The Dev/QA Workflow Agent

The **Dev/QA workflow agent** is a custom agent published via DevAI Sync that implements features **in a spec-driven manner**, with guardrails built into the workflow.

### What it does (confirmed)
Based on the description provided for this training:
1. Takes an approved spec as its starting point (see [Spec-Driven Development](#13-spec-driven-development))
2. Plans the technical approach and breaks it into tasks
3. Implements task-by-task, following your org's shared instructions
4. Runs a QA validation pass before work is considered done
5. Opens a PR at defined checkpoints for human review

### Guardrails — confirm and customize with your team
The brief for this training states the agent has "all the required guardrails," without enumerating them. **Don't present a specific guardrail list as fact without confirming it against the live agent configuration.** Use this checklist as a discussion starter in the session, and fill in the actual answers from your DevAI Sync setup:

- [ ] Is spec/plan approval required before implementation starts, and who approves it?
- [ ] What's the minimum test coverage / QA pass criteria before a PR opens?
- [ ] What security & compliance checks are enforced, and at what stage?
- [ ] Where are the human review gate(s) before merge?
- [ ] What's the escalation path if the agent gets stuck, or scope grows beyond the original spec?

### Suggested prep before training this section live
Before presenting this to developers, it's worth walking through one real example end-to-end — pick a small, low-risk feature, run it through the Dev/QA workflow agent from spec to PR, and use the actual screenshots/output as your training material instead of (or alongside) this generic description.

---

## 17. Copilot Instructions

Custom instructions are Markdown files that are **automatically injected into every request** — the "always-on" ground rules for a project. They're the foundation of Copilot customization: think of them as the equivalent of a well-written CONTRIBUTING.md, but one the AI actually reads on every single interaction.

### The instruction file hierarchy

| File / setting | Scope | Typical use |
|---|---|---|
| `.github/copilot-instructions.md` | Repository-wide | Coding conventions, architecture notes, build/test commands, "trust these instructions, don't re-explore unless something's wrong" |
| `.github/instructions/*.instructions.md` | Path-specific, via an `applyTo` glob in the file's YAML frontmatter | e.g. API controller conventions applied only to `**/*Controller.cs`, EF Core rules applied only to `**/*Repository.cs` |
| `AGENTS.md` | Cross-tool standard, project root (or nearest ancestor directory) | Works across Copilot, Claude Code, and other agent tools that support the open `AGENTS.md` convention |
| Personal instructions | Your account settings | Applied on top of repo/org instructions; **highest priority** when there's a conflict |

### Example: a path-specific instructions file

```markdown
---
applyTo: "src/Api/Controllers/**/*.cs"
description: ASP.NET Core API controller conventions
---

- Enable nullable reference types; avoid the `!` null-forgiving operator — handle nulls explicitly
- Use minimal APIs with async/await — no synchronous database calls
- Co-locate tests as `*Tests.cs` in the matching test project
```

### Precedence and conflicts
Multiple instruction sources can apply to a single request simultaneously (personal, repository, org, path-specific). **Personal instructions take the highest priority**, then repository instructions, then organization instructions — but *all* applicable instructions are provided to Copilot at once. Conflicting instructions produce **non-deterministic** results (Copilot's choice between them isn't guaranteed), so avoid contradictions across files rather than relying on precedence to resolve them.

### Writing effective instructions (for the coding agent specifically)
GitHub's own guidance for onboarding a repository to the cloud coding agent emphasizes:
- Explicitly state which commands work and which don't, and the order they should run in.
- Document errors you've hit and how you worked around them.
- Instruct the agent to **trust the instructions** and only search/explore if the instructions are incomplete or wrong — this alone significantly reduces wasted exploration time and failed builds.

You can also ask **Copilot cloud agent** to generate a first draft of `.github/copilot-instructions.md` for a repository it hasn't seen before — it will open a draft PR with the file for your review.

**Where it applies:** custom instructions affect Copilot Chat and Agent mode; they do **not** directly influence inline ghost-text completions, though they strongly shape anything generated through chat/agent interactions.

---

## 18. Copilot Skills

**Agent skills** are the newest and most portable customization mechanism — reusable, self-contained "playbooks" that Copilot loads automatically when it determines your task is relevant, following an **open standard** shared across GitHub Copilot (VS Code, CLI, coding agent) and other agent tools like Claude Code.

### Anatomy of a skill

```
.github/skills/
  xunit-testing/
    SKILL.md            # required: name + description (frontmatter) + instructions (body)
    TestTemplate.cs      # optional supporting file
    examples/
      LoginServiceTests.cs # optional example
```

`SKILL.md` frontmatter requires:
- `name` — a unique, lowercase, hyphenated identifier (typically matches the directory name)
- `description` — what the skill does and, critically, **when Copilot should use it** (this drives auto-activation)
- `license` (optional)

### Progressive disclosure — the key design idea
Skills are loaded in three levels, which is what makes it safe to install *many* skills without bloating every prompt:

1. **Startup** — only `name` and `description` load into the system prompt for every skill you have installed. Cheap, always present.
2. **Match** — when Copilot determines your current task matches a skill's description, it loads that skill's full `SKILL.md` body.
3. **Deep dive** — only if the loaded instructions reference additional files (scripts, templates, examples), those get pulled in too.

### Where skills live
- **Project skills** (shared via version control): `.github/skills/`, `.claude/skills/`, or `.agents/skills/`
- **Personal skills** (yours across all projects): `~/.copilot/skills/` or `~/.agents/skills/`

### Discovering and installing skills
The `gh skill` command (GitHub CLI ≥ 2.90.0, currently in public preview) lets you search, preview, and install skills from GitHub repositories:
```bash
gh skill preview <repo>   # inspect a skill's SKILL.md and file tree before installing
gh skill install <repo>   # install it
```
**Security note:** skills are not verified by GitHub and may contain prompt injections, hidden instructions, or malicious scripts. Always preview before installing, the same way you'd review a dependency before adding it.

### Typical use cases
Triage runbooks, postmortem generation, IaC change-risk review, framework-specific coding standards, and any other narrow, repeatable task your team performs often enough to be worth encoding once. In organizations with a shared registry like [DevAI Sync](#15-devai-sync), publish skills there rather than leaving them repo-local so other teams can discover and reuse them.

**Skills vs. instructions, in one line:** instructions are *always-applied rules*; skills are *specialized capabilities that activate on demand* when the task matches.

---

## 19. Copilot Hooks

If instructions are *advice* the model can weigh (and occasionally deviate from), **hooks are enforcement** — deterministic shell commands that run automatically at fixed points in an agent's workflow, regardless of what the model "decides."

### Available hook types

| Hook | Fires when |
|---|---|
| `sessionStart` / `sessionEnd` | A session begins or ends — set up or tear down environment state |
| `userPromptSubmitted` | A prompt is submitted — inspect or augment it before the agent acts |
| `preToolUse` | **Before** a tool call executes — can *approve or deny* the call. The most powerful hook type. |
| `postToolUse` | After a tool call runs — e.g., auto-format a file that was just edited |
| `agentStop` / `subagentStop` | An agent (or sub-agent) session ends — cleanup or reporting |
| `errorOccurred` | A failure happens — consistent error handling/logging |

### Configuration
Hooks are configured as JSON files in `.github/hooks/*.json` in your repository. Each hook receives detailed JSON input describing the agent's proposed action, and can return a decision (e.g., deny a `preToolUse` call).

### Why this matters
Because hooks run as **real, deterministic shell commands** with pass/fail control — not a probabilistic model output — they're the mechanism for enforcing **hard policy**: e.g., blocking any agent action that touches a protected configuration file, no matter how the prompt is phrased or which model is running. Use hooks when a rule must never be violated; use instructions when you're providing guidance the model should generally follow. This is also likely the mechanism underneath at least some of the [Dev/QA workflow agent's guardrails](#16-the-devqa-workflow-agent) — worth confirming with your DevAI Sync team.

Both the cloud coding agent and GitHub Copilot CLI support hooks today (this requires Copilot Pro+, Business, or Enterprise).

---

## 20. Copilot Custom Agents

A **custom agent** is a named, persistent persona: a specific model, a set of instructions, and scoped tool/MCP access, saved so your team can reuse it consistently.

### Why build one
- **Consistent behavior** for a recurring workflow — a security-review agent should behave the same way every time it's invoked, by every engineer.
- **Scoped tool access** — a review agent doesn't need (and shouldn't have) write access to production configuration; a test-writing agent doesn't need deployment tools.
- **Composable handoffs** — a "planning" agent can hand off to an "implementation" agent, which hands off to a "security review" agent, chaining specialized behavior across a single larger workflow.
- **Assignable on GitHub.com** — on Pro+ and higher plans, custom agents can be assigned directly to issues, so the cloud coding agent executes with that agent's specific tools and instructions.

### Example team line-up
| Agent | Role |
|---|---|
| `planner` | Research + plan; enforces architectural guidelines before any code is touched |
| `implementer` | Executes an approved plan; runs tests after every meaningful change |
| `security-reviewer` | Read-only tool access; flags secrets, injection risks, unsafe dependencies |
| `test-writer` | Scoped to your test framework's conventions; used to close coverage gaps |

Your org's [Dev/QA workflow agent](#16-the-devqa-workflow-agent) is itself an example of this pattern, published centrally via DevAI Sync rather than defined per-repo.

Custom agents are defined in the Agents panel on GitHub.com (for the cloud coding agent) and can also be defined locally for use with Agent mode / Plan mode in the IDE. A custom agent can reference your existing instructions files by Markdown link, so you're not duplicating the same rules across multiple places.

---

## 21. MCP Servers

**Model Context Protocol (MCP)** is an open standard for connecting AI applications to external tools and live data — commonly described as **"USB-C for AI"**: one standardized way to plug new capabilities into any MCP-compatible agent, rather than a bespoke integration per tool per vendor.

### How it fits together
```
Copilot Agent Mode  <-- MCP (JSON-RPC) -->  MCP Server(s)
```
An MCP server exposes **tools** (actions the agent can call), and can also expose **resources** (structured data like files or schemas) and **prompts** (reusable prompt templates). Copilot's Agent mode (and Plan mode, and the CLI) can then call those tools as part of its execution loop.

### Notable servers
| Server | What it gives Copilot |
|---|---|
| **GitHub MCP server** | Issues, PRs, code search, Actions status — official, remotely hosted, zero local setup required (`https://api.githubcopilot.com/mcp`) |
| **Playwright MCP server** | Browser automation — useful for end-to-end checks and screenshots |
| **Database / docs / ticketing servers** | Postgres, Notion, Jira, Sentry, Figma, and many more — community and partner-maintained |

### Setting one up in VS Code
1. Command Palette → **MCP: Open User Configuration** (for a personal server) or create `.vscode/mcp.json` in your workspace (to share the config with your team via source control).
2. Add a server entry — note the config root key is **`servers`**, not `mcpServers` (a common copy-paste mistake when porting a config from another tool):
```json
{
  "servers": {
    "github": { "type": "http", "url": "https://api.githubcopilot.com/mcp" },
    "playwright": { "command": "npx", "args": ["-y", "@microsoft/mcp-server-playwright"] }
  }
}
```
3. Switch Copilot Chat to **Agent mode** — MCP tools are only available in Agent mode, not in Ask mode.
4. Copilot will ask you to confirm each tool invocation the first time it's used (and again if the tool list changes, to prevent a "rug-pull" style attack where a server silently swaps its declared tools).

Alternatively, install directly from the Extensions view: search `@mcp` to browse a curated gallery and install with one click.

### Security note
Local MCP servers **can run arbitrary code on your machine.** Only add servers from trusted, reviewed sources, inspect their configuration before starting them, and use your organization's MCP allow-list policy where one is configured (available for Copilot Business/Enterprise; the "MCP servers in Copilot" org policy is disabled by default). For public repositories, and private repositories covered by GitHub Advanced Security, interactions with the GitHub MCP server are further protected by push protection, which blocks secrets from appearing in AI-generated output.

---

## 22. How to Talk to AI (Prompting)

Prompting is a skill, not luck — Copilot's output quality is a direct function of how you ask. This section covers both the everyday habits and a simple framework for when a prompt isn't landing.

### Core habits
These habits compound quickly:

1. **Be specific about the goal.** "Add input validation" → "Validate email format and password length (8+ chars) on the signup form; show inline error messages." Vague goals produce vague (or wrong) implementations.
2. **Give it the right context.** Reference `#file` / `#selection` explicitly for anything non-trivial, rather than relying on implicit context to find the right files.
3. **State constraints up front.** Framework and version, style guide, and — just as importantly — what should **not** change.
4. **Ask for a plan on big tasks.** Use Plan mode, or Spec-Driven Development for anything with real scope, or simply ask "outline your approach before making changes" for anything with real scope or risk.
5. **Iterate, don't restart.** Refine with follow-ups ("now handle the empty-state case") instead of writing one enormous, all-encompassing prompt.
6. **Show, don't just tell.** Paste a concrete example of the pattern you want followed — a sample component, a sample test — rather than describing it abstractly.

**A useful check before sending a non-trivial prompt:** could a new teammate, with access to only what you've written and attached, actually do this task correctly? If not, Copilot likely can't either.

### A simple framework: Role · Context · Task · Format
When a prompt isn't landing, it's rarely the model's fault — it's usually one of four ingredients missing:

| Ingredient | The question to answer | Example |
|---|---|---|
| **Role** | Who should the model act as? | "As a senior backend engineer reviewing for security…" |
| **Context** | What does it need to know? | Relevant files, constraints, framework/version, what NOT to touch |
| **Task** | What outcome, precisely? | Not "fix this" — the specific behavior you actually want |
| **Format** | How should the answer arrive? | A diff, a checklist, a single function, with or without explanation |

You don't need all four in every prompt — a quick question doesn't need a "role" — but for anything with real ambiguity or stakes, walking through the four deliberately catches most of what makes a prompt underspecified.

### Other techniques worth knowing
- **Few-shot examples.** Show one or two examples of input → desired output before asking for the real thing. Especially effective when the "shape" of the answer matters as much as its content (a specific commit message style, a specific test structure).
- **Chain-of-thought.** For logic-heavy tasks, explicitly ask the model to reason step-by-step *before* producing code. This tends to catch edge cases that a jump-straight-to-code response would miss.
- **Negative examples.** State what **not** to do, not just what to do — "don't add a new dependency for this," "don't touch the public API." Agents default to the most common solution pattern unless told otherwise, which is sometimes exactly the pattern you're trying to avoid.
- **Ask it to ask back.** For genuinely ambiguous asks, try "what do you need to know before implementing this?" first. Surfacing gaps before implementation starts is cheaper than discovering them mid-diff.

### Before / after example
> **Before:** *"Make the API faster."*
>
> **After:** *"As a backend engineer, review `#file:OrdersService.cs`. The `GetOrders()` endpoint is slow under load — profile the EF Core query, and suggest an index or query change. Don't change the response DTO. Show the change as a diff."*

The "after" version supplies all four ingredients: a role (backend engineer), context (the specific file, the specific symptom), a precise task (profile and fix a specific endpoint, not "the API" broadly), a constraint (don't change the DTO), and a format (a diff). That precision is what turns a vague request into something Copilot can execute correctly on the first attempt.

### Prompting patterns worth knowing
Beyond the core habits and the RCTF framework, these are named, reusable patterns. Recognize the situation, reach for the matching pattern. They fall into two families: **structured acronym frameworks** (a checklist of ingredients to include before you send a prompt) and **technique-based patterns** (about the shape of the interaction itself — often what's actually running under the hood in Agent and Plan mode).

A note on the acronym frameworks below: this genre has no single governing standard — dozens of overlapping mnemonics (RACE, CARE, APE, CREATE, TAG, RISEN, ROSES, RTF, CRISPE, and more) circulate across blogs and training guides, often with several competing expansions for the same letters. CLEAR, CRISP, RAIL, and COAST below reflect commonly-cited, well-documented versions; PROMPT, ACT, GOLD, PEARL, and GUIDE are presented here as clean, internally consistent mnemonics in that same spirit, adapted for a software engineering context rather than the marketing/business use cases most of these originate from.

#### Structured frameworks

| Pattern | Description | Example |
|---|---|---|
| **RAIL** | Role, Action, Input, Logic | *"You're a senior .NET engineer (Role). Refactor `OrderRepository.cs` to use async/await (Action). Here's the file (Input). Explain each change (Logic)."* |
| **CRISP** | Context, Role, Instructions, Scope, Parameters | *"Context: migrating WebForms to .NET 8. Role: migration specialist. Instructions: convert this page. Scope: don't touch the UI layer. Parameters: C# only."* |
| **PROMPT** | Purpose, Role, Output, Model constraints, Parameters, Tone | *"Purpose: cut duplicate validation. Role: senior engineer. Output: one reusable validator. Constraints: .NET 8, no new packages. Tone: code only."* |
| **ACT** | Action, Context, Task | *"Action: fix the bug. Context: `NullReferenceException` in `PaymentService.cs` when `Customer` is null. Task: add a guard clause and a unit test."* |
| **CLEAR** | Concise, Logical, Explicit, Adaptive, Reflective | *"Add caching to `GetProducts()` (Concise), explain the approach first (Logical), return a diff (Explicit), flag if EF Core needs a version bump (Adaptive)."* |
| **COAST** | Context, Objective, Actions, Scenario, Task | *"Context: checkout API under load. Objective: cut P95 latency. Actions: profile, then optimize. Scenario: read-heavy traffic. Task: propose a fix."* |
| **GOLD** | Goal, Obstacles, Limitations, Deliverable | *"Goal: cut P95 latency on `/checkout`. Obstacles: N+1 queries. Limitations: can't change the DB schema this sprint. Deliverable: an EF Core fix with benchmarks."* |
| **PEARL** | Persona, Expectation, Action, Result, Limitations | *"Persona: security reviewer. Expectation: find vulnerabilities only. Action: review `AuthController.cs`. Result: a severity-ranked list. Limitations: no style notes."* |
| **GUIDE** | Goal, Users, Instructions, Details, Examples | *"Goal: faster onboarding. Users: junior devs. Instructions: document the repository pattern. Details: reference `IRepository<T>`. Examples: one sample query."* |
| **5W1H** | Who, What, When, Where, Why, How | *"Who: premium-tier customers. What: checkout throws 500. When: since yesterday's deploy. Where: `ProcessPayment()`. Why: new SDK version. How: reproduce and check logs."* |

#### Technique-based patterns

| Pattern | Description | Example |
|---|---|---|
| **ReAct** | Interleave reasoning and tool calls in a loop — think, act, observe, repeat | This is Agent mode's core execution loop: reason about the goal, grep the repo, run a command, read the output, reason again. |
| **Chain-of-Thought** | Ask it to reason step-by-step before producing the final answer | *"Before writing the fix, list why this LINQ query might return duplicate rows."* |
| **Tree-of-Thought** | Explore multiple solution branches in parallel, then compare and pick one | *"Propose three caching approaches (in-memory, Redis, response caching), then recommend one with trade-offs."* |
| **Self-Ask / Socratic** | Break a complex question into sub-questions the model answers before the final response | *"Before designing rate limiting: what's our current request volume? What's the SLA? Now design the limiter."* |
| **Plan-and-Solve** | Explicitly separate planning from execution — no code until the plan is approved | This is what Plan mode formalizes: *"List the migration steps first — don't implement yet."* |
| **Few-Shot / Example-Driven** | Show one or two input → output examples before the real ask, to lock in a shape or style | *"We name tests `Should_Throw_When_Input_Null()`. Now write tests for `OrderService.Cancel()`."* |
| **Role+Constraints+Format** | Combine a persona, hard restrictions, and an explicit output shape in a single prompt | *"As a senior engineer, without new NuGet packages, return only the diff."* |
| **TDD-Style** | Ask for the failing test first, then the implementation that makes it pass | *"Write a failing xUnit test for the refund edge case, then implement `CancelOrder()` to pass it."* |
| **Critic / Refine loop** | Have the model critique its own (or prior) output, then revise based on that critique | *"Review the code you just wrote for null-handling and thread-safety, then fix what you find."* |
| **Compare-and-select** | Ask for multiple finished candidate solutions side by side, then justify picking one | *"Give me two implementations of this cache — a simple one and a thread-safe one — and recommend one."* |

These patterns compose — a single prompt often blends several rather than using one in isolation (e.g., Role+Constraints+Format is itself a composite of three simpler ideas). Structured frameworks are most useful for one-shot, well-scoped requests; technique-based patterns matter more once you're working inside a multi-turn Agent or Plan mode session, where the *shape* of the interaction — not just the wording of a single message — determines the outcome.

---

## 23. Security & Responsible Use

### Protect your code & data
- **Never paste secrets, API keys, or credentials into prompts.** Treat the chat window with the same discipline as a commit message.
- GitHub's **push protection** blocks secrets detected in AI-generated output on covered repositories (public repos, and private repos with GitHub Advanced Security).
- **Review MCP servers and skills before installing them** — inspect, don't assume trustworthiness because something appears in a marketplace (including your internal DevAI Sync registry — governance reduces risk, it doesn't eliminate the need to look).

### Respect IP & licensing
- Copilot generates suggestions via **probabilistic generation** from its trained models — it does not contain or "look up" your code or anyone else's code verbatim (for the standard, non-fine-tuned models).
- Enable **public code matching filters** where your organization's policy requires it, to flag/block suggestions that closely match public code.
- Follow your organization's specific AI usage and attribution policy — this varies by company and by jurisdiction.

### Verify, don't assume
- **Models can hallucinate** — inventing APIs, package names, or behavior that doesn't exist. Compile and run before trusting anything non-trivial.
- **Treat agent output like a pull request from a new team member.** Read it. Question it. Don't rubber-stamp large diffs — this applies just as much to output from the [Dev/QA workflow agent](#16-the-devqa-workflow-agent) as to raw Agent mode.
- **Keep your test suite as the source of truth** — not the model's stated confidence in its own answer.

---

## 24. Best Practices & Anti-Patterns

### Do
- Start small — scope Agent mode tasks to a clear, testable outcome.
- Keep `copilot-instructions.md` (and any memory bank) current as your team's conventions evolve; stale instructions actively mislead the model.
- Review every diff before accepting, especially anything produced by Agent mode.
- Use Plan mode — or full Spec-Driven Development — for unfamiliar or high-risk areas of the codebase.
- Reset context (start a new session) when a conversation has clearly drifted off-topic or grown very long.
- Pick the model to fit the task, not out of habit — see [Model Comparison](#7-model-comparison).
- Publish reusable instructions/skills/agents to DevAI Sync rather than letting them live only in one repo.

### Don't
- Blindly accept large, multi-file Agent-mode diffs without reading them.
- Let one chat thread run for hours across unrelated tasks — see [Context Rot](#5-context-rot).
- Rely on Copilot for security-critical logic without independent review.
- Paste secrets, tokens, or customer data into any prompt.
- Install unvetted MCP servers or skills from unknown sources — even from an internal registry, review before trusting.
- Assume a bigger/pricier model is automatically the better answer for a given task — often it's slower and more expensive with no real quality gain for simple work.

---

## 25. Copilot CLI & Agentic Code Review

Two capabilities worth knowing about beyond the editor itself:

### Copilot CLI
A terminal-native version of Copilot with the same Plan/Agent capabilities, no IDE required — useful for headless environments, CI-adjacent workflows, or developers who live in the terminal.

- Reads your existing `AGENTS.md` and `.github/instructions/**/*.instructions.md` automatically — no separate CLI-specific configuration needed for project conventions.
- Supports MCP servers via `/mcp add` (interactive) or by editing `~/.copilot/mcp-config.json` directly.
- Can hand a task off to the cloud coding agent mid-session (in the interactive CLI, pressing `&`) so it continues asynchronously while you keep working locally.
- Manage MCP servers with `/mcp show`, `/mcp edit <name>`, `/mcp disable <name>`, etc.

### Agentic code review
Copilot can review pull requests directly on GitHub.com, on an **agentic architecture** that gathers full project context before commenting — not just a line-by-line diff linter.

- Request a review from Copilot on any pull request.
- It reasons about how a change relates to the **broader codebase**, not only the lines that changed.
- It can pass its findings directly to the **coding agent**, which can then open a follow-up pull request implementing the fix.
- **This complements, not replaces, human review** — especially for design and architectural decisions, which remain a human judgment call.

---

## 26. Next Steps for Your Team's Repositories

A practical, low-risk rollout — start with one repository, prove the value, then scale to the rest of the org:

1. **Audit** — inventory which repos already have Copilot enabled, and what instructions/skills (if any) already exist.
2. **Baseline** — add a starter `.github/copilot-instructions.md` (or `AGENTS.md`) to your top active repositories.
3. **Pilot structured workflows** — try Spec-Driven Development on one new feature; add a `memory-bank/` to one long-lived repo.
4. **Publish & reuse** — push anything reusable to DevAI Sync instead of keeping it repo-local and undiscoverable.
5. **Guardrail** — add hooks or branch protections for anything that must never be bypassed, regardless of model.
6. **Measure** — track cycle time, review burden, and defect rate before and after adoption — not just "vibes."
7. **Iterate** — revisit instructions and memory banks quarterly; prune stale content before it misleads the agent.

**Pick one repository to pilot this on before rolling out further.** Resist the urge to mandate all seven steps org-wide on day one — a phased rollout surfaces problems (bad instructions, misconfigured guardrails, unclear ownership) while the blast radius is still small.

---

## 27. Trade-Offs & Motivating Factors

Agentic development is a genuine shift in how the job works, not just a faster autocomplete. Go into adoption with both sides of the ledger in view.

### Motivating factors
- **Velocity** — less time spent on boilerplate and exploration, more time on judgment calls (specifying, reviewing, architecting).
- **Consistency** — shared instructions, skills, and agents (via DevAI Sync) reduce variance in how different teams and engineers use Copilot.
- **Faster onboarding** — memory banks and instructions capture institutional knowledge that used to live only in senior engineers' heads.
- **Industry momentum** — spec-driven, agentic workflows are rapidly becoming a default expectation across the industry, not a novelty; teams that build the muscle now have a head start.

### Trade-offs to weigh
- **Review burden shifts, it doesn't disappear.** Larger, more frequent diffs create real risk of rubber-stamping — review discipline has to scale with agent usage, not lag behind it.
- **Real cost.** Premium requests/credits add up quickly with heavy Agent mode and Plan mode usage; budget and monitor it like any other infrastructure cost.
- **New discipline required.** Context hygiene, instruction upkeep, and memory bank maintenance are all *ongoing* work, not a one-time setup.
- **Not a silver bullet.** Models still hallucinate. Tests, verification, and human judgment remain non-negotiable regardless of how good the tooling gets.

### Bottom line
**Start small, measure, iterate — a phased rollout beats a big-bang mandate.** The teams that get the most value tend to be the ones that treat this as an ongoing practice to refine (instructions, memory banks, and guardrails all need upkeep), not a one-time tool rollout to check off a list.

---

## 28. Glossary

| Term | Meaning |
|---|---|
| **Ghost text** | Inline, dimmed code suggestion shown as you type |
| **Agent mode** | Autonomous, multi-step task execution inside your IDE |
| **Coding agent** | Cloud-based, asynchronous agent that turns a GitHub issue into a pull request |
| **Plan mode** | Research-and-plan phase that precedes execution, with no code changes until approved |
| **Context rot** | Degradation of model output quality as input context grows longer |
| **Token** | The unit LLMs process text in; roughly 4 characters of English per token |
| **Premium request / credit** | The unit Copilot chat/agent/CLI usage is billed in |
| **MCP (Model Context Protocol)** | Open standard for connecting an AI agent to external tools and data |
| **AGENTS.md** | Cross-tool standard file for project-level agent instructions |
| **SKILL.md** | The definition file for an Agent Skill — name, description, and instructions |
| **Hook** | A deterministic script that runs at a fixed point in an agent's workflow, able to approve/deny actions |
| **Custom agent** | A named, reusable persona with a specific model, instructions, and tool access |
| **Spec-Driven Development (SDD)** | Methodology treating a version-controlled specification, not code, as the source of truth |
| **Memory bank** | A structured folder of markdown files (`projectbrief.md`, `activeContext.md`, etc.) that externalizes project memory across agent sessions |
| **DevAI Sync** | Your org's internal shared registry for custom instructions, skills, and agents, built on top of native Copilot mechanisms |
| **Dev/QA workflow agent** | A DevAI Sync–published custom agent that implements features in a spec-driven manner with built-in guardrails |

---

## 29. Further Reading

- **docs.github.com/copilot** — official GitHub Copilot documentation
- **code.visualstudio.com/docs/copilot** — VS Code-specific Copilot documentation (Agent mode, Plan mode, MCP)
- **github.com/github/spec-kit** — GitHub's open-source Spec-Driven Development toolkit
- **github.com/github/awesome-copilot** — community-contributed instructions, skills, agents, and configurations
- **github.com/github/github-mcp-server** — the official GitHub MCP server
- **Your team's DevAI Sync documentation** — the authoritative source for onboarding, publishing, and governance specifics not covered here
- **GitHub Copilot changelog** (github.blog/changelog) — the fastest way to track what's new; this space moves quickly

*Questions after the session? Bring them to the team channel — these notes are meant to be a living reference, not a one-time read.*
