# Research Plan: Agentic Engineering — Field Map & Learning Resources

Date: 2026-07-03
Status: plan (phase 1 of systematic research)

## Goal

Build a systematic map of the field variously called vibe coding / agentic engineering / prompt engineering / context engineering / harness engineering / spec-driven development / loop engineering — how the concepts relate and evolve, what the state of the art is as of mid-2026, and what the best learning resources are.

## Preliminary landscape (from planning searches, 2026-07-03)

- The field has professionalized rapidly: vibe coding (Karpathy, Feb 2025; Collins Word of the Year 2025) → context engineering (mid-2025, successor framing to prompt engineering) → harness engineering + loop engineering (late 2025–2026, "the main focus of engineering investment in 2026").
- Harness engineering has canonical sources now: OpenAI "Harness engineering: leveraging Codex in an agent-first world", Martin Fowler's article, Mitchell Hashimoto's premise ("engineer a solution so the agent never makes that mistake again"), Anthropic "Effective harnesses for long-running agents". LangChain reportedly moved 30th → 5th on Terminal Bench 2.0 purely via harness changes.
- Loop engineering: Geoffrey Huntley's "Ralph Wiggum" loop (fresh-context agent in a while loop against a spec); popularized by Addy Osmani, Peter Steinberger, Boris Cherny ("my job is now to write loops"). By mid-2026 the pattern ships inside products (Codex app, Claude Code).
- Spec-driven development: GitHub Spec Kit (93k+ stars), AWS Kiro, Tessl (spec-as-source + spec registry), OpenSpec, BMAD. Three levels: spec-first / spec-anchored / spec-as-source (Martin Fowler / Birgitta Böckeler analysis).
- Anthropic published a "2026 Agentic Coding Trends Report" (delegation gap, orchestration era). Claude Code best-practices docs and "How Claude Code is used in practice" research exist.
- Learning resources exist at course level now (MIT Missing Semester "Agentic Coding" 2026, DeepLearning.AI, Hugging Face Agents course), books (e.g. Addy Osmani "Beyond Vibe Coding"), and strong practitioner blogs.

## Research aspects (one subagent each)

1. Concept landscape & terminology evolution — timeline and precise definitions of all the terms; who coined what; how they relate (layers vs successors); where naming controversy remains; state of consensus July 2026.
2. Context engineering — principles and concrete techniques (system prompts, retrieval, memory, compaction, sub-agent isolation, context rot); canonical sources and research.
3. Harness engineering — what a harness is; components (tools, permissions, sandboxing, verification loops, observability); key writings; measurable impact; practical patterns.
4. Spec-driven development — methodology, tools (Spec Kit, Kiro, Tessl, OpenSpec, BMAD), three levels of SDD, critiques, when to use.
5. Loop engineering & autonomous / multi-agent patterns — Ralph Wiggum loop, long-running agents, orchestrator/subagent patterns, parallelism, verification loops; failure modes.
6. Practitioner workflows & best practices — official guides (Anthropic, OpenAI) + key practitioners (Simon Willison, Armin Ronacher, Mitchell Hashimoto, Peter Steinberger, Addy Osmani, Drew Breunig, Boris Cherny…); concrete daily workflow patterns (AGENTS.md/CLAUDE.md, plan-then-implement, TDD with agents, code review, memory files).
7. Tools & ecosystem — coding agents (Claude Code, Codex, Cursor, Copilot, Gemini CLI, Devin, open-source harnesses), MCP, skills/plugins, evals & benchmarks (SWE-bench, Terminal-Bench 2.0), where the ecosystem is heading.
8. Learning resources — curated: courses, books, official docs, blogs/newsletters, talks/podcasts, papers/surveys, awesome lists, communities; with a suggested learning path for an experienced engineer.

## Method

- Each subagent: extensive web search (favor 2025–2026 sources), fetch and read primary sources, write a detailed report to `0N-<topic>.md` with a Sources section.
- Synthesis: merge the eight reports into `10-final-report.md`.

## Deliverables

- `00-research-plan.md` (this file)
- `01-concepts-terminology.md` … `08-learning-resources.md` (subagent reports)
- `10-final-report.md` (synthesis)
