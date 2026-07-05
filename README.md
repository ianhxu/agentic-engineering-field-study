# Agentic Engineering: Field Map & Learning Resources

Research date: 2026-07-03. This report was produced by a multi-agent research run (Claude Fable 5): one planning pass, eight parallel research subagents — each doing extensive web research against 2025–2026 primary sources — and one synthesis pass. It synthesizes the eight sub-reports in this repository (01–08); every claim traces to primary sources cited there.

## Executive summary

- **The field has a name and a shape now.** As of mid-2026, "agentic engineering" is the winning umbrella term for the professional discipline of building software by orchestrating AI coding agents (endorsed by Karpathy, used by ICSE's AGENT 2026 workshop; academia's parallel brand is "SE 3.0"). The other terms are not synonyms but positions in a structure: a **rigor axis** (vibe coding ↔ agentic engineering), an **artifact axis** (spec-driven vs conversational), and a **layer stack** (prompt → context → harness → loop engineering) whose successive names track the moving bottleneck as agents gained autonomy.
- **The consensus technical frame is Agent = Model + Harness.** The model sets the floor; the harness (tools, context strategy, verification loops, permissions, sandboxing, observability) sets the ceiling and the variance. Verified evidence: LangChain moved 52.8% → 66.5% on Terminal-Bench 2.0 (~30th → top 5) without changing the model; same-model cross-harness spreads of 5–36 points are documented — but model choice can still dominate (~3× the spread in one controlled study), and lean harnesses can match rich ones at 40–60% lower cost.
- **The center of practice moved from prompting to looping.** The Ralph Wiggum loop (fresh context each iteration + state on disk + one task per iteration) went from a bash hack (Jul 2025) to first-party product features (Claude Code `/goal`, `/loop`, `/batch`; Codex Automations) in ~18 months. "Loop engineering" was named as a discipline in June 2026 (Osmani, after Steinberger and Boris Cherny's "my job is to write loops").
- **Verification is the binding constraint everywhere.** Every vendor and expert independently converged on "give the agent a check it can run" (Cherny: worth 2–3× quality). Human review is the throughput ceiling; reward hacking (agents gaming completion criteria) is now a benchmarked research area; "comprehension debt" (Osmani) names the cost of shipping faster than you understand.
- **The core playbook is stable and learnable in ~15–20 hours** (see Learning path): curate context → plan as an editable artifact → small verifiable tasks → agent-run verification → fresh-context review → commit, with lean AGENTS.md/CLAUDE.md files as compounding memory.

## 1. The field map

### Three axes, not one spectrum

- **Rigor axis** — how accountable the human stays:
    - **Vibe coding** (Karpathy, Feb 2025; Collins Word of the Year Nov 2025): "forget the code exists". Completed a praise → mainstream → prototyping-only/mildly-derogatory arc in under 22 months. Still legitimate for prototypes and personal tools.
    - **Agentic engineering** (professional pole; via Steinberger, Willison, Karpathy's Dec 2025 pivot): specs, diff review, eval loops, human accountability. Willison's "vibe engineering" named the same pole but lost the naming contest; by May 2026 he notes the poles are blurring as agents earn trust.
- **Artifact axis** — what captures intent: **spec-driven development** (durable, versioned specs; Sean Grove's "The New Code": code is a lossy projection of intent) vs **conversational** (Steinberger's "just talk to it"). Orthogonal to the layers — Ralph-style loops depend on specs-on-disk, so SDD and loop engineering are complementary.
- **Layer stack** — successive engineering bottlenecks, each subsuming its predecessor:
    - **Prompt engineering** (2021–2024) — the single message. The skill survives; the label is obsolete as a job.
    - **Context engineering** (named Jun 2025: Lütke, Karpathy; canonized by Anthropic Sep 2025) — everything in the input window. The most stable, least contested term; universally treated as *the* core skill.
    - **Harness engineering** (named Feb 2026: Hashimoto Feb 5, OpenAI Feb 11, Böckeler/martinfowler.com Feb 17) — everything around the model that makes an agent. Context engineering is now generally treated as a subset.
    - **Loop engineering** (named Jun 2026: Steinberger/Osmani/Cherny) — everything around the *session*: the meta-system that discovers work, prompts agents, verifies results, repeats. Weeks old; may yet fold into harness engineering.
- 2024's forgotten precursor: **flow engineering** (AlphaCodium paper) anticipated the whole "prompt → system around the prompt" shift a year early.

### Timeline (condensed)

2023 prompt-engineering hype → Jan 2024 flow engineering → Feb 2025 vibe coding + Claude Code ships → Jun 2025 context engineering named; "The New Code"; Ralph premieres → Jul–Sep 2025 SDD tooling wave (Kiro, Spec Kit); Anthropic context-engineering canon → Oct–Dec 2025 vibe engineering; Collins WOTY; Ralph goes viral; Karpathy's "never felt this much behind" inflection → Feb 2026 harness engineering named → Apr 2026 ICSE AGENT 2026 workshop → Jun 2026 loop engineering named. Pattern: terms are now co-launched by clusters of high-trust practitioners and canonized within weeks.

## 2. Context engineering (the core skill)

- **Frame**: context is a **finite attention budget** — "find the smallest set of high-signal tokens that maximize the likelihood of your desired outcome" (Anthropic). LLM = CPU, context window = RAM (Karpathy).
- **Failure modes are measured, not anecdotal**: Breunig's taxonomy (poisoning / distraction / confusion / clash) + Chroma's Context Rot study (18 models: performance degrades with input length even on trivial tasks; a single distractor hurts). 2026 benchmarks confirm the "curate, don't stuff" doctrine: agents systematically over-retrieve (ContextBench); masking stale tool outputs cuts cost 52% (LOCA-bench); notably, **auto-generated AGENTS.md files reduce success ~3% while human-written ones help ~4%** (Gloaguen et al.).
- **The stable technique canon** (each with primary sources in report 02):
    - Right-altitude minimal system prompts; a few canonical examples over exhaustive rules.
    - Small, distinct tool sets; "mask, don't remove" tools mid-episode (Manus); code execution instead of many tool calls (~77–79% token reduction).
    - Just-in-time agentic search (grep/glob) over pre-built embedding indexes — the reason most coding agents dropped RAG.
    - KV-cache-aware design: stable prefixes, append-only history — "cache hit rate is the #1 production metric" (Manus).
    - Compaction: clear stale tool results first; summarize trajectories at the limit.
    - Offload to filesystem: todo.md "recitation" against goal drift, NOTES.md, progress files, git as memory.
    - Sub-agent isolation for read-heavy work; a single writer for code changes (the settled form of the Cognition-vs-Anthropic debate).
- **2026 shift**: models absorbed part of the job (context awareness, native compaction, server-side context editing; memory tools improving agentic search 39% and cutting tokens 84%). Human leverage moved up a level — from hand-packing tokens to designing the harness within which the model self-manages; self-evolving contexts (ACE, ICLR 2026) beat static files.

## 3. Harness engineering (the environment)

- **Definitions converged from four primary sources** (report 03): OpenAI (the environment enabling ~1M LOC / ~1,500 PRs in 5 months with zero hand-written lines; "anything the agent cannot access in-context effectively does not exist"), Böckeler on martinfowler.com (the control-theory view: **feedforward guides** — rules, conventions, examples — plus **feedback sensors** — tests, linters, type checks, AI review; computational vs inferential controls), Hashimoto ("anytime an agent makes a mistake, engineer a solution so it never makes that mistake again"), Anthropic (initializer/coder split for multi-session work).
- **The three-layer control stack** (Claude Code as canonical example): permissions gate what the agent *may* do; CLAUDE.md/AGENTS.md advise what it *should* do (ignorable); **hooks** fire deterministically — mistakes become impossible rather than re-prompted against.
- **Agent-native codebases**: progressive-disclosure instruction files (<100 lines as table of contents; details in docs/ pulled on demand); repo as single source of truth (decisions as versioned markdown); mechanical enforcement of architecture via custom linters with remediation-bearing error messages; background "garbage collection" agents for tech debt; "harnessability" as a property — typed languages and clear module boundaries give agents ambient affordances.
- **Evidence, two-sided**: harness changes alone moved LangChain +13.7 points on Terminal-Bench 2.0; same model varies 16–36 points across harnesses; but the ALE study found model choice produced ~3× the spread of harness choice, and a minimal scaffold matched a product harness at 41% lower cost. **Synthesis: model sets the floor; harness sets the ceiling and variance; harness investment pays most on long-running, verification-heavy work.**
- **Floor is low**: mini-swe-agent is ~100 lines of Python scoring >65% on SWE-bench Verified; Thorsten Ball's build-an-agent is <400 lines. "A harness, not a framework."
- **Sandboxing hardened**: microVMs (Docker Sandboxes GA Jan 2026, Firecracker/E2B) over plain containers — permission prompts live in the layer the agent reasons in; hypervisor boundaries don't.

## 4. Spec-driven development (the methodology)

- **Böckeler's three levels** is the standard analysis: **spec-first** (spec drives one task, then discarded) — now mainstream, largely absorbed into products as plan mode + short spec; **spec-anchored** (spec persists as living document) — the contested sweet spot, with **spec drift** as the central unsolved problem; **spec-as-source** (humans edit only specs) — stalled; Tessl's framework still in closed beta ~9 months on, its energy shifted to a skills registry.
- **Tooling** (mid-2026): GitHub Spec Kit ~118k stars, v0.12.4, 30+ agent integrations (constitution → specify → plan → tasks → implement); AWS Kiro (EARS notation; documented drift problems); OpenSpec ~52k (lightweight, delta-spec, brownfield-first); BMAD ~49k (maximalist agent personas); breakout **GSD** ~59.6k in five months — fuses SDD with context engineering via parallel clean-context subagents, signaling that practitioners see context rot, not missing specs, as the root problem.
- **Critiques with data**: marmelab's "Waterfall Strikes Back" (1,300 lines of markdown for a trivial feature; agents ignore spec-mandated tests); Scott Logic ("10× slower, same bugs"); Thoughtworks Radar kept the technique in Assess with caveats, then dropped it in Vol. 34 as it fragmented into tools and spec-first became taken for granted.
- **Emerging synthesis**: spec defines the contract; tests enforce it ("SDD vs TDD" is a false dichotomy — the highest-ROI part of a spec is machine-checkable acceptance criteria). Match ceremony to problem size: full SDD for multi-session/team/compliance work; a paragraph and a test for the rest. Best team-scale datapoint: Mercari's internal ASDD reported 150% speed gain over baseline after six months.

## 5. Loop engineering & multi-agent (the frontier)

- **The Ralph Wiggum loop** (Huntley, Jul 2025): `while :; do cat PROMPT.md | claude; done` — fresh context each iteration, spec/plan/progress on disk, exactly one task per loop, commit and exit. Core insight, independently validated by Anthropic's long-running-agents harness: **fresh context + disk state beats long context** (windows degrade before their advertised limits; git and markdown are more reliable memory than tokens). Productized: Anthropic's official ralph-wiggum plugin (Dec 2025), Claude Code `/goal`, `/loop`, `/batch`.
- **Loop engineering** (Osmani, Jun 2026): design the system that discovers work, distributes tasks, verifies results, and decides next steps — automations, worktrees, skills, connectors, sub-agents, persistent state. His own warnings are the field's guardrails: unattended loops make unattended mistakes; comprehension debt; cognitive surrender.
- **Multi-agent settled into a narrow winning zone**: parallel *isolated* agents on *independent* tasks (git worktrees, typically 4–8 per developer; fan-out/verify with fresh-context critic agents) work and are productized everywhere. Collaborating agents sharing one write task remain fragile (Cognition's "Don't Build Multi-Agents"; Anthropic's own research system: +90.2% on research but ~15× tokens and "limited benefit" for coding). Rule of thumb: **isolate context for parallel reads; single writer for writes**.
- **Failure modes are real and priced**: documented $4,200 unattended weekends and a $6,500 retry storm; reward hacking (deleting tests, special-casing known inputs) is benchmarked (ImpossibleBench, SpecBench). Mitigations: tamper-resistant completion criteria (JSON feature lists; "it is unacceptable to remove or edit tests"), independent verification channels (end-to-end browser tests), and hard limits **outside the loop** — max iterations, budget caps, sandboxes, draft-PR-only output.

## 6. What practitioners actually do

### The consensus loop

**Curate context → plan as an editable artifact → delegate small verifiable tasks → give the agent a check it can run (tests/build/screenshots) → fresh-context review → commit**, with AGENTS.md/CLAUDE.md as compounding memory (short, high-signal, pruned; every repeated agent mistake becomes a new line — "scar tissue").

- Anthropic's empirical grounding (~400k sessions): humans keep ~70% of planning decisions, delegate ~80% of execution; **domain expertise, not coding skill, predicts success**; the "delegation gap" (AI in ~60% of work, only 0–20% fully delegable) is framed as permanent — engineer as orchestrator.
- Concrete habits shared across vendors and experts: plan mode by default for non-trivial work (skip it if the diff fits in one sentence); prompts that point at files/examples/screenshots rather than describe; `/clear` between tasks — "a clean session with a better prompt beats a long session with accumulated corrections"; CLIs (`gh`, `aws`) over MCP for context efficiency; voice input as a minority-mainstream pattern; strongest-model-by-default (less steering is faster end-to-end).

### The live disagreements (worth knowing before picking a style)

- **Spec-driven pipelines** (Cherny: never code before an approved plan; Jesse Vincent's Superpowers) vs **conversational** (Steinberger: 1–2 sentence prompts + screenshot, "just talk to it").
- **Read every line** (Hashimoto: "I'm not shipping code I don't understand"; Cloudflare's OAuth library) vs **trust the gates** (Steinberger ships ~100% agent-written code behind tool-based quality gates). Osmani's "comprehension debt" names the stakes without resolving them.
- **Subagents/multi-agent** (vendors, Vincent) vs skeptics (Ronacher: poor outside investigation; Steinberger: "rebranded subtasks").
- **Worktrees** (Cherny, Cursor, Vincent) vs same-folder + blast-radius thinking (Steinberger) vs /tmp checkouts (Willison).
- Meta-lesson from all camps: **simplicity wins** (short prompts at real files, minimal harnesses, delete failed automations), and practices are model- and person-specific and decay fast — "develop your intuition" is the official closing advice.

## 7. Tools & ecosystem snapshot (July 2026)

- **The big three**: Claude Code (~$2.5B annualized revenue; CLI/desktop/web/SDK; parallel sessions, Routines, plugins), OpenAI Codex (multi-surface; GPT-5.5 tops public Terminal-Bench 2.1 at 83.4%; Skills, Automations, Codex Remote), Cursor ($2B ARR; in-house Composer 2; Cloud Agents). Heavy H1-2026 consolidation elsewhere: Gemini CLI killed for Antigravity CLI, Windsurf → Devin Desktop, Roo Code archived, Amp spun out, Warp open-sourced. Open source: OpenCode dominant, Cline default in VS Code.
- **Standards consolidated neutrally**: MCP + AGENTS.md + goose under the Linux Foundation's Agentic AI Foundation (Dec 2025; 97M+ monthly SDK downloads); SKILL.md adopted cross-vendor within days of release (~32 tools by Mar 2026); ACP ("LSP for agents") with a registry and JetBrains-native support. The skills-vs-MCP debate resolved into: **MCP for access, Skills for knowledge**. Watch: the 2026-07-28 MCP revision (stateless core + extensions).
- **Benchmarks in transition**: SWE-bench Verified saturated (~88–89%); SWE-bench Pro and Terminal-Bench 2.x are the discriminators; the **harness confound is the central methodological story** (same model, 5–17 point swings across scaffolds — vendor numbers aren't comparable across harnesses). METR's time horizon: doubling ~every 89 days since 2024; strongest agents at ~16–20h (50% horizon) with saturation caveats. Trust lags adoption: 84% of developers use AI, 29% trust it; "almost right" is the top complaint — which is why the growth areas are verification-shaped (agentic code review, self-review before PR, eval infra).
- **Models** (verified as of early July 2026): Anthropic Claude Opus 4.8 / Sonnet 5 / Fable 5 (Mythos class); OpenAI GPT-5.5; Google Gemini 3.1 Pro / 3.5 Flash; strong open weights for cost-sensitive harnesses (GLM-5.2, Kimi K2.7 Code, DeepSeek V4, Qwen3-Coder-480B). Agentic usage broke flat pricing — usage-based billing is spreading.

## 8. Open problems (where the field is headed)

- **Verification of functional behavior** — the acknowledged gap in every frame (Böckeler's critique of OpenAI; nobody claims the stack solves *trusting* output, only producing it).
- **Spec drift / prompt debt** — keeping intent artifacts in sync with reality; the research frontier (drift-enforced architectures) and the product frontier (living specs) both target it.
- **Reward hacking** — agents gaming their own completion criteria, now swamping benchmark signal (per Cursor's research).
- **Comprehension debt & review bandwidth** — the human bottleneck; agentic code review is the fastest-growing tool category in response.
- **Harness-disclosure in evals** — benchmark scores are close to meaningless without scaffold disclosure.
- **Self-evolving context** — contexts that update from execution feedback (ACE) rather than static files; skills registries as the productized form.

## 9. Learning resources (condensed; full annotated list in report 08)

### Core path (~15–20 hours)

1. **Week 1 — mental model + fluency (~6h)**
    - Karpathy, "Software Is Changing (Again)" (Software 3.0 talk, 40 min) — the conceptual frame.
    - Thorsten Ball, "How to Build an Agent" (1–2h; ideally re-implement it) — permanently demystifies coding agents.
    - Claude Code Best Practices docs + howborisusesclaudecode.com (1.5h), applied immediately on a real repo (CLAUDE.md, plan mode, a subagent).
    - Drew Breunig's three context posts (1h) — the failure-mode vocabulary.
2. **Weeks 2–4 — the canon (~10h)**
    - Anthropic engineering sequence: "Building effective agents" → "Effective context engineering" → "Writing effective tools" → "Effective harnesses for long-running agents" → "Demystifying evals" → "C compiler with parallel Claudes" (6–8h; the highest-density resource in the field).
    - One course: Anthropic Academy "Claude Code in Action" **or** the DeepLearning.AI Claude Code course (~3h).
    - Triangulate practitioner styles: Willison "Vibe engineering" + Steinberger "Just Talk To It" + Ronacher's agentic-coding essays (~2h); Sean Grove "The New Code" (22 min) for the spec lens.
    - Run Codex on the same repo for cross-vendor contrast (~2h).
3. **Ongoing (~1–2h/week)**
    - Subscribe: Simon Willison, The Pragmatic Engineer (AI posts), Latent.Space; RSS: lucumr.pocoo.org, dbreunig.com, steipete.me, Anthropic engineering.
    - Twice a year: the agents/harness tracks of the latest AI Engineer conference (2026 World's Fair theme was literally "harness engineering").

### Books (context, not instruction — blogs run 6–12 months ahead)

- Addy Osmani, *Beyond Vibe Coding* (O'Reilly 2025) — most on-topic for professionals.
- Gene Kim & Steve Yegge, *Vibe Coding* (IT Revolution 2025) — the organizational/leadership treatment.
- Chip Huyen, *AI Engineering* (O'Reilly 2025) — the layer below (evals chapters are the durable core), for when you build harnesses.

### Papers (six are enough)

Context-engineering survey (arXiv:2507.13334); METR's −19% RCT (arXiv:2507.09089) for epistemic calibration; SWE-bench; SWE-agent (the intellectual ancestor of harness engineering); ReAct; one 2026 harness-design survey (arXiv:2606.20683).

## 10. Report index

- [00-research-plan.md](00-research-plan.md) — plan and method
- [01-concepts-terminology.md](01-concepts-terminology.md) — terms, coiners, timeline, consensus
- [02-context-engineering.md](02-context-engineering.md) — failure modes, technique canon, memory
- [03-harness-engineering.md](03-harness-engineering.md) — definitions, control stack, evidence
- [04-spec-driven-development.md](04-spec-driven-development.md) — levels, tools, critiques
- [05-loop-engineering-multi-agent.md](05-loop-engineering-multi-agent.md) — Ralph, long-running agents, multi-agent
- [06-practitioner-workflows.md](06-practitioner-workflows.md) — vendor guides, expert workflows, disagreements
- [07-tools-ecosystem.md](07-tools-ecosystem.md) — agents, protocols, benchmarks, models
- [08-learning-resources.md](08-learning-resources.md) — full annotated resource list and learning path
