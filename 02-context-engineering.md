# Context Engineering for AI Agents — State of the Art (as of 2026-07)

Research date: 2026-07-03. Sources weighted toward 2025–2026 primary material (Anthropic engineering blog, Manus, Drew Breunig, Chroma Research, LangChain, arXiv).

## Overview

**Definition.** Context engineering is the discipline of curating and maintaining the optimal set of tokens an LLM sees at inference time — not just the prompt, but *everything* in the context window: system prompt, tool definitions, retrieved documents, message history, tool results, memory, and runtime state. The canonical one-liner is Andrej Karpathy's (June 2025): "Context engineering is the delicate art and science of filling the context window with just the right information for the next step" ([X post](https://x.com/karpathy/status/1937902205765607626)). Shopify CEO Tobi Lütke framed it days earlier as "the art of providing all the context for the task to be plausibly solvable by the LLM." Karpathy's accompanying analogy — the LLM as a CPU and the context window as RAM — remains the field's dominant mental model.

**vs. prompt engineering.** Anthropic's [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Sept 2025) frames context engineering as "the natural progression of prompt engineering": prompt engineering optimizes a static instruction string for a single turn; context engineering manages the *evolving* state of an agent across many turns — "the art and science of curating what will go into the limited context window from that constantly evolving universe of possible information." Cognition put it more bluntly: "context engineering is effectively the #1 job of engineers building AI agents" ([Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents)).

**vs. RAG.** RAG is one *input mechanism* into the context; context engineering is the superset practice of deciding what the full context contains — retrieval, plus history management, tool loadout, memory, compaction, and layout/ordering. For coding agents specifically, the field has shifted away from embedding-index RAG toward *agentic search* (grep/glob/file navigation), treating retrieval as something the agent does just-in-time rather than something a pipeline does up-front (see Techniques below).

**Academic formalization.** The 165-page survey [A Survey of Context Engineering for Large Language Models](https://arxiv.org/abs/2507.13334) (Mei et al., July 2025, ~1,400 papers) formalized the field with a taxonomy of foundational components (context retrieval/generation, context processing, context management) composed into systems (RAG, memory systems, tool-integrated reasoning, multi-agent systems). It also identified a "comprehension–generation gap": models understand complex contexts far better than they generate long-form, coherent outputs from them.

**The unifying frame.** Two compatible framings dominate practice:

- Anthropic: context is a **finite attention budget** — "find the smallest set of high-signal tokens that maximize the likelihood of your desired outcome."
- LangChain ([Context Engineering for Agents](https://www.langchain.com/blog/context-engineering-for-agents), Lance Martin): four strategy families — **write** (persist outside the window), **select** (pull the right things in), **compress** (summarize/trim), **isolate** (split across agents/sandboxes/state).

## Failure modes

### Drew Breunig's taxonomy (June 2025, still the standard vocabulary)

From [How Long Contexts Fail](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html):

- **Context poisoning** — a hallucination or error enters the context and gets repeatedly referenced. Evidence: DeepMind's Gemini 2.5 Pokémon report, where hallucinated game state "poisoned" the goals section and the agent "became fixated on achieving impossible or irrelevant goals"; misinformation "can often take a very long time to undo."
- **Context distraction** — the context grows so long the model over-focuses on it, repeating past actions instead of reasoning from training. Evidence: the Gemini Pokémon agent degraded past ~100k tokens; a Databricks study found correctness for Llama 3.1 405B began falling around ~32k tokens (the "distraction ceiling"), earlier for smaller models.
- **Context confusion** — superfluous content (especially excess tool definitions) degrades output. Evidence: a quantized Llama 3.1 8B failed the GeoEngine benchmark with all 46 tools but succeeded with 19; the Berkeley Function-Calling Leaderboard shows every model performs worse with more than one tool.
- **Context clash** — accumulated information/tools conflict with earlier context. Evidence: the Microsoft/Salesforce sharded-conversation study ("LLMs Get Lost in Multi-Turn Conversation"): converting single-shot benchmarks into multi-turn versions dropped o3 from 98.1 to 64.1, average −39% across models; models "make assumptions in early turns and prematurely attempt final solutions, on which they overly rely."

### Context rot (Chroma Research, July 2025)

[Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://research.trychroma.com/context-rot) (Hong, Troynikov, Huber) tested 18 frontier models (GPT-4.1, Claude 4, Gemini 2.5, Qwen3, etc.) holding task complexity constant while varying only input length. Findings:

- Performance degrades with input length **even on trivially simple tasks**; models "do not use their context uniformly."
- Degradation accelerates when needle–question **semantic similarity is low** (i.e., real-world retrieval, not string matching — e.g., inferring "has been to Helsinki" from "lives next to the Kiasma museum").
- Even a **single distractor** reduces accuracy; multiple distractors compound; impact is non-uniform across models.
- Counterintuitively, models did *better* on shuffled haystacks than logically coherent ones — structure itself influences attention.
- On LongMemEval, a focused ~300-token prompt strongly outperformed the same question inside the full ~113k-token conversation.

This is the empirical backbone for the whole discipline: long context windows do not confer uniform long-context *capability*. It generalizes the earlier "lost in the middle" result (Liu et al. 2023, [arXiv:2307.03172](https://arxiv.org/abs/2307.03172) — accuracy is U-shaped in the position of relevant information) and NIAH-style critiques such as NoLiMa (2025). Anthropic's mechanistic explanation: attention creates n² pairwise relationships, training data underrepresents very long sequences, so models have "fewer specialized parameters" for context-wide dependencies — a gradient of degradation, not a cliff.

### 2026 evidence updates

Per the roundup [Context Engineering Research: Papers & Benchmarks (2026)](https://www.iwoszapar.com/p/context-engineering-research-2026), the 2026 literature moved from anecdote to measurement, and largely confirms the "curate, don't stuff" doctrine:

- **Evaluating AGENTS.md** (Gloaguen et al., arXiv:2602.11988): **auto-generated** repo context files *reduced* coding-agent success by ~3% and raised inference cost by 20%+; **human-written** files improved success ~4%. (A partial contradiction: Lulla et al., arXiv:2601.20404, found context files cut median runtime ~29% and output tokens ~17%.)
- **ContextBench** (arXiv:2602.05892, 1,136 tasks / 66 repos): agents systematically **over-retrieve** — favoring recall over precision; progressive disclosure works better.
- **SWE Context Bench** (arXiv:2602.08316): correctly *scoped* context improves both accuracy and cost; unfiltered context gives limited or negative benefit.
- **LOCA-bench** (arXiv:2602.07962): simple **observation masking** (hiding stale tool outputs) improved performance 2.6% while cutting cost 52%.
- **Agentic Context Engineering (ACE)** (Zhang et al., arXiv:2510.04618, ICLR 2026): contexts that **evolve from the agent's own execution feedback** beat static context files (+10.6% coding, +8.6% financial reasoning) — "dynamic context produces compounding gains; static files produce marginal gains."

## Techniques

### System prompts: the "right altitude"

Source: [Anthropic, Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).

- Calibrate between two failure modes: **brittle hardcoded if-else logic** vs. **vague high-level guidance** that falsely assumes shared context. Aim for prompts "specific enough to guide behavior effectively, yet flexible enough to provide strong heuristics."
- Organize into distinct sections (background, instructions, tool guidance, output format) using Markdown headers or XML tags.
- Start minimal; add instructions only in response to observed failure modes. Target "the minimal set of high-signal tokens."
- Prefer a few diverse, canonical **examples** over exhaustive edge-case rules — "examples are the 'pictures' worth a thousand words."

### Tool design and tool loadout

- Anthropic's [Writing effective tools for agents — with agents](https://www.anthropic.com/engineering/writing-tools-for-agents): build high-leverage tools (not thin API wrappers), give them distinct unambiguous names, return human-readable meaningful context rather than raw IDs, keep outputs token-efficient. Rule of thumb: "if a human engineer can't definitively say which tool applies, an agent can't either." Use agents themselves to iterate on tools against eval transcripts.
- **Tool loadout** (Breunig, [How to Fix Your Context](https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html)): select only the tools needed for the task. Evidence: DeepSeek-v3 degrades above ~30 tools; the "Less is More" paper showed dynamic tool selection improved accuracy 44%.
- **Mask, don't remove** ([Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)): dynamically adding/removing tool definitions mid-episode breaks KV-cache and confuses the model about past tool calls. Instead keep definitions stable and **mask logits** via constrained decoding (auto/required/specified function-calling modes); use name prefixes (`browser_*`, `shell_*`) for group-level constraints.
- **Code execution instead of direct tool calls** ([Anthropic, Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp), Nov 2025): present MCP servers as code APIs; the agent writes code, intermediate data stays in the sandbox, only logged results enter context. Measured ~77–79% token reduction vs. loading all tool definitions up front.
- **Agent Skills / progressive disclosure** ([Anthropic, Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)): package expertise as folders whose metadata loads first and whose full content (SKILL.md, scripts, references) loads only when relevant — "like a well-organized manual: table of contents, then chapters, then appendix."

### Retrieval: just-in-time vs. pre-loaded

Source: Anthropic, Effective context engineering.

- **Just-in-time**: keep lightweight identifiers (file paths, queries, URLs) in context and load content at runtime via tools, mirroring how humans use external organization (bookmarks, file systems) instead of memorizing corpora. Metadata (naming conventions, folder hierarchy, timestamps) itself carries signal. Enables progressive disclosure and self-managed context.
- **Trade-off**: runtime exploration is slower than pre-computed retrieval, and agents can chase dead-ends — so production agents use **hybrid** strategies. Claude Code is the canonical example: CLAUDE.md is pre-loaded up front, while grep/glob provide just-in-time navigation, "bypassing the issues of stale indexing and complex syntax trees." This is why most 2025–2026 coding agents dropped embedding indexes in favor of agentic search.
- Classic RAG still matters where corpora are huge and latency-sensitive; Breunig's framing: don't treat the context "like a junk drawer" just because windows got big.

### Compaction, pruning, summarization

- **Compaction** (Anthropic): when nearing the limit, summarize the trajectory and reinitialize with the summary. The art is what to keep — "overly aggressive compaction can result in the loss of subtle but critical context." Tune for recall first, then precision. Claude Code's auto-compact is the production example.
- **Lightest-touch first**: clearing/truncating old **tool results** is "one of the safest, lightest touch forms of compaction" (Anthropic); LOCA-bench's observation-masking result (−52% cost) confirms it.
- **Platform support**: Anthropic's [context editing](https://www.anthropic.com/news/context-management) (Sept 2025) automatically clears stale tool calls/results server-side; with the memory tool it improved agentic search 39% over baseline (context editing alone: 29%) and cut token consumption 84% in 100-turn evals.
- **Context pruning** (Breunig): learned pruners like Provence trimmed a Wikipedia article 95% while preserving answer-relevant content.

### Offloading to the filesystem and structured note-taking

- **Filesystem as context** (Manus): treat the file system as "unlimited in size, persistent by nature, and directly operable by the agent." Compress *restorably*: drop a web page's content but keep its URL; drop a document body but keep its path.
- **Recitation** (Manus): the agent continuously rewrites a `todo.md`, reciting the global plan into the *end* of context — pushing goals into the model's recent attention span to fight lost-in-the-middle and goal drift across ~50-tool-call tasks. No architecture change needed.
- **Structured note-taking** (Anthropic): agents write NOTES.md-style files persisted outside the window and retrieve them later — Claude playing Pokémon kept "precise tallies across thousands of game steps" this way.
- **Progress files for long-running agents** ([Anthropic, Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), Nov 2025): an initializer agent sets up `init.sh`, a `claude-progress.txt` log, and an initial git commit; each fresh session reads the progress file, checks the feature list (kept in JSON because "the model is less likely to inappropriately change or overwrite JSON files compared to Markdown"), runs a smoke test, then does *one* incremental feature. Git history with descriptive commits acts as recoverable long-term memory.

### Context isolation: sub-agents

- **Context quarantine** (Breunig) / **isolate** (LangChain): give subtasks their own clean windows. Anthropic's [multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system): sub-agents each burn tens of thousands of tokens exploring but return only 1–2k-token condensed summaries to the orchestrator; multi-agent Claude Opus 4 beat single-agent by 90.2% on internal research evals.
- **The counterpoint** (Cognition, [Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents)): parallel sub-agents make conflicting implicit decisions because context isn't shared; principles — share full context/traces, and remember "actions carry implicit decisions." By mid-2026 Walden Yan's refinement: multi-agent setups work "when writes stay single-threaded and the additional agents contribute intelligence rather than actions" ([X, 2026](https://x.com/walden_yan/status/2047054554433462360)). Practical synthesis: isolation suits **read-heavy, parallelizable** work (research, search, review); single-threaded context suits **write-heavy** work (editing one codebase).

### Caching-aware context design

Source: [Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) — "KV-cache hit rate is the single most important metric for a production agent" (agent loops have ~100:1 input:output token ratios; cached input on Claude Sonnet cost $0.30/MTok vs $3/MTok uncached).

- Keep the **prompt prefix stable** — a single-token change (e.g., a timestamp with seconds) invalidates the cache from that point on.
- Make context **append-only**; never edit past actions/observations; ensure deterministic serialization (stable JSON key order).
- Insert **explicit cache breakpoints** where the framework requires them.
- This is why "mask, don't remove" and append-only history beat context-rewriting schemes on cost even when token counts look worse.

### Two more Manus lessons

- **Keep the wrong stuff in**: leave failed actions and stack traces in context so the model "implicitly updates its internal beliefs" and stops repeating mistakes — "error recovery is one of the clearest indicators of true agentic behavior."
- **Don't get few-shotted**: in repetitive agent loops, uniform past action patterns become a rut the model mimics even when suboptimal; inject controlled variation in serialization/phrasing/ordering.

## Memory

- **Lineage.** MemGPT (2023) introduced OS-style virtual memory for LLMs (main context vs. external storage, self-managed via tools); it evolved into **Letta**, whose "memory omni-tool" lets Sonnet 4.5-class models create/delete/edit memory blocks on the fly ([Letta blog](https://www.letta.com/blog/introducing-sonnet-4-5-and-the-memory-omni-tool-in-letta/)); Letta Code (a memory-first coding agent) topped Terminal-Bench among model-agnostic OSS agents in 2026.
- **Platform memory (Anthropic).** The [memory tool](https://www.anthropic.com/news/context-management) (public beta, Sept 2025) gives agents a file-based memory directory persisted outside the context window, client-side, enabling knowledge bases across sessions; combined with context editing it drove the 39%/84% improvements above. claude.ai and Claude Code also gained product-level memory across 2025–2026.
- **Platform memory (OpenAI).** ChatGPT memory moved from explicit "remember this" (hot-path) to **Dreaming V3** (June 4, 2026): an asynchronous background process that synthesizes and *revises* memories across conversations ([OpenAI](https://openai.com/index/chatgpt-memory-dreaming/)); reported factual recall rose 41.5% (2024) → 67.9% (2025) → 82.8%.
- **Framework/infra landscape 2026**: LangMem (LangGraph-native), Letta (OS-style explicit memory), Mem0 (managed service; OpenMemory as local MCP memory server), Zep (temporal knowledge graphs); Cloudflare launched a managed Agent Memory service (Apr 2026). Memory increasingly ships as an MCP server shared across Claude/Cursor/ChatGPT.
- **Research**: A-MEM (NeurIPS 2025, arXiv:2502.12110) applied Zettelkasten-style dynamically linked notes; a 47-author memory survey (arXiv:2512.13564) argues the old episodic/semantic/procedural taxonomy is insufficient for agents.
- **Practical pattern for coding agents**: the humble file remains the winner — CLAUDE.md/AGENTS.md for stable instructions (human-written, per the Gloaguen result), NOTES.md / progress files / git history for task state. Sophisticated vector-memory adds value mainly for cross-session personalization, not within-task state.

## 2026 state & trends

- **"Just let the model see everything" lost.** When 1M-token windows became common (Sonnet 5 / Gemini), teams tried stuffing everything in; measurable context rot persisted (Chroma-style degradation typically observable from ~300–400k tokens in 1M-window models, much earlier for hard tasks). The 2026 consensus: bigger windows raise the ceiling but don't remove the need for curation — "context budgets" are discussed the way latency budgets are.
- **Models absorbed part of the job.** Claude 4.5+/Opus 4.5 have **context awareness** (the model is told its remaining token budget after each tool call) and built-in **compaction**; the API does server-side context editing; models are explicitly trained on multi-window workflows ([What's new in Claude 4.5](https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-5), [Opus 4.5 announcement](https://www.anthropic.com/news/claude-opus-4-5)). Anthropic's stated direction: "smarter models require less prescriptive engineering, allowing agents to operate with more autonomy." The practitioner's role shifted up a level: from hand-packing tokens to designing the harness (tools, memory, file conventions, sub-agent topology) within which the model self-manages.
- **Context minimalism is the counter-movement with evidence.** Auto-generated context files hurt (Gloaguen 2026); agents over-retrieve (ContextBench); aggressive scoping wins (SWE Context Bench); simple observation masking halves cost (LOCA-bench). The field's Bitter-Lesson-compatible synthesis (e.g., Prime Intellect's [Recursive Language Models](https://www.primeintellect.ai/blog/rlm) line of work): scale *mechanisms that let models manage context themselves* (recursive calls over stored context, sub-agents, code execution) rather than scaling hand-curated static context.
- **From static to self-evolving context.** ACE (ICLR 2026) and the dynamic-context results suggest the next phase: contexts (playbooks, skills, memory) that the agent updates from its own execution feedback, rather than fixed documents. Agent Skills and memory tools are productized steps in this direction.
- **Multi-agent détente.** The 2025 Cognition-vs-Anthropic debate resolved into a design rule rather than a war: isolate context for parallel *reads*, keep a single writer for *writes*.
- **Terminology stabilized.** "Prompt engineering" now denotes the narrow craft; "context engineering" is the umbrella; "harness engineering" is emerging for the surrounding system (tools + memory + verification + lifecycle), per Anthropic's long-running-agents post and 2026 arXiv work on terminal coding agents (e.g., arXiv:2603.05344).

## Key takeaways

1. Context is a finite attention budget, not free storage: performance degrades with length even on easy tasks, so treat every token as having a cost (Chroma; Anthropic).
2. Know the four failure modes — poisoning, distraction, confusion, clash — and match the remedy: validation/quarantine for poisoning, compaction for distraction, tool loadout/RAG for confusion, pruning/offloading for clash (Breunig).
3. Default playbook for coding agents: right-altitude minimal system prompt + few canonical examples; small distinct tool set; just-in-time agentic search over pre-indexing; append-only cache-stable history; clear stale tool results first; offload state to files (todo/progress/git); recite the plan at the end of context; sub-agents that return summaries for read-heavy work.
4. Design for the KV-cache: stable prefixes, append-only context, mask-don't-remove — it is the dominant cost/latency lever in production (Manus).
5. Memory that ships is mostly files and tool-managed memory directories (Anthropic memory tool, Letta memory blocks, ChatGPT Dreaming); human-written context files help, auto-generated ones measurably hurt.
6. Trend line: models are taking over token-level context management (context awareness, native compaction); durable human leverage is moving to harness design and self-evolving context — curation, not accumulation, still wins in 2026.

## Sources

- Anthropic — Effective context engineering for AI agents (2025-09): https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Manus (Yichao "Peak" Ji) — Context Engineering for AI Agents: Lessons from Building Manus (2025-07): https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
- Drew Breunig — How Long Contexts Fail (2025-06-22): https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html
- Drew Breunig — How to Fix Your Context (2025-06-26): https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html
- Chroma Research — Context Rot (2025-07): https://research.trychroma.com/context-rot (repro kit: https://github.com/chroma-core/context-rot)
- LangChain — Context Engineering for Agents: https://www.langchain.com/blog/context-engineering-for-agents
- Karpathy on context engineering (2025-06): https://x.com/karpathy/status/1937902205765607626
- Mei et al. — A Survey of Context Engineering for LLMs (arXiv:2507.13334): https://arxiv.org/abs/2507.13334
- Liu et al. — Lost in the Middle (arXiv:2307.03172): https://arxiv.org/abs/2307.03172
- Cognition — Don't Build Multi-Agents: https://cognition.com/blog/dont-build-multi-agents; 2026 update: https://x.com/walden_yan/status/2047054554433462360
- Anthropic — How we built our multi-agent research system: https://www.anthropic.com/engineering/built-multi-agent-research-system
- Anthropic — Writing effective tools for agents: https://www.anthropic.com/engineering/writing-tools-for-agents
- Anthropic — Code execution with MCP (2025-11): https://www.anthropic.com/engineering/code-execution-with-mcp
- Anthropic — Equipping agents for the real world with Agent Skills (2025-10): https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- Anthropic — Effective harnesses for long-running agents (2025-11-26): https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- Anthropic — Managing context on the Claude Developer Platform (context editing + memory tool, 2025-09): https://www.anthropic.com/news/context-management
- Anthropic — What's new in Claude 4.5 (context awareness): https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-5; Claude Opus 4.5: https://www.anthropic.com/news/claude-opus-4-5
- Letta — Sonnet 4.5 and the Memory Omni-Tool: https://www.letta.com/blog/introducing-sonnet-4-5-and-the-memory-omni-tool-in-letta/
- OpenAI — Dreaming: Better memory for ChatGPT (2026-06-04): https://openai.com/index/chatgpt-memory-dreaming/
- Iwo Szapar — Context Engineering Research: Papers & Benchmarks (2026): https://www.iwoszapar.com/p/context-engineering-research-2026
    - Gloaguen et al., Evaluating AGENTS.md (arXiv:2602.11988); Lulla et al. (arXiv:2601.20404); ACE (arXiv:2510.04618, ICLR 2026); SWE Context Bench (arXiv:2602.08316); ContextBench (arXiv:2602.05892); LOCA-bench (arXiv:2602.07962); A-MEM (arXiv:2502.12110); memory survey (arXiv:2512.13564)
- Prime Intellect — Recursive Language Models: the paradigm of 2026: https://www.primeintellect.ai/blog/rlm
- Sourcegraph — Context Engineering: A Practical Guide (2026): https://sourcegraph.com/blog/context-engineering
- Mem0 — State of AI Agent Memory 2026: https://mem0.ai/blog/state-of-ai-agent-memory-2026
