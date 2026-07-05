# The Concept Landscape and Terminology Evolution of AI-Assisted Software Development

Research date: 2026-07-03. Sources weighted toward primary posts/talks from 2025–2026. This report maps the family of terms — prompt engineering, flow engineering, vibe coding, agentic coding/engineering, context engineering, spec-driven development, harness engineering, loop engineering, and siblings — their origins, canonical sources, relationships, and the state of consensus as of mid-2026.

## Overview

Between 2023 and 2026 the vocabulary of AI-assisted software development churned at a pace unusual even for the software industry: roughly one new "X engineering" term reached mainstream developer discourse every 6–12 months. The pattern behind the churn is consistent and, in hindsight, legible:

1. Model/agent capability jumps (ChatGPT → Claude 3.5/Cursor → Claude Code/Codex CLI → late-2025 long-horizon agents).
2. The bottleneck moves outward: from the wording of a single message (prompt), to everything in the model's input window (context), to the environment and tooling around the agent (harness), to the meta-system that decides what to prompt and when (loop).
3. A practitioner with reach (Karpathy, Lütke, Willison, Hashimoto, Steinberger, Cherny, Huntley, Osmani) names the new bottleneck, the name goes viral on X, and within weeks it acquires guides, SEO content farms, job-posting keywords, and backlash threads.

Two terms sit somewhat outside this "layer stack": **vibe coding** (a cultural word about *attitude/rigor*, not a layer — it became a dictionary word and then drifted derogatory) and **spec-driven development** (a *methodology* about the artifact of intent, orthogonal to the layers). **Agentic engineering** has emerged as the leading umbrella name for the whole professional discipline, now used by Karpathy, Simon Willison, IBM, and an ICSE 2026 workshop literally named "International Workshop on Agentic Engineering (AGENT 2026)".

## Term-by-term deep dive

### Prompt engineering (2020–2021 → declining as a standalone label)

- Definition: crafting the wording, structure, and examples of the text given to an LLM to elicit a desired output.
- Origin: the practice predates the name (Wallace et al. 2019, Shin et al. 2020); the term crystallized around 2020–2021, with Reynolds & McDonell's Feb 2021 paper "Prompt Programming for Large Language Models" among the earliest formal treatments; surveys such as [The Prompt Report](https://arxiv.org/pdf/2406.06608) trace the term to Radford et al. (2021) and Reynolds & McDonell (2021). It exploded into the mainstream with ChatGPT (Nov 2022) and peaked in 2023 as a supposed job category.
- Current status (mid-2026): the *skill* is fully absorbed into everything downstream; the *label* is widely treated as obsolete or as naming only the narrowest layer (single-message wording). "Prompt engineering is dead" is a recurring headline; more precisely, it was subsumed by context engineering in mid-2025 (see Karpathy's "+1 for context engineering over prompt engineering" below). Anthropic's context engineering post frames prompt engineering explicitly as a subset/predecessor.

### Flow engineering (Jan 2024 — the forgotten precursor)

- Definition: guiding a model through a multi-stage, test-driven, iterative *flow* (generate → test → reflect → repair) rather than a single well-crafted prompt.
- Origin: coined in the AlphaCodium paper by Tal Ridnik et al. at CodiumAI (now Qodo), ["Code Generation with AlphaCodium: From Prompt Engineering to Flow Engineering"](https://arxiv.org/abs/2401.08500) (Jan 2024), championed by CEO [Itamar Friedman](https://shomik.substack.com/p/ai-agent-flow-engineering-itamar), who reported spending "95% of time on flow engineering, 5% on prompt engineering". AlphaCodium lifted GPT-4 pass@5 on CodeContests from 19% to 44%.
- Current status: the term itself did not stick, but it is the clearest 2024 anticipation of what later split into agentic workflows, harness engineering, and loop engineering. Useful as evidence that the "prompt → system around the prompt" shift began a full year before the 2025 terms.

### Vibe coding (Feb 2025 — from praise to prototyping-only / mildly derogatory)

- Definition (original): Andrej Karpathy, [X post, Feb 2, 2025](https://x.com/karpathy/status/1886192184808149383): "There's a new kind of coding I call 'vibe coding', where you fully give in to the vibes, embrace exponentials, and forget that the code even exists… I just see stuff, say stuff, run stuff, and copy-paste stuff, and it mostly works." Explicitly framed as fine for "throwaway weekend projects".
- Trajectory:
    - Mar 2025: Simon Willison's ["Not all AI-assisted programming is vibe coding"](https://simonwillison.net/2025/Mar/19/vibe-coding/) tries to hold the strict definition (vibe coding = not reading the code) against semantic drift toward "any AI coding".
    - Mid–late 2025: drift + production incidents turn the word sour in professional contexts — "vibe slop", "Vibe Code Cleanup Specialist" jokes, the viral GitHub issue "Please Do Not Vibe Fuck Up This Software"; security data cited in the 2026 debate (e.g., [40–62% of AI-generated code with flaws, CVE spikes](https://vibecoding.app/blog/vibe-coding-debate)). Meanwhile Merriam-Webster picked "slop" as its 2025 word.
    - Nov 6, 2025: [Collins Dictionary names "vibe coding" Word of the Year 2025](https://www.collinsdictionary.com/us/woty) ([CNN coverage](https://www.cnn.com/2025/11/06/tech/vibe-coding-collins-word-year-scli-intl)) — peak mainstream penetration at exactly the moment practitioners were abandoning the word.
    - 2026: consensus settles on "great for prototypes/personal tools, irresponsible for production" (Willison: "fantastic" vs "grossly irresponsible"); CodeRabbit's [semantic history](https://www.coderabbit.ai/blog/a-semantic-history-how-the-term-vibe-coding-went-from-a-tweet-to-prod) documents the drift; Karpathy himself pivoted to "agentic engineering" for professional practice.
- Current status: alive as a consumer/dictionary word and as the *low-rigor end of a spectrum*; mildly derogatory when applied to professionals. Definitional split persists (strict Karpathy/Willison sense vs colloquial "any AI coding").

### Vibe engineering (Oct 2025 — a bridge term that mostly lost)

- Definition: Simon Willison, ["Vibe engineering"](https://simonwillison.net/2025/Oct/7/vibe-engineering/) (Oct 7, 2025): the opposite end of the scale from vibe coding — "seasoned professionals accelerate their work with LLMs while staying proudly and confidently accountable for the software they produce" (tests, planning, docs, review).
- Current status: the *concept* won; the *name* largely lost to "agentic engineering". By [May 6, 2026 Willison himself writes "Vibe coding and agentic engineering are getting closer than I'd like"](https://simonwillison.net/2026/May/6/vibe-coding-and-agentic-engineering/), using agentic engineering as the professional pole — and admitting the two poles are blurring as agents get reliable enough that even he stops reviewing every line.

### Agentic coding / agentic engineering (2025 → the winning umbrella term)

- Definition: the professional discipline of building software by orchestrating AI coding agents — designing specifications, delegating implementation, reviewing diffs, building evaluation/feedback loops — while keeping human accountability for quality and architecture. IBM now has a [topic page](https://www.ibm.com/think/topics/agentic-engineering).
- Origin/popularization: no single coiner; "agentic coding" appeared through 2025 (Anthropic docs, Armin Ronacher's writing), and "agentic engineering" was popularized bottom-up by practitioners, most visibly Peter Steinberger ([steipete.me](https://steipete.me/) — "Essential Reading for Agentic Engineers" Jul/Aug 2025; ["Just Talk To It — the no-bs Way of Agentic Engineering"](https://steipete.me/posts/just-talk-to-it), Oct 14, 2025, arguing agents now write ~100% of his code).
- Canonical inflection: Karpathy's [Dec 27, 2025 X post](https://x.com/karpathy/status/2004607146781278521) — "I've never felt this much behind as a programmer. The profession is being dramatically refactored…" (~14M views), enumerating the "new programmable layer": agents, subagents, prompts, contexts, memory, permissions, tools, skills, hooks, MCP. Then his [Sequoia AI Ascent 2026 talk (Apr 30, 2026)](https://karpathy.bearblog.dev/sequoia-ascent-2026/) explicitly contrasts vibe coding (democratized, speed-over-rigor) with **agentic engineering** (specs, diff review, eval loops, system integrity) and names Dec 2025 as the inflection where generated chunks became large, coherent, and trustworthy.
- Academic canonization: ICSE 2026 hosts the [International Workshop on Agentic Engineering (AGENT 2026)](https://conf.researchr.org/home/icse-2026/agent-2026) (Rio, Apr 2026), plus a technical briefing "Agentic Software Engineering: A Roadmap to Software Engineering 3.0"; the underlying paper is Hassan et al., ["Agentic Software Engineering: Foundational Pillars and a Research Roadmap"](https://arxiv.org/abs/2509.06216) (Sep 2025), which brands the era **SE 3.0** and splits the field into "SE for Humans" and "SE for Agents".
- Current status: the leading name for the *discipline as a whole* as of mid-2026. Job market uses adjacent titles: "Agentic AI Engineer" (~$185–320K bands, [280% YoY posting growth per Stanford AI Index 2026 summaries](https://jobsbyculture.com/blog/agentic-ai-hiring-boom-2026)), "AI Engineer" (LinkedIn's #1 fastest-growing US title in 2026), and "forward-deployed engineer".

### Context engineering (June 2025 — the consensus name for the model-input layer)

- Definition: "the delicate art and science of filling the context window with just the right information for the next step" (Karpathy); Anthropic: optimizing the utility of *all* tokens in the context — system prompts, tools, retrieved docs, message history — against LLM constraints.
- Origin:
    - Practice described earlier by Walden Yan at Cognition (Devin) in H1 2025.
    - Named/popularized: Tobi Lütke (Shopify CEO), X, Jun 19, 2025 — "the art of providing all the context for the task to be plausibly solvable by the LLM"; amplified by [Karpathy's "+1 for context engineering over prompt engineering" (Jun 25, 2025)](https://x.com/karpathy/status/1937902205765607626); Simon Willison predicted it would stick because "its inferred meaning matches the real work".
    - Substance filled in by Drew Breunig: ["How Long Contexts Fail"](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html) (Jun 22, 2025 — context poisoning/distraction/confusion/clash) and ["How to Fix Your Context"](https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html) (Jun 26, 2025 — tool loadout, quarantine, pruning, offloading), plus ["Why 'Context Engineering' Matters"](https://www.dbreunig.com/2025/07/24/why-the-term-context-engineering-matters.html).
    - Vendor canonization: Anthropic, ["Effective context engineering for AI agents"](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Sep 29, 2025) — the de facto reference document, framing the shift from "finding the right words" to "what configuration of context generates desired behavior".
- Current status: the most stable and least contested term in the family. Universally treated as *the* core technical skill inside agentic engineering, and as a *component* of harness engineering.

### Spec-driven development (mid-2025 — the methodology axis)

- Definition: put a durable, versioned specification of intent — not the prompt, not the code — at the center; AI agents compile the spec into plans, tasks, tests, and code. GitHub's framing: "instead of vibe coding every new feature… preemptively outline concrete requirements, motivations, and technical aspects before handing off to AI agents".
- Origin/canonical sources:
    - Intellectual anchor: Sean Grove (OpenAI), ["The New Code"](https://www.youtube.com/watch?v=8rABwKRsec4) talk at AI Engineer World's Fair (Jun 2025): "specifications are the fundamental unit of programming in the AI era"; the most valuable programmer is the one who communicates intent most precisely; OpenAI's Model Spec as exemplar.
    - Product anchor 1: AWS [Kiro](https://kiro.dev/blog/introducing-kiro/) (announced Jul 14, 2025), the "spec-driven agentic IDE" generating requirements.md / design.md / tasks.md — explicitly marketed as the antidote to vibe coding ([InfoQ](https://www.infoq.com/news/2025/08/aws-kiro-spec-driven-agent/)).
    - Product anchor 2: [GitHub Spec Kit](https://github.com/github/spec-kit) (Sep 2025, [GitHub blog](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)): Spec → Plan → Tasks → Implement, 30+ agent integrations; "intent is the source of truth… AI makes specifications executable."
    - Product anchor 3: Tessl (Guy Podjarny), building "spec-centric" AI-native development ([Tessl on spec-writing as the most valuable 2025 skill](https://tessl.io/blog/the-most-valuable-developer-skill-in-2025-writing-code-specifications/)).
- Current status: established methodology label with real tooling, but contested on substance: critics call it [the return of waterfall](https://eu.36kr.com/en/p/3388182127870345) or question whether specs stay maintained ([hype vs reality critiques](https://medium.com/@delimiterbob/the-emperors-new-code-hype-vs-reality-of-ai-executable-specs-ff64d961e8ab)); practitioners like Steinberger explicitly prefer conversational iteration ("just talk to it") over heavy specs. Notably orthogonal to the layer-stack terms: you can do spec-driven work inside any harness or loop.

### Harness engineering (Feb 2026 — the environment layer)

- Definition: designing the full environment an agent operates in — context/knowledge bases, custom tools, deterministic guardrails (linters, structural tests), feedback loops, docs, cleanup agents — so that agents do reliable work at scale. Core equation in circulation: *Agent = Model + Harness*; "the model isn't the bottleneck, the harness is."
- Origin — three back-to-back events made the term:
    - Mitchell Hashimoto, ["My AI Adoption Journey"](https://mitchellh.com/writing/my-ai-adoption-journey) (Feb 5, 2026), "Engineer the Harness" section: "anytime you find an agent makes a mistake, you take the time to engineer a solution such that the agent never makes that mistake again" (AGENTS.md, purpose-built tools, self-verification).
    - OpenAI, ["Harness engineering: leveraging Codex in an agent-first world"](https://openai.com/index/harness-engineering/) by Ryan Lopopolo (Feb 11, 2026): a five-month experiment shipping an internal production beta of ~1M lines with **zero manually written lines** — the human job became "designing environments, specifying intent, and building feedback loops".
    - Birgitta Böckeler (Thoughtworks) on martinfowler.com, ["Harness Engineering — first thoughts"](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering-memo.html) (Feb 17, 2026): synthesizes the harness as context engineering + architectural constraints + entropy management; key criticism — OpenAI's write-up omits *verification of functionality and behavior* (the harness enforces how code is written, not that it does what users need).
    - Note: "harness" as a noun for the agent runtime predates this (agent-eval literature, Anthropic/Claude Code docs through 2025); Feb 2026 is when "harness engineering" became a named discipline.
- Current status: rapidly institutionalized through 2026 ([InfoQ](https://www.infoq.com/news/2026/02/openai-harness-engineering-codex/), awesome-lists, vendor guides); boundary with context engineering still fuzzy — most current framings make context engineering a *subset* of the harness.

### Loop engineering (June 2026 — the newest layer, still forming)

- Definition: stop prompting agents by hand; design the *system* that decides what to prompt, when, and whether the result is acceptable — automated discover-delegate-validate-repeat cycles running continuously.
- Origin:
    - Precursor: Geoffrey Huntley's **Ralph Wiggum technique** — in its purest form `while :; do cat PROMPT.md | claude-code; done` — premiered Jun 2025, published at [ghuntley.com/ralph](https://ghuntley.com/ralph/) (Jul 2025), went viral in the final weeks of 2025; Anthropic shipped an official Ralph plugin in Dec 2025 ([HumanLayer's "A Brief History of Ralph"](https://www.humanlayer.dev/blog/brief-history-of-ralph)). Ralph's core insight: progress accumulates in files and git history, not in the context window; each iteration gets a fresh context.
    - Naming moment: Peter Steinberger (creator of OpenClaw), X, Jun 7, 2026: "You shouldn't be prompting coding agents anymore. You should be designing loops that prompt your agents." Same day, Addy Osmani published ["Loop Engineering"](https://addyosmani.com/blog/loop-engineering/) (Jun 7, 2026), quoting Boris Cherny (creator of Claude Code): "I don't prompt Claude anymore. I have loops running that prompt Claude… My job is to write loops." Coverage followed fast: [The New Stack](https://thenewstack.io/loop-engineering/), [Slashdot (Jun 25, 2026)](https://developers.slashdot.org/story/26/06/25/0546238/forget-prompt-engineering-loop-engineering-is-all-the-rage-now), [ADTmag (Jul 1, 2026)](https://adtmag.com/articles/2026/07/01/loop-engineering-emerges-as-developers-put-ai-coding-agents-on-repeat.aspx), Armin Ronacher's reflective ["The Coming Loop"](https://lucumr.pocoo.org/2026/6/23/the-coming-loop/) (Jun 23, 2026).
    - Osmani's caveats are the current guardrails of the discourse: unattended loops make unattended mistakes; "comprehension debt"; "cognitive surrender"; token cost.
- Current status: weeks old as a named term at research time; the fastest-moving front. Skeptics call it rebranded CI/automation; proponents call it the natural endpoint of the prompt → context → harness progression.

### Other sibling terms (brief)

- **AI-assisted engineering / AI-assisted development**: Addy Osmani's preferred umbrella in [Beyond Vibe Coding (O'Reilly, 2025)](https://beyond.addy.ie/) — "a disciplined methodology for integrating AI throughout serious software development under clear constraints and quality gates". Neutral, durable, but less viral than "agentic engineering".
- **Chat-oriented programming (CHOP)**: Steve Yegge's late-2024/early-2025 label for iterative coding-via-conversation; superseded by agentic terms once agents stopped needing constant chat.
- **Software 3.0**: Karpathy's frame (AI Startup School talk, Jun 2025) — prompts/natural language as the new programming layer on top of Software 1.0 (code) and 2.0 (weights). Academic variant: SE 3.0 (Hassan et al.).
- **Agent-native / agent-first**: adjectives for infrastructure designed for agent consumption rather than human UIs (OpenAI's "agent-first world", Karpathy's "agent-native infrastructure").

## How the terms relate

### The layer stack (successive bottlenecks, not synonyms)

- **Prompt engineering** — the single message. (2021–2024)
- **Context engineering** — everything in the input window: system prompt, tools, memory, retrieval. Subsumes prompt engineering. (named Jun 2025)
- **Harness engineering** — everything *around* the model that makes an agent: tools, guardrails, feedback loops, docs, environment. Subsumes context engineering as one component. (named Feb 2026)
- **Loop engineering** — everything around the *session*: the meta-system that spawns, feeds, checks, and re-spawns agents continuously. Treats the whole harnessed agent as a unit. (named Jun 2026)

Each successor genuinely widens scope rather than merely rebranding — but each also absorbs its predecessor's content, which is why "X is dead, long live Y" headlines recur.

### The orthogonal axes

- **Rigor axis**: vibe coding ↔ vibe engineering / AI-assisted engineering / agentic engineering. This is about *how accountable the human stays*, not which layer you engineer. Willison's May 2026 point: the poles are converging as agents earn trust.
- **Artifact axis**: spec-driven development concerns *what captures intent* (durable specs vs ephemeral conversation). It can be practiced at any layer; Ralph-style loops in fact depend on specs-on-disk, so SDD and loop engineering are complementary.
- **Umbrella**: agentic engineering (industry) / agentic software engineering, SE 3.0 (academia) name the whole discipline containing all the above skills.

### Timeline 2023 → 2026

- 2023: prompt engineering peaks as hype job; copilot-era autocomplete.
- Jan 2024: flow engineering (AlphaCodium) — first "beyond prompts" framing.
- Feb 2, 2025: Karpathy coins **vibe coding**; Claude Code ships the same month; agent CLIs proliferate (Codex CLI Apr, Gemini CLI Jun).
- Mar 2025: Willison begins policing the vibe coding definition.
- Jun 2025: **context engineering** named (Lütke Jun 19, Karpathy Jun 25); Sean Grove's "The New Code"; Huntley premieres Ralph.
- Jul–Sep 2025: **spec-driven development** tooling wave (Kiro Jul 14, Spec Kit Sep); Anthropic's context engineering canon (Sep 29); SE 3.0 roadmap paper (Sep); "agentic engineering" spreads via Steinberger et al.
- Oct–Dec 2025: Willison proposes **vibe engineering** (Oct 7); Collins WOTY "vibe coding" (Nov 6); Ralph goes viral; Karpathy's "never felt this much behind" post marks the December inflection (Dec 27).
- Feb 2026: **harness engineering** named (Hashimoto Feb 5, OpenAI Feb 11, Thoughtworks/Fowler Feb 17).
- Apr 2026: ICSE **AGENT 2026** workshop institutionalizes "agentic engineering"; Karpathy's Sequoia talk (Apr 30).
- May–Jul 2026: Willison concedes vibe coding/agentic engineering convergence (May 6); **loop engineering** named and goes viral (Jun 7 →); trade press declares prompting itself obsolete.

## State of consensus, mid-2026

- **Winning as discipline name**: *agentic engineering* — endorsed by Karpathy (the field's most effective namer), adopted by ICSE's workshop title, IBM's glossary, practitioner blogs, and conference talks. Academia's parallel brand is *Agentic Software Engineering / SE 3.0*.
- **Winning as skill name**: *context engineering* — uncontested, vendor-canonized (Anthropic), stable definition.
- **Stabilizing**: *harness engineering* (strong OpenAI/Hashimoto/Thoughtworks anchor; expect merger pressure with "agent infrastructure") and *spec-driven development* (real tooling, persistent waterfall skepticism).
- **Too new to call**: *loop engineering* — enormous momentum in Jun–Jul 2026, but genuine risk of being folded into harness engineering or plain "automation".
- **Semantically settled but socially loaded**: *vibe coding* — dictionary-official, prototyping-only in professional usage, mildly derogatory when aimed at production work.
- **Job market**: postings say "Agentic AI Engineer", "AI Engineer", "Forward-Deployed Engineer" — not "prompt engineer" (dead as a title), not "vibe coder" (never a title), and not yet "loop engineer" (only content-farm guides use it).
- **Still contested**:
    - Where context engineering ends and harness engineering begins (most now say context ⊂ harness, but usage is sloppy).
    - Whether loop engineering is a discipline or a rebrand of CI/automation around agents.
    - Whether specs are durable source-of-truth artifacts (Grove/GitHub/Kiro/Tessl) or unnecessary ceremony (Steinberger's "just talk to it"; conversational iterationists).
    - The strict vs colloquial definition of vibe coding (reading none of the code vs any AI-assisted coding).
    - Verification remains the acknowledged gap in all frames: Böckeler's critique of OpenAI, Osmani's "comprehension debt", Willison's guilt about unreviewed production code — nobody claims the terminology stack has solved *trusting* the output, only producing it.

## Key takeaways

- The terms are best understood as one **rigor axis** (vibe coding ↔ agentic engineering), one **artifact axis** (spec-driven vs conversational), and one **layer stack** (prompt → context → harness → loop) whose successive names track the moving bottleneck as agents gained autonomy.
- Karpathy is the field's dominant namer (Software 2.0/3.0, vibe coding, context-engineering amplification, agentic-engineering endorsement); a Karpathy endorsement is currently the single best predictor that a term sticks.
- "Vibe coding" completed a praise → mainstream → derogatory arc in under 22 months; Collins WOTY (Nov 2025) marked mainstream peak at the exact moment professional discourse abandoned it.
- Feb 2026 (Hashimoto + OpenAI + Thoughtworks within 12 days) and Jun 2026 (Steinberger + Osmani + Cherny within days) show the new pattern: terms are now co-launched by clusters of high-trust practitioners and canonized within weeks, not years.
- For durable vocabulary as of mid-2026: use **agentic engineering** for the discipline, **context engineering** for input curation, **harness engineering** for agent environments, **spec-driven development** for the intent-artifact methodology, and reserve **vibe coding** for low-stakes prototyping; treat **loop engineering** as promising but unsettled.

## Sources

- [Andrej Karpathy — original vibe coding post (Feb 2, 2025)](https://x.com/karpathy/status/1886192184808149383)
- [Simon Willison — Not all AI-assisted programming is vibe coding (Mar 19, 2025)](https://simonwillison.net/2025/Mar/19/vibe-coding/)
- [Simon Willison — Vibe engineering (Oct 7, 2025)](https://simonwillison.net/2025/Oct/7/vibe-engineering/)
- [Simon Willison — Vibe coding and agentic engineering are getting closer than I'd like (May 6, 2026)](https://simonwillison.net/2026/May/6/vibe-coding-and-agentic-engineering/)
- [Collins Dictionary — Word of the Year 2025: vibe coding](https://www.collinsdictionary.com/us/woty) / [CNN coverage (Nov 6, 2025)](https://www.cnn.com/2025/11/06/tech/vibe-coding-collins-word-year-scli-intl)
- [CodeRabbit — A semantic history of vibe coding](https://www.coderabbit.ai/blog/a-semantic-history-how-the-term-vibe-coding-went-from-a-tweet-to-prod)
- [Vibe Coding Debate 2026: Both Sides, Sourced](https://vibecoding.app/blog/vibe-coding-debate)
- [Wikipedia — Vibe coding](https://en.wikipedia.org/wiki/Vibe_coding)
- [Andrej Karpathy — "+1 for context engineering" (Jun 25, 2025)](https://x.com/karpathy/status/1937902205765607626)
- [Anthropic — Effective context engineering for AI agents (Sep 29, 2025)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Drew Breunig — How Long Contexts Fail (Jun 22, 2025)](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html)
- [Drew Breunig — How to Fix Your Context (Jun 26, 2025)](https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html)
- [Drew Breunig — Why "Context Engineering" Matters (Jul 24, 2025)](https://www.dbreunig.com/2025/07/24/why-the-term-context-engineering-matters.html)
- [Ridnik et al. — AlphaCodium: From Prompt Engineering to Flow Engineering (Jan 2024)](https://arxiv.org/abs/2401.08500)
- [Itamar Friedman — AI Agent-Assisted Flow Engineering interview](https://shomik.substack.com/p/ai-agent-flow-engineering-itamar)
- [Sean Grove (OpenAI) — The New Code, AI Engineer World's Fair (Jun 2025)](https://www.youtube.com/watch?v=8rABwKRsec4)
- [Kiro — Introducing Kiro (Jul 14, 2025)](https://kiro.dev/blog/introducing-kiro/) / [InfoQ — Beyond Vibe Coding: Amazon Introduces Kiro (Aug 2025)](https://www.infoq.com/news/2025/08/aws-kiro-spec-driven-agent/)
- [GitHub — Spec Kit repo](https://github.com/github/spec-kit) / [GitHub blog — Spec-driven development with AI (Sep 2025)](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)
- [Tessl — The most valuable developer skill in 2025: writing code specifications](https://tessl.io/blog/the-most-valuable-developer-skill-in-2025-writing-code-specifications/)
- [36kr — Is OpenAI introducing a new programming paradigm? The return of waterfall](https://eu.36kr.com/en/p/3388182127870345)
- [Mitchell Hashimoto — My AI Adoption Journey (Feb 5, 2026)](https://mitchellh.com/writing/my-ai-adoption-journey)
- [OpenAI — Harness engineering: leveraging Codex in an agent-first world (Ryan Lopopolo, Feb 11, 2026)](https://openai.com/index/harness-engineering/)
- [Birgitta Böckeler / martinfowler.com — Harness Engineering: first thoughts (Feb 17, 2026)](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering-memo.html)
- [InfoQ — OpenAI Introduces Harness Engineering (Feb 2026)](https://www.infoq.com/news/2026/02/openai-harness-engineering-codex/)
- [Geoffrey Huntley — Ralph Wiggum as a "software engineer" (Jul 2025)](https://ghuntley.com/ralph/)
- [HumanLayer — A Brief History of Ralph](https://www.humanlayer.dev/blog/brief-history-of-ralph)
- [Addy Osmani — Loop Engineering (Jun 7, 2026)](https://addyosmani.com/blog/loop-engineering/)
- [The New Stack — Boris Cherny: "my job is to write loops" (Jun 2026)](https://thenewstack.io/loop-engineering/)
- [Armin Ronacher — The Coming Loop (Jun 23, 2026)](https://lucumr.pocoo.org/2026/6/23/the-coming-loop/)
- [Slashdot — Forget Prompt Engineering: Loop Engineering Is All the Rage Now (Jun 25, 2026)](https://developers.slashdot.org/story/26/06/25/0546238/forget-prompt-engineering-loop-engineering-is-all-the-rage-now)
- [ADTmag — Loop Engineering Emerges (Jul 1, 2026)](https://adtmag.com/articles/2026/07/01/loop-engineering-emerges-as-developers-put-ai-coding-agents-on-repeat.aspx)
- [Peter Steinberger — Just Talk To It: the no-bs Way of Agentic Engineering (Oct 14, 2025)](https://steipete.me/posts/just-talk-to-it)
- [Peter Steinberger — Essential Reading for Agentic Engineers (Aug 2025)](https://steipete.me/posts/2025/essential-reading-august-2025)
- [Andrej Karpathy — "I've never felt this much behind as a programmer" (Dec 27, 2025)](https://x.com/karpathy/status/2004607146781278521)
- [Andrej Karpathy — Sequoia Ascent 2026 summary (Apr 30, 2026)](https://karpathy.bearblog.dev/sequoia-ascent-2026/)
- [IBM Think — What is Agentic Engineering?](https://www.ibm.com/think/topics/agentic-engineering)
- [ICSE 2026 — International Workshop on Agentic Engineering (AGENT 2026)](https://conf.researchr.org/home/icse-2026/agent-2026)
- [Hassan et al. — Agentic Software Engineering: Foundational Pillars and a Research Roadmap (SE 3.0, Sep 2025)](https://arxiv.org/abs/2509.06216)
- [Addy Osmani — Beyond Vibe Coding (O'Reilly, 2025)](https://beyond.addy.ie/) / [Vibe coding is not the same as AI-assisted engineering](https://medium.com/@addyosmani/vibe-coding-is-not-the-same-as-ai-assisted-engineering-3f81088d5b98)
- [The Prompt Report: A Systematic Survey of Prompt Engineering Techniques](https://arxiv.org/pdf/2406.06608)
- [Jobs by Culture — The Agentic AI Hiring Boom 2026](https://jobsbyculture.com/blog/agentic-ai-hiring-boom-2026)
