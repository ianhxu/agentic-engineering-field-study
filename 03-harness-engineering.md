# Harness Engineering: The System Around the Agent (State of the Art, mid-2026)

Research date: 2026-07-03. Sources weighted toward 2025–2026 primary material (OpenAI, Anthropic, martinfowler.com, LangChain, Mitchell Hashimoto), cross-checked against secondary analyses.

## Overview

By mid-2026, "harness engineering" has crystallized from a scattered set of practitioner habits into a named discipline with primary-source definitions from OpenAI, Thoughtworks/martinfowler.com, Anthropic, and LangChain — all published within a few months of each other (late 2025 through April 2026). The unifying formula is **Agent = Model + Harness**: the model provides raw capability; the harness is everything wrapped around it — tools, prompts, permissions, sandboxes, context management, feedback loops, verification, and observability — that turns "spiky intelligence" into reliable engineering output.

The field's founding demonstration is OpenAI's internal experiment ("Harness engineering: leveraging Codex in an agent-first world"): a small team (starting at 3 engineers, growing to 7) shipped a production beta of roughly **one million lines of code across ~1,500 merged PRs in five months with zero lines written by hand**. Their conclusion, echoed across the other primary sources, is that the bottleneck is no longer model capability but **environment legibility** — agents fail when they cannot find or reason about the information and feedback signals they need. The complementary empirical result is LangChain's Terminal-Bench 2.0 climb (52.8% → 66.5%, ~30th place → top 5) achieved **without changing the model at all**.

The discipline has two audiences: (1) teams building agent products (Claude Code, Codex, Cursor, deepagents are themselves harnesses), and (2) ordinary developers using coding agents, for whom the harness is their repo's AGENTS.md/CLAUDE.md, hooks, CI, linters, tests, sandboxes, and custom scripts. Martin Fowler's site frames the latter explicitly as "harness engineering for coding agent users."

## What a harness is

### OpenAI: the environment that makes reliable generation possible

OpenAI's post (early 2026) defines the harness via the horse-tack metaphor: the reins, saddle, and bit that channel a powerful but unpredictable animal in a useful direction. Concretely, it is "the complete set of constraints, feedback loops, documentation structures, and tooling that guide AI agents toward reliable code output." Engineers interact with the system "almost entirely through prompts: an engineer describes a task, runs the agent, and allows it to open a pull request"; to drive a PR to completion, Codex reviews its own changes, requests additional agent reviews locally and in the cloud, and iterates until all agent reviewers are satisfied. The key epistemological claim: **"From the agent's point of view, anything it cannot access in-context effectively does not exist."** Human review became optional; the engineering discipline shifted from writing code to designing scaffolding. When agents failed, the response was "identify the missing capability in the harness," not a manual fix — "Humans steer. Agents execute."

### martinfowler.com (Birgitta Böckeler): guides and sensors, a control-theory view

"Harness engineering for coding agent users" (martinfowler.com, April 2026, by Thoughtworks Distinguished Engineer Birgitta Böckeler) is the most conceptually rigorous treatment. Its mental model:

- **Feedforward controls ("guides")** steer the agent *before* it acts — rules files, conventions, examples, task templates — raising the probability of a good first attempt.
- **Feedback controls ("sensors")** observe *after* the agent acts — tests, linters, type checkers, AI review — with output "optimized for LLM consumption," e.g. custom linter messages that include correction instructions. Feedback-only harnesses produce repetitive mistakes; feedforward-only harnesses never validate whether the rules worked.
- Orthogonally, controls are **computational** (deterministic, milliseconds, CPU: tests, linters, type checks) or **inferential** (LLM-as-judge, AI code review: slower, costlier, non-deterministic, but semantically richer). Both are necessary.
- The harness regulates three dimensions: **maintainability** (internal quality — well served by existing tooling), **architecture fitness** (fitness functions enforcing constraints), and **functional behaviour** — the hardest, still-unsolved dimension ("we still have a lot to do").
- **The steering loop**: harness engineering is not one-time configuration; humans continuously iterate on the harness itself when issues recur, and agents can help build the controls.
- **Harnessability**: not all codebases support harnesses equally — typed languages, clear module boundaries, and frameworks give agents "ambient affordances"; legacy systems need harnesses most but are hardest to harness.
- The goal is not eliminating human input but "directing it to where our input is most important."

### Mitchell Hashimoto: never make that mistake again

In "My AI Adoption Journey" (mitchellh.com), Hashimoto — describing his workflow on Ghostty — gives the discipline its sharpest one-liner, which he explicitly calls harness engineering: **"anytime you find an agent makes a mistake, you take the time to engineer a solution such that the agent never makes that mistake again."** Two concrete forms:

- **AGENTS.md as accumulated failure memory**: each line in Ghostty's AGENTS.md traces back to a specific past agent mistake; he reports this "almost completely resolved" the recurring errors.
- **Programmed tools**: custom scripts the agent can invoke to self-verify — screenshot utilities, filtered test runners — replacing human correction with automated checks.

His broader workflow: keep "one agent running at all times," delegate high-confidence tasks, reserve deep manual work for problems he enjoys.

### Anthropic: harnesses for long-running, multi-session agents

Anthropic's "Effective harnesses for long-running agents" (November 2025) addresses a different axis: tasks longer than one context window, where "each new session begins with no memory of what came before." Failure modes: **over-ambition** (attempting the whole project, running out of context mid-implementation) and **premature victory** (later sessions declaring the project done). The harness is two agents plus environment artifacts:

- **Initializer agent** (first session): writes an `init.sh` to run the dev server, a `claude-progress.txt` log, an initial git commit, and a comprehensive feature list (200+ items, JSON to discourage tampering — "It is unacceptable to remove or edit tests"), all marked failing.
- **Coding agent** (every subsequent session) follows a ritualized startup: `pwd`; read git log and progress file; pick one highest-priority incomplete feature; run `init.sh` and a basic end-to-end test — only then implement. One feature per session, incremental descriptive commits, and mandatory end-to-end verification via browser automation (Puppeteer MCP) rather than unit tests or curl alone.

### Synthesis

Across sources, an agent harness is: **the agent loop plus everything the loop touches** — system prompts, tool set, context-injection and memory strategy, permissions and sandbox, feedforward rules files, feedback sensors (tests/linters/reviewers), progress artifacts, and the observability that lets humans improve all of the above. In benchmark literature the same word denotes the "scaffold" that mediates between model and task, which is why harness disclosure has become a methodological demand (arXiv: "Stop Comparing LLM Agents Without Disclosing the Harness").

## Components & patterns

What practitioners actually build, organized by subsystem:

- **Tool orchestration & environment onboarding**
    - Give agents real tools, not descriptions: OpenAI's agents call `gh`, local scripts, and repository-embedded "skills" directly to gather context. LangChain's `LocalContextMiddleware` maps the working directory and discovers available tooling (Python installs, etc.) at startup, cutting search errors in unfamiliar environments. Anthropic's `init.sh` is the low-tech equivalent.
    - Tool output is part of the harness: error messages should include remediation guidance (OpenAI's custom linters; Böckeler's "linter messages with correction instructions").
- **Verification / feedback loops (the core of the discipline)**
    - Tests, type checks, and linters recast as *agent-consumable sensors* that run cheaply on every change; mutation testing and structural tests get renewed relevance.
    - The **Ralph Wiggum loop** (Geoffrey Huntley, 2025): in purest form `while :; do cat PROMPT.md | claude-code; done` — act, check against concrete criteria, iterate until success; progress accumulates in files and git history, not in context. OpenAI adopted the term internally; their agents ran single tasks 6+ hours unsupervised. Claude Code now ships loop primitives (`/loop`, `/goal`, `/batch`).
    - **Behavioral verification**: OpenAI wired Chrome DevTools Protocol so agents validate DOM state, capture screenshots, and query logs themselves; Anthropic mandates browser-automation end-to-end checks; Hashimoto builds screenshot tools for Ghostty. "Feedback loops replace QA."
    - **CI as harness**: structural tests and custom linters in CI mechanically enforce architecture invariants; pre-push hooks (Stripe's internal "minions" use heuristic-based linter selection and "blueprints" that integrate sensors into workflows).
- **Guardrails, permissions, and hooks — three layers of control (Claude Code as the canonical example)**
    - **Permissions** gate what the agent *may* do (allowlists/denylists per tool and command).
    - **CLAUDE.md / AGENTS.md** describe what it *should* do — advisory only; the model can ignore it.
    - **Hooks** are the deterministic layer: user-defined shell commands fired on lifecycle events (pre/post tool use, stop) that can inspect tool inputs as JSON and block with exit code 2 — "unlike prompt instructions that Claude might ignore, hooks fire deterministically every time." This is the technical realization of Hashimoto's principle: mistakes become impossible, not re-prompted against. Custom slash commands and skills package repeatable procedures as feedforward controls.
- **Sandboxing & isolation**
    - Consensus in 2026: a plain container is not a sandbox for agent-generated code (shared host kernel). The isolation ladder: hardened containers → gVisor (user-space kernel/syscall interception) → **microVMs** (Firecracker, Kata; Docker Sandboxes reached GA January 30, 2026, wrapping Codex CLI and other agents in per-agent kernels). A key argument: permission prompts and denylists live "in the same space the agent reasons in"; a microVM's boundary is enforced below the layer the agent can reason about.
    - Lighter-weight isolation for parallelism and blast-radius control: git branches and worktrees per agent, cloud sandboxes per task, defense-in-depth (resource limits, network egress controls, monitoring).
- **Context & memory management**
    - **Progressive disclosure** (OpenAI): keep the agent instruction file under ~100 lines as a table of contents; detailed knowledge lives in organized `docs/` subdirectories pulled in on demand. "Context is a scarce resource" — a giant instruction file crowds out the task.
    - **Repository as single source of truth**: design decisions, execution plans, specs, and tech-debt tracking in version-controlled markdown, because external docs "effectively do not exist" to agents.
    - Cross-session state: progress files, structured feature lists, incremental commits (Anthropic); fresh-context loops (Ralph) that externalize memory to the filesystem.
- **Observability & harness iteration**
    - LangChain's decisive practice: **trace-driven harness development**. LangSmith traces at scale + a "Trace Analyzer Skill" that fetches experiment traces, spawns parallel analysis agents, synthesizes recurring failure modes ("reasoning errors, not following instructions, missing verification, running out of time"), and proposes targeted harness fixes — a boosting-like loop over the harness itself.
    - Runtime middleware as sensors on the agent: `LoopDetectionMiddleware` (tracks repeated file edits, prompts a change of approach — anti-doom-loop), `PreCompletionChecklistMiddleware` (forces a verification pass before the agent may exit).
    - OpenAI's **garbage collection**: recurring background agent tasks scan for drift from standards, update quality grades, and open small refactoring PRs (most reviewed in under a minute, auto-merged) — tech debt handled like automatic memory management rather than quarterly sprints.
- **A minimal DIY harness**
    - The floor is remarkably low. Princeton/Stanford's **mini-swe-agent** is ~100 lines of Python: a loop that feeds history to the model and executes actions via `subprocess.run` with bash as the *only* tool (no tool-calling API), yet scores ~65–74% on SWE-bench Verified. Thorsten Ball's "How to Build an Agent" (ampcode.com) builds a code-editing agent in under 400 lines with three tools. The Ralph loop is one line of bash. Everything above that floor — middleware, sandboxes, sensors — is harness engineering proper.
    - The **awesome-harness-engineering** list (github.com/walkinglabs) catalogs the field: foundations (OpenAI/Anthropic/LangChain/Thoughtworks posts), context & memory, guardrails & safe autonomy, specs & agent files (AGENTS.md, 12-Factor Agents), evals & observability, 40+ benchmarks, and open-source reference harnesses; it also carries Inngest's framing that agents need "a harness, not a framework" (state, retries, traces as infrastructure).

## Evidence of impact

- **LangChain / Terminal-Bench 2.0 (the headline result, verified from the primary post)**: LangChain's deepagents-cli went from **52.8% (around 30th on the leaderboard) to 66.5% (top 5)** — +13.7 points — with the model held fixed (GPT-5.2-Codex). Changes were purely harness: a four-phase system prompt (Planning & Discovery → Build → Verify → Fix), environment-onboarding context injection, pre-completion checklist and loop-detection middleware, and a "reasoning sandwich" (extra reasoning budget on planning and verification, standard on implementation), all iterated via LangSmith trace analysis. Their framing: "The goal of a harness is to mold the inherently spiky intelligence of a model for tasks we care about."
- **Same model, different harness, different score**: secondary analyses in 2026 report Claude Opus scoring 93% on Terminal-Bench 2.0 inside Cursor vs 77% inside Claude Code (16-point gap, same model); Opus ranging from 42% on a minimal scaffold to 78% on the full Claude Code harness (36-point swing); and three scaffolds running the same Opus 4.5 on SWE-bench Pro spanning 50.2%–55.4%. One analysis notes a model-generation upgrade (Opus 4.5 → 4.7) moved SWE-bench Verified ~6.8 points — less than LangChain's 13.7-point harness delta. A 2026 arXiv position paper argues agent benchmark scores are invalid for cross-model comparison unless the harness is disclosed.
- **Counter-evidence — the harness is not everything**: the Agents' Last Exam team ("Does the Harness Matter?") swept models and harnesses on ~150 long-horizon professional tasks: model choice produced an 18.0-point full-pass spread vs 6.0 points for harness choice with GPT-5.5 fixed — "the model accounts for about 3× the pass-rate spread of the harness." Moreover their minimal ALE-Claw scaffold matched a full product harness on score while using 44% fewer input tokens, 41% lower cost, and 60% less wall-clock time. Lesson: richer harnesses are not automatically better; for capable models on single-run tasks, lean harnesses can be Pareto-superior, and harness value concentrates in long-running, multi-session, verification-heavy work.
- **Scale evidence**: OpenAI's ~1M LOC / 1,500 PRs / 5 months / 3→7 engineers (≈3.5 merged PRs per engineer per day, accelerating rather than plateauing as the codebase grew) is the strongest existence proof that a sufficiently engineered harness sustains agent throughput on a real production codebase.
- **Floor evidence**: mini-swe-agent's ~100-line harness scoring >65% on SWE-bench Verified shows most of the *baseline* capability is in the model — consistent with ALE — while the LangChain and OpenAI results show the *ceiling* and *reliability* live in the harness. The mid-2026 synthesis: model sets the floor, harness sets the ceiling and the variance.

## Agent-native codebases

Harness engineering extends into the codebase itself: restructuring repos, docs, and build systems so agents succeed by default ("agent-first" / "agent-native").

- **OpenAI's five repo patterns** (from the harness-engineering experiment):
    - Progressive disclosure: sub-100-line instruction file as a table of contents; knowledge in `docs/` subdirectories.
    - Layered architecture with **mechanical enforcement**: strict dependency direction (Types → Config → Repo → Service → Runtime → UI) enforced by custom linters (themselves Codex-generated) and structural tests in CI — never by documentation alone; lint errors carry remediation instructions.
    - Repository as single source of truth: decisions from meetings/chats encoded as versioned markdown artifacts.
    - Feedback loops replacing QA: Chrome DevTools integration for autonomous validation.
    - Continuous garbage collection of technical debt by background agents.
- **Harnessability / ambient affordances** (Böckeler): agent success is a property of the environment — strongly typed languages give free sensors; clear module boundaries make architectural rules checkable; well-known frameworks reduce agent uncertainty. This now influences greenfield technology choices; legacy systems with heavy debt are hardest to harness despite needing it most.
- **AGENTS.md as the standard**: by 2026, AGENTS.md is a tool-agnostic open format (under the Agentic AI Foundation) — "README.md is for humans; AGENTS.md is for agents": deterministic build/test commands, linter requirements, directory boundaries, prohibited patterns. Large repos use **hierarchical AGENTS.md** (root = global conventions, module-level = local invariants, feature-level = edge cases), which agents read when operating in those directories. Hashimoto's failure-driven AGENTS.md is the maintenance discipline for these files.
- **Living specs**: emerging pattern where a coordinator agent drafts the spec, delegates to specialist agents, a verifier checks results against the spec, and the spec auto-updates to reflect what was actually built — the spec becomes a harness artifact rather than a stale document.
- **Organizational implication** (OpenAI): the engineering role shifts from writing code to depth-first decomposition of goals into blocks agents can build, and from code quality to **scaffolding design** — tooling, documentation structure, feedback loops, and architectural constraints that keep a machine-generated codebase coherent.

## Key takeaways

- **Agent = Model + Harness** is the consensus frame of early 2026; four independent primary sources (OpenAI, martinfowler.com/Thoughtworks, Anthropic, LangChain) converged on it within months.
- **The harness is a control system**: feedforward guides (rules files, conventions, skills) + feedback sensors (tests, linters, type checks, AI review, browser verification), spanning computational (deterministic, cheap) and inferential (LLM-judged, expensive) controls. Humans iterate on the harness, not on individual outputs.
- **The operative discipline is Hashimoto's rule**: every agent mistake becomes a permanent harness improvement — an AGENTS.md line, a hook, a linter, a verification tool — so the mistake becomes impossible rather than re-prompted against. Deterministic hooks > advisory instructions.
- **Environment legibility is the bottleneck**: anything not reachable in-context does not exist to the agent. Progressive disclosure, repo-as-source-of-truth, and mechanical enforcement of architecture are the highest-leverage repo changes.
- **Evidence is two-sided**: harness changes alone moved LangChain +13.7 points / 25 leaderboard places on Terminal-Bench 2.0, and same-model cross-harness spreads of 5–36 points are documented; but ALE data shows model choice can still dominate (≈3× the spread), and lean harnesses can match rich ones at 40–60% lower cost. Match harness investment to task horizon: long-running, multi-session, verification-heavy work is where the harness pays.
- **Sandboxing hardened in 2026**: microVMs (Docker Sandboxes GA, Firecracker-based platforms) over plain containers for autonomous agents; permissions and prompts are reasoning-layer controls, hypervisors are not.
- **A harness can start at 100 lines** (mini-swe-agent, Ralph loop) — the value is in the surrounding sensors, artifacts, and iteration loop, not framework complexity ("a harness, not a framework").

## Sources

- OpenAI — Harness engineering: leveraging Codex in an agent-first world: https://openai.com/index/harness-engineering/ (direct fetch blocked; content verified via the mirrors/analyses below)
    - InfoQ coverage: https://www.infoq.com/news/2026/02/openai-harness-engineering-codex/
    - Alex Lavaee, "OpenAI's Agent-First Codebase Learnings": https://alexlavaee.me/blog/openai-agent-first-codebase-learnings/
    - Jesse Tomchak notes: https://jessetomchak.com/2026/03/04/harness-engineering-leveraging-codex-in.html
    - Adithya Giridharan analysis: https://medium.com/@AdithyaGiridharan/openais-harness-engineering-post-is-a-blueprint-for-the-agent-first-era-d9932851dcee
- Birgitta Böckeler (martinfowler.com) — Harness engineering for coding agent users: https://martinfowler.com/articles/harness-engineering.html
- Mitchell Hashimoto — My AI Adoption Journey: https://mitchellh.com/writing/my-ai-adoption-journey
- Anthropic — Effective harnesses for long-running agents: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- LangChain — Improving Deep Agents with harness engineering: https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering
    - Companion: Evaluating Deep Agents CLI on Terminal Bench 2.0: https://blog.langchain.com/evaluating-deepagents-cli-on-terminal-bench-2-0/
- Agents' Last Exam — Does the Harness Matter? Lessons from ALE-Claw: https://agents-last-exam.org/blogs/harness-matters
- Daniel Vaughan — The Harness Effect (same model, 16-point gap): https://codex.danielvaughan.com/2026/04/19/the-harness-effect-same-model-different-tool-different-score/
- Digital Applied — SWE-bench in 2026: Benchmarks vs Scaffolding Reality: https://www.digitalapplied.com/blog/swe-bench-verified-june-2026-benchmark-vs-scaffolding-analysis
- arXiv — Stop Comparing LLM Agents Without Disclosing the Harness: https://arxiv.org/html/2605.23950
- Geoffrey Huntley — Ralph Wiggum as a "software engineer": https://ghuntley.com/ralph/
- Claude Code hooks as deterministic guardrails: https://paddo.dev/blog/claude-code-hooks-guardrails/ ; https://blakecrosley.com/blog/claude-code-hooks-explained ; https://ranthebuilder.cloud/blog/agentic-coding-hooks-deterministic-ai-guardrails/
- Sandboxing: Northflank, How to sandbox AI agents in 2026: https://northflank.com/blog/how-to-sandbox-ai-agents ; Docker Sandboxes / microVM isolation: https://codex.danielvaughan.com/2026/04/13/docker-sandboxes-codex-cli-microvm-isolation/ ; The State of MicroVM Isolation in 2026: https://emirb.github.io/blog/microvm-2026/
- mini-swe-agent (100-line agent): https://github.com/SWE-agent/mini-swe-agent
- Thorsten Ball — How to Build an Agent (ampcode): https://ampcode.com/notes/how-to-build-an-agent
- awesome-harness-engineering: https://github.com/walkinglabs/awesome-harness-engineering
- AGENTS.md guides: https://www.augmentcode.com/guides/how-to-build-agents-md ; https://www.harness.io/blog/the-agent-native-repo-why-agents-md-is-the-new-standard
- ZenML LLMOps database — Harness Engineering for Agentic Coding Systems (LangChain case): https://www.zenml.io/llmops-database/harness-engineering-for-agentic-coding-systems
