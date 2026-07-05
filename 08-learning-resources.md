# Learning Resources for Agentic Engineering (as of 2026-07)

Curated for experienced software engineers (not ML beginners). All resources below were verified via web search and/or direct fetch on 2026-07-03 unless explicitly marked otherwise.

## Overview

The learning landscape for agentic engineering in mid-2026 has three notable properties:

1. **The best material is short-form and recent.** Unlike classic engineering topics, the highest-signal content is blog posts, official engineering write-ups, and conference talks from 2025–2026 — not books or long courses. Books lag; several of the best "courses" are 1–3 hour efforts.
2. **Vendors are the best teachers of their own tools.** Anthropic's engineering blog + Anthropic Academy and OpenAI's Codex docs + Cookbook are unusually good, because the teams that built Claude Code and Codex write down what actually works. Treat vendor docs as primary learning material, not just reference.
3. **The vocabulary has stabilized enough to navigate by.** "Context engineering" (mid-2025), "harness engineering" (the AI Engineer World's Fair 2026 theme), "agentic engineering" / "vibe engineering" (Simon Willison's framing), and "spec-driven development" are now the load-bearing search terms. The field moved from "can agents code?" (2024–2025) to "how do we make agent work dependable?" (2026) — reliability, evals, verification, and parallel/long-running agent orchestration are where the frontier discussion is.

A practical implication: prefer a small set of living sources (Anthropic engineering blog, Simon Willison, Latent.Space, a couple of practitioners' blogs) over any single comprehensive course, and budget most learning time for hands-on practice with one primary agent (e.g. Claude Code) plus one secondary (e.g. Codex) for contrast.

## Courses

- **MIT Missing Semester 2026 — "Agentic Coding" lecture** — https://missing.csail.mit.edu/2026/agentic-coding/
    - Author/format: MIT SIPB-adjacent instructors; free lecture notes + YouTube recording (delivered 2026-01-21 as part of the 2026 Missing Semester run).
    - Covers: how models/agents work, privacy, use cases (feature implementation, bug fixing, refactoring, code review, code comprehension, natural-language shell), parallel agents, MCP, sandboxing agents in containers/VMs, "what to watch out for", recommended software (Claude Code, Codex, opencode, GitHub CLI), plus six hands-on exercises. Builds on the companion "Development Environment and Tools" lecture.
    - Why: the single best *neutral, academic* on-ramp — concise, tool-agnostic, safety-aware, and free. Notable as a signal that agentic coding is now standard CS curriculum.
    - Time: ~2–4 h including exercises.
- **Anthropic Academy (anthropic.skilljar.com)** — https://anthropic.skilljar.com/
    - Author/format: Anthropic; ~20 free self-paced courses with quizzes and certificates. The github.com/anthropics/courses repo was the earlier incarnation; Skilljar is now the maintained home.
    - Most relevant for this audience:
        - **Claude Code in Action** (https://anthropic.skilljar.com/claude-code-in-action) — the full operational workflow: context management, CLAUDE.md, custom commands, hooks, MCP, CI/SDK usage. The flagship course for practitioners.
        - **Claude Code 101** — shorter daily-workflow intro (skippable if already fluent).
        - **Introduction to Agent Skills** and **Introduction to Subagents** — newer short courses on the Skills/subagent mechanisms.
        - **Introduction to Model Context Protocol** + **MCP: Advanced Topics** — build MCP servers/clients from scratch in Python.
        - **Building with the Claude API** — deeper platform course (tool use, agents, evals).
    - Why: free, official, current, certificate included; the natural "second step" after reading the best-practices post. Caveat: some 101-level material is redundant for a daily Claude Code user.
    - Time: 2–4 h each; Claude Code in Action ~3–5 h.
- **DeepLearning.AI — "Claude Code: A Highly Agentic Coding Assistant"** — https://www.deeplearning.ai/courses/claude-code-a-highly-agentic-coding-assistant
    - Author/format: Elie Schoppik (Anthropic Head of Technical Education), built with Anthropic; free short course (video + hands-on). Endorsed publicly by Andrew Ng as "the best way to learn to use it well".
    - Covers: best practices for context provision, exploring a RAG chatbot codebase, notebook data analysis, building a web app from a Figma mockup via MCP (Playwright + Figma MCP servers).
    - Why: high production quality and concrete end-to-end examples; good if you prefer guided video over docs. Overlaps heavily with Anthropic's own courses — pick one.
    - Time: ~1.5–2.5 h.
- **DeepLearning.AI — "Agentic AI" (Andrew Ng)** — https://www.deeplearning.ai/courses/agentic-ai
    - Author/format: Andrew Ng; paid/freemium course, 5 modules (~2 h each).
    - Covers: the four agentic design patterns (reflection, tool use, planning, multi-agent collaboration), evals and error analysis for agentic workflows — building agents, not using coding agents.
    - Why: the best-structured conceptual grounding on *why* agent loops work and how to debug them with evals; complements (does not replace) coding-agent practice. Caveat: framework-level, Python-centric, not about Claude Code/Codex workflows.
    - Time: ~10 h.
- **Hugging Face Agents Course** — https://huggingface.co/learn/agents-course/unit0/introduction
    - Author/format: Hugging Face; free, 4 units + bonus units, quizzes, free certificate, final benchmark (GAIA-based) with leaderboard.
    - Covers: agent fundamentals, LLMs/tool calling, smolagents/LangGraph/LlamaIndex frameworks, observability, a final graded agent project.
    - Why: the standard free "build agents with open tooling" course; good breadth across frameworks. Caveat: framework churn means details date quickly; it is about building agents rather than agentic *coding* practice.
    - Time: ~15–25 h if done fully; skimming Units 1–2 (~4 h) captures most value for this audience.
- **Frontend Masters — Claude Code courses** — https://frontendmasters.com/courses/claude-code/ and https://frontendmasters.com/courses/pro-ai/
    - Author/format: Lydia Hallie (Anthropic) — free "Claude Code" course; Steve Kinney — "Cursor & Claude Code: Professional AI Setup" (paid); there is also an "Advanced Claude Code" workshop (https://frontendmasters.com/workshops/advanced-claude-code/).
    - Covers: CLAUDE.md, plan mode, permissions/deny mode, effort/model selection vs cost; Kinney's course adds Cursor workflows, markdown project plans, background agents, scope/token discipline.
    - Why: highest-quality video format among commercial options; the Hallie course being free and taught by Anthropic staff is a standout. Caveat: web-dev flavored examples.
    - Time: ~3–6 h per course.
- **Boot.dev — "Build an AI Agent in Python"** — https://www.boot.dev/courses/build-ai-agent-python
    - Author/format: Boot.dev interactive course; free tier sufficient to complete (uses free OpenRouter models).
    - Covers: build a toy Claude Code — function calling, file reading/editing, code execution, the feedback loop.
    - Why: a guided, gamified alternative to Thorsten Ball's post (below) if you want structure. Caveat: aimed slightly below a senior engineer's level; the Ball post achieves the same insight faster.
    - Time: ~5–10 h.
- **Kaggle/Google — 5-Day AI Agents Intensive (2025)** — https://www.kaggle.com/whitepaper-agents
    - Author/format: Google + Kaggle; free whitepapers ("Agents", "Agents Companion", "Introduction to Agents" 2025 edition, "Agent Quality"), companion codelabs and podcast episodes; the live intensive ran Sep 2025 with 1.5M+ learners.
    - Why: Google's architectural framing (agent ops, evaluation, multi-agent patterns) in compact PDF form; useful as a survey checkpoint rather than a hands-on course.
    - Time: ~1–2 h per whitepaper.
- Skipped deliberately: Udemy/Coursera SEO-listicle courses ("Claude Code Beginner to Pro" etc.) — nothing found that beats the free official material above.

## Books

Honest framing: in this field books are context, not instruction — the blog/docs layer is 6–12 months ahead. The four below are the ones worth the shelf space.

- **Addy Osmani — *Beyond Vibe Coding: From Coder to AI-Era Developer*** — https://www.oreilly.com/library/view/beyond-vibe-coding/9798341634749/ (companion site: https://beyond.addy.ie/)
    - O'Reilly, Sep 2025, 252 pp. Google engineering leader. Covers the vibe-coding-to-AI-assisted-engineering spectrum: prompt/context habits, validation and review discipline, multi-agent workflows, team/org adoption. Reviewed approvingly by Simon Willison (https://simonwillison.net/2025/Sep/4/beyond-vibe-coding/).
    - Why: the most directly on-topic book for a professional engineer; short and pragmatic. Caveat: tool specifics were already dated at print — read for the durable judgment frameworks.
    - Time: ~5–7 h.
- **Gene Kim & Steve Yegge — *Vibe Coding: Building Production-Grade Software With GenAI, Chat, Agents, and Beyond*** — https://itrevolution.com/product/vibe-coding-book/
    - IT Revolution, Oct 2025 (foreword by Dario Amodei). Covers the changed developer loop, trust calibration ("trust but verify" war stories: agents deleting tests, 3,000-line functions), team/org culture change, FAAFO framing.
    - Why: the best *organizational/leadership* treatment, from authors with real production scars; genuinely fun to read. Caveats: title fights Karpathy's original definition of vibe coding (Willison publicly objected: https://simonwillison.net/2025/May/1/not-vibe-coding/); more narrative than manual.
    - Time: ~8–10 h.
- **Chip Huyen — *AI Engineering: Building Applications with Foundation Models*** — https://www.oreilly.com/library/view/ai-engineering/9781098166298/ (resources: https://github.com/chiphuyen/aie-book)
    - O'Reilly, Jan 2025. Covers evaluation methodology, prompt engineering, RAG, agents (planning, failure modes, memory), finetuning, inference optimization. Reported as the most-read book on the O'Reilly platform.
    - Why: the reference for the *layer below* coding agents — read it when you start building harnesses/agents rather than just driving them; the evaluation chapters are the durable core. Caveat: not about coding-agent workflow.
    - Time: ~15–20 h (selective reading recommended: evals + agents chapters first).
- **Thorsten Ball — "How to Build an Agent"** — https://ampcode.com/notes/how-to-build-an-agent
    - Not a book — a free Amp (Sourcegraph) blog post, Apr 2025, by the author of *Writing an Interpreter in Go*. Walks through a functioning code-editing agent in <400 lines of Go: an LLM, a loop, and tools (read/list/edit files).
    - Why: the single highest ROI hour in this list — permanently demystifies what Claude Code/Codex are. Port it to your language of choice for double value.
    - Time: 1–2 h.
- Watch item, unverified as a book: **Gergely Orosz + Simon Willison** have collaborated repeatedly (Pragmatic Engineer podcast episode #1 "AI tools for software engineers, but without the hype", Pragmatic Summit fireside chat, Willison's guest deep-dives in the newsletter), but **no joint book could be verified as of 2026-07**. Treat the Pragmatic Engineer AI series itself as the "rolling book". No other 2026-published book on agentic/spec-driven engineering yet clears the bar of the four above.

## Official docs & guides

- **Claude Code docs** — https://code.claude.com/docs — especially **Best Practices** (https://code.claude.com/docs/en/best-practices): context-window management, @-file references, CLAUDE.md via /init, plan mode, permissions/auto mode/sandboxing, hooks, subagents, Skills. The docs index is exposed at /docs/llms.txt for feeding to agents. ~2–3 h for a full pass; re-skim quarterly since it changes fast.
- **Anthropic engineering blog** — https://www.anthropic.com/engineering — the must-read sequence (in reading order):
    - "Building effective agents" (2024-12) — workflows vs agents; the canonical patterns note.
    - "Claude Code: Best practices for agentic coding" (2025-04) — the original best-practices post; partially superseded by the docs page above but still the best statement of the philosophy.
    - "How we built our multi-agent research system" (2025-06) — orchestrator–worker multi-agent design, token economics.
    - "Writing effective tools for agents — with agents" (2025-09).
    - "Effective context engineering for AI agents" (2025-09) — the context-engineering canon.
    - "Equipping agents for the real world with Agent Skills" (2025-10).
    - "Effective harnesses for long-running agents" (2025-11).
    - "Demystifying evals for AI agents" (2026-01).
    - "Building a C compiler with a team of parallel Claudes" (2026-02) — the current high-water mark for parallel-agent practice.
    - Total: ~6–8 h for all; this is arguably the highest-density learning resource in the entire field.
- **OpenAI Codex docs + Cookbook** — https://developers.openai.com/codex and https://developers.openai.com/cookbook/topic/codex — AGENTS.md guide (https://developers.openai.com/codex/guides/agents-md, including AGENTS.override.md and discovery order), Codex skills, Agents SDK integration, and the **Codex prompting guides** in the Cookbook. ~2–3 h. Worth reading even as a Claude Code user for the cross-vendor view of the same problems.
- **Model prompting guides** — OpenAI Cookbook **GPT-5 / 5.1 / 5.2 prompting guides** (https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide and successors) and Anthropic's **Claude prompting/platform docs** (https://platform.claude.com/docs, including agent-skills authoring best practices). These are where "prompting" knowledge now actually lives — agentic eagerness control, tool preambles, instruction adherence. ~1–2 h each.
- **Google agent whitepapers (Kaggle)** — https://www.kaggle.com/whitepaper-agents and https://www.kaggle.com/whitepaper-agent-companion — agent architectures, agent ops, evaluation, multi-agent; the 2025 "Introduction to Agents" edition is 42 pp. Good third-vendor triangulation. ~2–3 h.
- **AGENTS.md spec** — https://agentsmd.net/ (community) and the OpenAI guide above — the emerging cross-tool convention for repo-level agent instructions.

## Blogs & newsletters

Ordered roughly by value-per-week for this audience.

- **Simon Willison** — https://simonwillison.net/ (+ newsletter https://simonw.substack.com/) — the field's de facto journal of record. Key long-form entries to read as a mini-course: "Here's how I use LLMs to help me write code" (2025-03), "Not all AI-assisted programming is vibe coding" (2025-03), "Vibe engineering" (2025-10), "Agentic Engineering Patterns" (2026). High volume (near-daily); skim the newsletter weekly instead if time-boxed.
- **The Pragmatic Engineer (Gergely Orosz)** — https://newsletter.pragmaticengineer.com/t/ai — the engineering-org perspective: "Software engineering with LLMs in 2025: reality check", "AI Engineering in the real world", the Chip Huyen and Simon Willison collaborations. Best source on how *teams* (not individuals) adopt agents. Weekly; paid tier worth it.
- **Latent.Space (swyx & Alessio)** — https://www.latent.space/ — newsletter + podcast of record for the AI-engineer persona; ran the Software 3.0/Karpathy writeup (https://www.latent.space/p/s3) and the Claude Code episode. Also organizes the AI Engineer conferences.
- **steipete.me (Peter Steinberger)** — https://steipete.me/ — the most-cited individual practitioner voice of late 2025: "Just Talk To It — the no-bs Way of Agentic Engineering" (2025-10), "Essential Reading for Agentic Engineers" (2025-08, itself a curated reading list). Creator of OpenClaw; joined OpenAI in Feb 2026 (posting frequency has dropped since — read the archive).
- **Armin Ronacher (lucumr)** — https://lucumr.pocoo.org/ — Flask creator; "Agentic Coding: The Future of Software Development with Agents" (2025), "The Coming Loop" (2026-06) on task queues/orchestration/subagents. The best writer on the *feel* and mechanics of day-to-day agentic work.
- **Drew Breunig** — https://www.dbreunig.com/ — the context-failure canon: "How Long Contexts Fail" (2025-06, poisoning/distraction/confusion/clash), "How to Fix Your Context" (2025-06), "Why 'Context Engineering' Matters" (2025-07). Three posts, ~1 h total, mandatory.
- **Addy Osmani** — https://addyosmani.com/blog/ and https://addyo.substack.com/ — "Agentic Engineering" and steady practical essays bridging IC practice and eng leadership; companion site to his book at https://beyond.addy.ie/.
- **ghuntley.com (Geoffrey Huntley)** — https://ghuntley.com/ — the maximalist frontier: "Ralph Wiggum as a software engineer" (the loop-an-agent-overnight technique later formalized as "the Ralph loop"), building the CURSED language ~fully via agents, /specs + /stdlib patterns. Read to calibrate what's *possible*; apply with judgment.
- **Every (Dan Shipper) — "Source Code" / Chain of Thought** — https://every.to/source-code — "Compound Engineering: How Every Codes With Agents" (Kieran Klaassen) and the AI & I podcast; the best window into an AI-native company where agents write ~100% of production code.
- **How Boris Uses Claude Code** — https://howborisusesclaudecode.com/ — Boris Cherny (Claude Code creator) published his full personal workflow in Jan 2026: ~100-line CLAUDE.md, 5 parallel worktree sessions, plan mode by default, lessons files. A single-page site; 30 min, very high signal.
- **ByteByteGo** — https://bytebytego.com/ — system-design newsletter with occasional agent-architecture explainers. Fine for diagrams/refreshers; *not* a primary agentic-engineering source — deprioritize.

## Talks & podcasts

- **Andrej Karpathy — "Software Is Changing (Again)" (Software 3.0)** — YC AI Startup School, 2025-06-17 — https://www.ycombinator.com/library/MW-andrej-karpathy-software-is-changing-again (annotated transcript: https://www.latent.space/p/s3). Software 1.0/2.0/3.0, LLMs as utilities/fabs/OS, "decade of agents", partial autonomy and autonomy sliders. Still the best 40-minute conceptual frame for the whole field.
- **Sean Grove (OpenAI) — "The New Code"** — AI Engineer World's Fair 2025, ~22 min — YouTube id 8rABwKRsec4 (summary: https://www.darekm101.com/articles/the-new-code-sean-grove-openai). Specifications as the fundamental unit of programming; code is 10–20% of the value, structured communication the rest; OpenAI Model Spec as a worked example. The founding talk of spec-driven development.
- **Boris Cherny & Cat Wu on Claude Code** — Latent Space, 2025-05 — https://www.latent.space/p/claude-code — design philosophy ("do the simple thing first"), memory via markdown, product history. Pair with the Every podcast "How to Use Claude Code Like the People Who Built It" (https://every.to/podcast/how-to-use-claude-code-like-the-people-who-built-it) and howborisusesclaudecode.com.
- **Simon Willison — "Engineering practices that make coding agents work"** — The Pragmatic Summit, 2026 — https://www.youtube.com/watch?v=owmJyKVu5f8 (companion fireside chat: https://simonw.substack.com/p/fireside-chat-about-agentic-engineering). The distilled practitioner playbook from the field's most careful observer.
- **AI Engineer World's Fair 2026** (San Francisco, 2026-06-29–07-02) — https://www.ai.engineer/worldsfair/2026 — theme: **harness engineering**; 300+ speakers, 29 tracks; day-one workshops assumed agent capability and focused on reliability, evals, quality gates (Arize, Qodo, Atlassian sessions). Talks land on the AI Engineer YouTube channel — watching the agents/harness-track uploads is the fastest way to sample the 2026 frontier. (Recordings were still being published at research time.)
- **Latent Space podcast** — https://www.latent.space/podcast — ongoing; notable 2026 episodes include Databricks' Omnigent meta-harness (Matei Zaharia/Reynold Xin) and "Claude Code for Finance" (SemiAnalysis). Subscribe rather than binge.
- **The Pragmatic Engineer Podcast** — episode #1 with Simon Willison ("AI tools for software engineers, but without the hype", https://newsletter.pragmaticengineer.com/p/ai-tools-for-software-engineers-simon-willison) remains a great calibration listen.
- **Thorsten Ball — Changelog #648 "Agent, take the wheel"** — https://changelog.com/podcast/648 — companion to "How to Build an Agent".

## Papers

For depth, a deliberately short list; read surveys for maps and the key papers for mechanism.

- **A Survey of Context Engineering for Large Language Models** — Mei et al., arXiv:2507.13334 (2025) — https://arxiv.org/abs/2507.13334 — 1,400+ papers systematized: retrieval/generation, processing, management; RAG, memory, tool-integrated reasoning, multi-agent. The reference taxonomy for context engineering. Companion repo: https://github.com/Meirtz/Awesome-Context-Engineering. (Skim: ~2 h.)
- **Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity** — Becker, Rush, Barnes, Rein (METR), arXiv:2507.09089 — https://arxiv.org/abs/2507.09089 — the famous RCT: developers *believed* +20%, measured −19% on mature repos they knew deeply. Essential epistemic calibration; note METR's 2026 follow-up redesign (https://metr.org/blog/2026-02-24-uplift-update/). (~1 h.)
- **SWE-bench: Can Language Models Resolve Real-World GitHub Issues?** — Jimenez et al., arXiv:2310.06770 (ICLR 2024) — the benchmark that defines coding-agent evaluation; know it to read every capability claim critically. [Well-established; arXiv ID from prior knowledge.]
- **SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering** — Yang et al., arXiv:2405.15793 (NeurIPS 2024) — introduced the "agent-computer interface" idea: harness design (not model quality alone) drives agent performance. The intellectual ancestor of harness engineering. [Well-established; arXiv ID from prior knowledge.]
- **ReAct: Synergizing Reasoning and Acting in Language Models** — Yao et al., arXiv:2210.03629 (ICLR 2023) — the reason-act-observe loop underlying every coding agent. Read once for lineage. [Well-established; arXiv ID from prior knowledge.]
- 2025–2026 surveys of the agentic-coding literature (pick one):
    - **A Survey of Vibe Coding with Large Language Models** — arXiv:2510.12399 (2025) — https://arxiv.org/pdf/2510.12399.
    - **A Comprehensive Survey on Benchmarks and Solutions in Software Engineering of LLM-Empowered Agentic Systems** — arXiv:2510.09721 (2025) — https://arxiv.org/pdf/2510.09721.
    - **From Question Answering to Task Completion: A Survey on Agent System and Harness Design** — arXiv:2606.20683 (2026) — https://arxiv.org/pdf/2606.20683 — the first survey to treat harness design as its own subject; closest to the research agenda of this report set. (Verified to exist via search listing; contents only skimmed.)
    - Paper-tracking list: https://github.com/archersama/awesome-agentic-coding-papers.

## Lists & communities

- **awesome-claude-code** — https://github.com/hesreallyhim/awesome-claude-code — the canonical curated list of Claude Code skills, hooks, slash-commands, orchestrators, plugins. Best used as a pattern catalog, not something to install wholesale. (A separate jqueryscript list of the same name also exists; hesreallyhim's is the established one.)
- **awesome-agentic-engineering-resources** — https://github.com/EthicalML/awesome-agentic-engineering-resources — cross-tool curation (Willison, Ronacher, DHH, Anthropic posts); surfaced repeatedly in searches as the neutral meta-list.
- **awesome-harness-engineering** — multiple young repos compete for the name: https://github.com/walkinglabs/awesome-harness-engineering and https://github.com/ai-boost/awesome-harness-engineering (patterns, evals, memory, MCP, permissions, observability); also https://github.com/Picrew/awesome-agent-harness (implementation-first). None is dominant yet — skim all three once, star whichever keeps up.
- **Reddit** — **r/ClaudeCode** (~4,200+ weekly contributors, the most active agentic-coding subreddit; production war stories, cost analyses, multi-agent tmux pipelines) and **r/ChatGPTCoding** (despite the name, general AI-coding discussion; long-running and tool-agnostic). Useful for failure modes you won't find in official docs; heavy noise — sort by top/weekly.
- **Discord** — the Anthropic "Claude Developers" Discord and the Latent.Space Discord are the commonly referenced hangouts. [Membership/invite links not independently verified in this research pass.]
- **X/Twitter accounts** worth following (all verified as active voices in the sources above): @simonw, @karpathy, @swyx, @mitsuhiko (Armin Ronacher), @steipete, @GeoffreyHuntley, @dbreunig, @addyosmani, @GergelyOrosz, @bcherny (Boris Cherny), @AndrewYNg, @METR_Evals.

## Suggested learning path

For an experienced engineer with limited time. Total for the core path: roughly 15–20 focused hours plus ongoing practice.

1. **Start here (first week, ~6 h) — mental model + tool fluency**
    - Watch Karpathy's "Software Is Changing (Again)" (40 min) for the frame.
    - Read Thorsten Ball's "How to Build an Agent" and ideally re-implement it in your language (1–2 h). After this, no coding agent is magic.
    - Read the Claude Code Best Practices docs page + "How Boris Uses Claude Code" (1.5 h), then immediately apply on a real repo: write a CLAUDE.md, use plan mode, run a subagent.
    - Read Drew Breunig's three context posts (1 h) — the vocabulary for every failure you'll hit.
2. **Go deeper (weeks 2–4, ~10 h) — the canon + a second perspective**
    - Work through the Anthropic engineering must-read sequence, especially "Building effective agents", "Effective context engineering", "Effective harnesses for long-running agents", "Demystifying evals" (6–8 h total, spread out).
    - Take **Claude Code in Action** (Anthropic Academy) or the DeepLearning.AI Claude Code course — one, not both (~3 h).
    - Read Willison's "Vibe engineering" + Steinberger's "Just Talk To It" + Ronacher's agentic-coding essays (~2 h) to triangulate practitioner styles; watch Sean Grove's "The New Code" (22 min) for the spec-driven lens.
    - Skim the OpenAI Codex docs/AGENTS.md guide and run Codex on the same repo for contrast (~2 h).
    - Optional depth: METR RCT paper (calibration), context-engineering survey (taxonomy), one Osmani or Kim/Yegge book as commute reading.
3. **Stay current (ongoing, ~1–2 h/week)**
    - Subscribe: Simon Willison's newsletter (weekly skim), The Pragmatic Engineer (AI posts), Latent.Space, plus RSS on lucumr.pocoo.org, dbreunig.com, steipete.me, and the Anthropic engineering blog.
    - Follow the X list above; check r/ClaudeCode top-weekly occasionally for field failure reports.
    - Twice a year: watch the agents/harness-track talks from the latest AI Engineer conference (World's Fair mid-year, Code/Summit editions otherwise) — the single most efficient "state of the field" refresh.

## Sources

- https://missing.csail.mit.edu/2026/agentic-coding/ and https://missing.csail.mit.edu/2026/ (fetched)
- https://anthropic.skilljar.com/ (fetched) — course catalog incl. Claude Code in Action, Agent Skills, Subagents, MCP courses
- https://www.anthropic.com/engineering (fetched) — post index with dates
- https://www.deeplearning.ai/courses/claude-code-a-highly-agentic-coding-assistant and https://www.deeplearning.ai/courses/agentic-ai
- https://huggingface.co/learn/agents-course/unit0/introduction and https://github.com/huggingface/agents-course
- https://frontendmasters.com/courses/claude-code/ ; https://frontendmasters.com/courses/pro-ai/ ; https://frontendmasters.com/workshops/advanced-claude-code/
- https://www.boot.dev/courses/build-ai-agent-python
- https://www.kaggle.com/whitepaper-agents ; https://www.kaggle.com/whitepaper-agent-companion ; https://blog.google/innovation-and-ai/technology/developers-tools/ai-agents-intensive-recap/
- https://www.oreilly.com/library/view/beyond-vibe-coding/9798341634749/ ; https://beyond.addy.ie/ ; https://simonwillison.net/2025/Sep/4/beyond-vibe-coding/
- https://itrevolution.com/product/vibe-coding-book/ ; https://www.theregister.com/2025/10/21/book_review_vibe_coding/ ; https://simonwillison.net/2025/May/1/not-vibe-coding/
- https://www.oreilly.com/library/view/ai-engineering/9781098166298/ ; https://github.com/chiphuyen/aie-book
- https://ampcode.com/notes/how-to-build-an-agent ; https://changelog.com/podcast/648
- https://code.claude.com/docs/en/best-practices
- https://developers.openai.com/codex/guides/agents-md ; https://developers.openai.com/cookbook/topic/codex ; https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide (and 5.1/5.2 successors)
- https://simonwillison.net/2025/Mar/11/using-llms-for-code/ ; https://simonw.substack.com/p/vibe-engineering ; https://simonw.substack.com/p/agentic-engineering-patterns ; https://simonw.substack.com/p/fireside-chat-about-agentic-engineering
- https://newsletter.pragmaticengineer.com/t/ai ; https://newsletter.pragmaticengineer.com/p/ai-tools-for-software-engineers-simon-willison ; https://newsletter.pragmaticengineer.com/p/software-engineering-with-llms-in-2025
- https://www.latent.space/p/s3 ; https://www.latent.space/p/claude-code ; https://www.latent.space/podcast
- https://steipete.me/posts/just-talk-to-it ; https://steipete.me/posts/2025/essential-reading-august-2025
- https://lucumr.pocoo.org/2026/6/23/the-coming-loop/
- https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html ; https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html ; https://www.dbreunig.com/2025/07/24/why-the-term-context-engineering-matters.html
- https://ghuntley.com/ralph/ ; https://www.humanlayer.dev/blog/brief-history-of-ralph
- https://every.to/source-code/compound-engineering-how-every-codes-with-agents-af3a1bae-cf9b-458e-8048-c6b4ba860e62 ; https://every.to/podcast/how-to-use-claude-code-like-the-people-who-built-it
- https://howborisusesclaudecode.com/
- https://www.ycombinator.com/library/MW-andrej-karpathy-software-is-changing-again
- https://www.classcentral.com/course/youtube-the-new-code-sean-grove-openai-467279 ; https://www.darekm101.com/articles/the-new-code-sean-grove-openai
- https://www.ai.engineer/worldsfair/2026 ; https://www.arcade.dev/blog/ai-engineer-worlds-fair-2026-running-diary/
- https://www.youtube.com/watch?v=owmJyKVu5f8 (Willison, Pragmatic Summit)
- https://arxiv.org/abs/2507.13334 ; https://arxiv.org/abs/2507.09089 ; https://metr.org/blog/2026-02-24-uplift-update/ ; https://arxiv.org/pdf/2510.12399 ; https://arxiv.org/pdf/2510.09721 ; https://arxiv.org/pdf/2606.20683 ; https://github.com/archersama/awesome-agentic-coding-papers ; https://github.com/Meirtz/Awesome-Context-Engineering
- https://github.com/hesreallyhim/awesome-claude-code ; https://github.com/EthicalML/awesome-agentic-engineering-resources ; https://github.com/walkinglabs/awesome-harness-engineering ; https://github.com/ai-boost/awesome-harness-engineering ; https://github.com/Picrew/awesome-agent-harness
- https://www.aitooldiscovery.com/guides/claude-code-reddit (r/ClaudeCode activity data)
