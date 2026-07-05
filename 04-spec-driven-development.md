# Spec-Driven Development (SDD) with AI Coding Agents — State of the Art, Mid-2026

Research date: 2026-07-03. Sources weighted toward 2025–2026 primary material: the Martin Fowler / Birgitta Böckeler analysis, the github/spec-kit repository, Kiro and Tessl official material, hands-on practitioner reviews, Hacker News debates, Thoughtworks Technology Radar, and recent arXiv papers.

## Overview

Spec-driven development (SDD) is the practice of making a written, structured specification the primary artifact of AI-assisted software development, with code treated as a derived — and in the most ambitious framing, regenerable — output. The spec captures intent, behavior, edge cases, and constraints in a form both humans and LLM agents can read, review, diff, and version-control. The canonical contrast is with "vibe coding" (Karpathy's February 2025 coinage): prompt-and-pray sessions where intent lives only in ephemeral chat history, agents drift from what was asked, and quality decays as the project grows. By February 2026 an empirical study had counted over 110,000 surviving AI-introduced issues in production repositories — the kind of data point SDD advocates cite as motivation.

The intellectual anchor of the movement is Sean Grove's talk "The New Code" at the AI Engineer World's Fair (mid-2025, OpenAI). Grove's thesis: code is a lossy projection of intent, and the scarce skill in the AI era is structured communication of intent — i.e., writing specifications. He used OpenAI's Model Spec as the exemplar: a living natural-language document that "clearly and unambiguously expresses intentions and values," which non-engineers (product, legal, safety, policy) can read, debate, and contribute to like source code. Specifications, he argued, fulfill the old "write once, run everywhere" dream — for intent rather than binaries. The talk was widely cited as the moment "spec-writing is the new superpower" became an industry meme, and equally widely mocked by skeptics as "the return of waterfall: listen to the PM and write requirement documents" (36kr's headline is representative).

A February 2026 arXiv paper ("Spec-Driven Development: From Code to Contract in the Age of AI Coding Assistants," Deepak Babu Piskala) gave the movement its first survey-style academic treatment, reporting that human-refined specifications reduce LLM code-generation errors by up to ~50%, while cautioning that "passing spec tests don't guarantee correct software — only that software matches the spec."

## The methodology & levels

### The three levels (Böckeler / martinfowler.com)

The most-referenced analytical framework comes from Birgitta Böckeler's article "Understanding Spec-Driven Development: Kiro, spec-kit, and Tessl" on martinfowler.com (late 2025). She distinguishes three levels of ambition:

- **Spec-first**: a spec is written before coding and drives the initial AI workflow, then is effectively discarded once the feature ships. The spec is scaffolding.
- **Spec-anchored**: the spec persists after development as the living document for the feature's evolution and maintenance across iterations.
- **Spec-as-source**: humans maintain *only* the spec; all code is generated, marked as generated, and never hand-edited — analogous to how compilers made assembly a non-human-edited artifact.

Her key observation: current tools *aspire* to different levels, and none consistently achieves spec-as-source. Even spec-kit, despite its rhetoric, behaves spec-first in practice — its branch-per-spec pattern implies specs are temporary per-feature artifacts, not a persistent source of truth.

Her skepticism (this article is the single best critical source):

- **Problem-size mismatch**: the tools impose the same heavyweight workflow on a bug fix and a greenfield feature; Kiro turned a small bug fix into multiple user stories.
- **Review burden**: reviewing stacks of generated markdown is tedious and repetitive — potentially *worse* than reviewing code.
- **Illusory control**: agents frequently ignore the elaborate instructions anyway, misinterpret context, and duplicate existing code.
- **Functional/technical separation is leaky**: SDD aspires to technology-agnostic requirements, but real practice can't cleanly split the two.
- **Unclear target user**: docs assume developers do all requirements analysis without saying which problem domains or team structures fit.
- **Historical parallel to Model-Driven Development**: MDD failed partly on abstraction-awkwardness and overhead; LLMs relax some MDD constraints but add non-determinism — potentially "the worst of both." She invokes the German word *Verschlimmbesserung* (an "improvement" that makes things worse) and notes "spec-driven development" already suffers semantic diffusion — everyone means something different by it.

### The canonical workflow shape

Across tools, a common anatomy emerged: **constitution (project principles) → specify (what/why, user stories, acceptance criteria) → clarify (resolve ambiguities) → plan (tech stack, architecture) → tasks (reviewable breakdown) → implement → analyze (cross-artifact consistency check)**, with human review gates at each phase boundary. Kiro popularized **EARS notation** (Easy Approach to Requirements Syntax, from the aerospace world) for writing unambiguous acceptance criteria. The spec files live in the repo — versioned, diffable, visible in PRs — which is the core practical difference from prompt engineering.

### Relationship to tests and TDD

A persistent debate: aren't tests the real executable spec?

- The emerging synthesis says they're complementary layers: a spec defines the contract at the intent level (what to build, edge cases, non-functional requirements); TDD verifies the implementation honors it. TDD assumes you already decided what to build — SDD is where that deciding happens. Kent Beck's position is frequently quoted: TDD is "more important than ever" in the AI era.
- The strongest practitioner defense of SDD on Hacker News made tests the payload: "I spend 2–3 hours writing a spec focusing on acceptance criteria… I have a working, tested next version… I push to production," claiming ~20x ROI on comprehensive end-to-end acceptance tests written into the spec.
- The counter-position — "just write good prompts + tests" — argues that a strong test suite plus short iterative instructions gives most of SDD's benefit without the markdown ceremony (see marmelab's "Natural Language Development" below). The arXiv survey's caution cuts both ways: specs can be wrong, and matching a wrong spec satisfies no real requirement.

## Tools

### GitHub Spec Kit

The open-source reference implementation. As of July 2, 2026: **v0.12.4, ~118,000 stars, 180 releases, 30+ agent integrations** (Copilot, Claude Code, Codex CLI, Gemini CLI, Cursor, Qwen, and — via the `agy` integration key — Google Antigravity). Workflow: `/speckit.constitution`, `/speckit.specify`, `/speckit.plan`, `/speckit.tasks`, `/speckit.implement`, plus optional `/speckit.clarify`, `/speckit.analyze`, `/speckit.checklist`. The **constitution** (non-negotiable project principles applied to every change) was its distinctive contribution and has been widely copied.

- **What it got right**: agent-agnostic portability (specs outlive any single tool/session; readable by stakeholders who never open an agent); everything-in-git; the analyze/checklist consistency-checking steps; enormous community legitimacy from GitHub's branding.
- **What it got wrong per reviewers**: heavyweight and rigid phase gates; Python CLI setup friction; verbosity — marmelab measured **1,300 lines of markdown generated for a simple date-display feature**; known upgrade issues that overwrite user customization files; no built-in code review or status visibility (ranthebuilder's hands-on scored it below both OpenSpec and BMAD); and per Böckeler, it's really spec-first despite spec-anchored rhetoric.

### AWS Kiro

An AI-native IDE (VS Code fork), now also a CLI and **Kiro Web** (June 2026, with GitLab support). Its signature is the linear three-file spec: `requirements.md` (user stories with EARS-notation acceptance criteria) → `design.md` (generated from repo analysis: data flow, interfaces, schemas, API endpoints) → `tasks.md`. Marketing tagline: "bring engineering rigor to agentic development"; AWS pushed "aerospace-grade" EARS at Summit New York, June 2026.

- **What it got right**: the requirements→design→tasks decomposition is the most legible on-ramp for teams; EARS genuinely reduces ambiguity in acceptance criteria; deep repo-aware design docs.
- **What it got wrong**: **spec drift is its documented Achilles' heel** — requirements.md and design.md don't automatically update as implementation reveals constraints; a Hacker News practitioner abandoned sync entirely: "it just keeps drifting and drifting until you have duplication and contradictions across specs." Böckeler found it turned trivial bug fixes into multi-user-story ceremonies. Its 2025 launch was also marred by a pricing fiasco: usage caps and a waitlist one week after public preview, then opaque credit pricing (The Register: "a wallet-wrecking tragedy"; users reporting one request consuming 4–6 "vibe requests"). Pricing stabilized in 2026 (Free/50 credits, Pro $20, Pro+ $40, Power $200/month).

### Tessl

The purest **spec-as-source** bet (Guy Podjarny, ex-Snyk). Generated code carries "GENERATED FROM SPEC — DO NOT EDIT" markers; specs map to code files with `@generate` and `@test` tags; `tessl build` regenerates code.

- **Spec Registry**: launched open beta September 2025 as "npm for knowledge" — 10,000+ versioned spec packages describing how to use external libraries so agents stop hallucinating APIs. In January 2026 this pivoted/expanded into a **skills registry** (versioned, evaluated bundles of instructions/docs/rules, installable via `tessl install`).
- **Status signal**: the Framework has remained in closed/private beta for roughly nine months as of mid-2026 — the strongest available evidence that spec-as-source is hard. The registry pivot toward "skills" suggests the durable business is agent context, not code generation from specs. Böckeler judged it the most intellectually honest about which level it targets, and the least proven.

### OpenSpec (Fission-AI)

The lightweight counter-thesis to Spec Kit: brownfield-first, built around **delta specs** (document only the change), three-phase cycle **propose → apply → archive** (archive merges the delta into the source-of-truth spec — a real attempt at spec-anchored). No API key, no MCP, minimal ceremony. **~52,000 stars by June 2026**; on the Thoughtworks Radar (tools). In ranthebuilder's three-way hands-on test (BMAD, Spec-Kit, OpenSpec on a real backend feature) it scored highest (4.0/5) with the "lowest-friction start" and the best fit for iterative work. Its trade-off: less rigor for genuinely complex designs.

### BMAD Method

"Breakthrough Method of Agile AI-Driven Development" — the maximalist: 12+ specialized agent personas (Analyst, PM, Architect…), PRD and architecture artifacts before code, five modules (core method, builder, Test Architect, game-dev, creative suite). **v6.8, ~49,000 stars by June 2026**, very active. Reviewers praise its **adversarial code review** and elicitation depth ("Party Mode") for catching design mistakes early on complex features; the same reviews call it far too heavy for routine work (its own "BMAD Quick" two-step flow is the admission).

### Newer in 2026

- **GSD ("Get Shit Done")** — the breakout of the winter: launched December 2025 by music producer/developer TÂCHES, **~59,600 stars by May 2026** (five months). It fuses SDD with **context engineering**: execution spawns parallel subagents each with a clean 200K-token context window, keeping the main session at 30–40% context utilization. Its popularity signals that practitioners see context rot, not missing specs, as the root problem — specs become the coordination medium for parallel agents.
- **cc-sdd** — a minimal SDD harness distributed as Agent Skills for Claude Code, Codex, Cursor, Copilot, Windsurf, OpenCode, Gemini CLI, and Antigravity; "turn approved specs into long-running autonomous implementation."
- **Mercari ASDD** — the best team-scale datapoint: the Japanese marketplace (~22M MAU) published its internal "Agent Spec-Driven Development" methodology December 2025; six months in it reported a **150% speed gain over the traditional baseline and 80% over freeform-prompt AI**.
- An ecosystem of comparison/landscape sites (specdriven.com, intent-driven.dev, codemyspec.com) and a DeepLearning.AI course — classic signs of a maturing (and commercializing) niche.

## Critiques & debates

### "Waterfall rebranded"

The loudest critique. Marmelab's "Spec-Driven Development: The Waterfall Strikes Back" (November 2025; 332 points on HN, one of three SDD front-page threads in a month) tested Spec-Kit, Kiro, Tessl, and BMAD and catalogued seven failures: context blindness (agents miss existing functions needing updates), excessive documentation (developers spend their time "reading long Markdown files, hunting for basic mistakes"), redundant three-step processes, double review burden (specs *and* code), agent non-compliance (skipping spec-mandated unit tests), poor scaling with codebase size, and the ideological charge that SDD tries to "remove developers from software development" when development is fundamentally non-deterministic. Their alternative, "Natural Language Development": identify product risks, design minimal experiments, iterate with short, even vague instructions — demonstrated by building a 3D sculpting tool in 10 hours with Claude Code and no spec. Scott Logic's test reached a similar verdict: "10x slower, more ceremony, same bugs."

The defense, well represented in the same HN thread and pieces like Roger Wong's "It Looks Like Waterfall (And I Feel Fine)" and scrum.org's "SDD isn't waterfall — unless you're using it that way": waterfall's fatal flaw was months-long feedback loops, and SDD's loops are minutes; bounded scope plus tight iteration makes "rapid iterative waterfall" a non-contradiction; and specs are living, diffable artifacts, not signed-off tombstones. The strongest practitioner defenses treat the spec chiefly as a vehicle for acceptance criteria and tests.

### Recurring failure modes (consensus across critical sources)

- **Spec drift**: the #1 practical problem, especially spec-anchored ambitions on Kiro and Spec Kit; nothing enforces spec↔code consistency, so specs calcify or contradict. (A June 2026 arXiv paper, "The Spec Growth Engine," proposes drift-*enforced* architectures — the research frontier is exactly here.)
- **Over-ceremony / token bloat**: more markdown means more tokens competing for the agent's attention; specs full of "repetitions, imaginary corner cases, and overkill refinements."
- **Agent non-compliance**: the bitter irony that agents ignore parts of the elaborate spec — control is partly illusory.
- **Problem-size mismatch**: full SDD for a bug fix is universally acknowledged as overkill; one solo dev reported specs consuming 50% of total project time before he scaled the process back.
- **False confidence**: a reviewed-and-approved wrong spec is still wrong, now with more authority.
- **Thoughtworks' deeper worry** (Radar Vol. 33, Assess ring): the industry may be "relearning a bitter lesson — that handcrafting detailed rules for AI ultimately doesn't scale."

### When SDD is worth it (emergent consensus)

Multi-session or multi-agent features, team settings needing stakeholder-reviewable intent, brownfield changes where the contract matters, compliance-adjacent work. Not: bug fixes, exploratory prototypes, solo fast iteration — where plan mode + good tests wins.

## 2026 status

The excitement **grew rather than cooled**, but it changed shape — from methodology hype to tools and pragmatic middle grounds:

- **Adoption signals**: Spec Kit ~118k stars (v0.12.4, July 2026) with 30+ agent integrations; OpenSpec ~52k; GSD ~59.6k in five months; BMAD ~49k. Kiro expanded to IDE + CLI + Web with GitLab support (June 2026) and got a dedicated AWS Summit push. DeepLearning.AI ships an SDD course; arXiv now carries SDD surveys, process taxonomies, and drift-enforcement architectures.
- **Thoughtworks Radar as barometer**: Vol. 33 (Nov 2025) placed the *technique* in Assess with sharp caveats; Vol. 34 (April 2026) dropped the technique from the Radar — not as a rejection, but because it fragmented into concrete tools (Spec-Kit, OpenSpec appear as tools) and the market began taking spec-first working practices for granted. The same edition urges "return to engineering fundamentals to combat cognitive debt" from AI-generated code — a framing sympathetic to specs as thinking tools.
- **Absorption into mainstream products**: the biggest 2026 story. Claude Code's **plan mode** (read-only analysis → reviewable plan → implement) plus a short markdown spec is now the most common lightweight spec-first workflow, no framework required; Cursor shipped its own Plan Mode; Codex, Gemini CLI, Windsurf, OpenCode, and Google **Antigravity** (whose whole design is task-level plan/execute/verify) are all Spec Kit or cc-sdd integration targets. Spec-first won by becoming a feature; the standalone frameworks compete over how much persistence and ceremony to add on top.
- **By level**: *spec-first* is mainstream and largely uncontroversial; *spec-anchored* is the contested "sweet spot" recommendation with drift as the unsolved problem; *spec-as-source* remains unproven — Tessl's Framework is still in beta and its commercial energy moved to the skills registry.

## Key takeaways

- SDD is best understood as three different claims sharing one name (Böckeler's levels); most real-world value and most adoption is at the modest end (spec-first), while the radical end (spec-as-source) has stalled.
- The durable insight survives every critique: **agents perform dramatically better against a reviewed, written statement of intent, and the spec is where the thinking happens**. Even hostile reviewers concede this.
- The heavyweight frameworks over-rotated: verbosity, rigid phase gates, and double review burden are real costs, and agents don't reliably obey specs anyway. The market corrected via lightweight tools (OpenSpec, GSD, cc-sdd) and built-in plan modes.
- Spec drift is the field's central unsolved technical problem; whoever makes spec↔code consistency cheap (automated enforcement, delta specs, drift detection) wins the spec-anchored tier.
- Tests and specs are converging: the highest-ROI part of a spec is machine-checkable acceptance criteria. "SDD vs TDD" is a false dichotomy; spec-defines-contract + tests-enforce-contract is the emerging synthesis.
- Match ceremony to problem size. The universal failure mode in negative reports is applying full SDD to work that needed a paragraph and a test.

## Sources

- Böckeler, B. "Understanding Spec-Driven Development: Kiro, spec-kit, and Tessl" — https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- Grove, S. "The New Code" (AI Engineer World's Fair, 2025) — transcript summary: https://my.infocaptor.com/hub/summaries/ai-engineer/the-new-code-sean-grove-openai-8rABwKRsec4 ; Class Central listing: https://www.classcentral.com/course/youtube-the-new-code-sean-grove-openai-467279 ; skeptical coverage: https://eu.36kr.com/en/p/3388182127870345
- github/spec-kit repository (v0.12.4, 118k stars) — https://github.com/github/spec-kit
- Microsoft dev blog on Spec Kit — https://developer.microsoft.com/blog/spec-driven-development-spec-kit
- Delimarsky, D. "What's The Deal With GitHub Spec Kit" — https://den.dev/blog/github-spec-kit/
- Kiro reviews and news — https://vibecoding.app/blog/kiro-review ; https://www.techtimes.com/articles/318546/20260617/aws-summit-new-york-2026-kiro-brings-aerospace-spec-standards-ai-coding.htm ; pricing saga: https://www.theregister.com/2025/07/21/aws_kiro_usage_cap/ ; https://www.theregister.com/software/2025/08/18/aws-pricing-for-kiro-dev-tool-a-wallet-wrecking-tragedy/1467855 ; https://kiro.dev/blog/new-pricing-plans-and-auto/
- Tessl launch and registry — https://tessl.io/blog/tessl-launches-spec-driven-framework-and-registry/ ; review: https://codemyspec.com/blog/tessl-review
- OpenSpec — https://github.com/Fission-AI/OpenSpec ; https://openspec.dev/ ; comparisons: https://codemyspec.com/blog/openspec-vs-spec-kit ; https://hashrocket.com/blog/posts/openspec-vs-spec-kit-choosing-the-right-ai-driven-development-workflow-for-your-team
- BMAD Method — https://redreamality.com/garden/notes/bmad-method-guide/ ; https://rywalker.com/research/bmad-method
- Ran the Builder. "I Tested Three Spec-Driven AI Tools. Here's My Honest Take." — https://ranthebuilder.cloud/blog/i-tested-three-spec-driven-ai-tools-here-s-my-honest-take/
- Marmelab. "Spec-Driven Development: The Waterfall Strikes Back" — https://marmelab.com/blog/2025/11/12/spec-driven-development-waterfall-strikes-back.html ; HN discussion: https://news.ycombinator.com/item?id=45935763
- Roger Wong. "It Looks Like Waterfall (And I Feel Fine)" — https://rogerwong.me/2026/03/spec-driven-development ; scrum.org counterpoint: https://www.scrum.org/resources/blog/spec-driven-development-isnt-waterfall-unless-youre-using-it-way
- Thoughtworks Technology Radar — technique entry (Vol. 33, Assess): https://www.thoughtworks.com/en-us/radar/techniques/spec-driven-development ; Vol. 34 news: https://www.thoughtworks.com/about-us/news/2026/combat-ai-cognitive-debt-radar-v34
- Piskala, D.B. "Spec-Driven Development: From Code to Contract in the Age of AI Coding Assistants" (arXiv, Feb 2026) — https://arxiv.org/html/2602.00180v1 ; "The Spec Growth Engine" (arXiv, June 2026) — https://arxiv.org/html/2606.27045v1
- GSD (Get Shit Done) — https://github.com/gsd-build/get-shit-done ; growth coverage: https://www.augmentcode.com/learn/gsd-58k-stars-claude-code ; workflow deep dive: https://www.codecentric.de/en/knowledge-hub/blog/the-anatomy-of-claude-code-workflows-turning-slash-commands-into-an-ai-development-system
- cc-sdd (SDD harness for Claude Code / Codex / Antigravity etc.) — https://github.com/gotalab/cc-sdd
- SDD vs TDD — https://planu.dev/en/blog/sdd-vs-tdd ; https://www.augmentcode.com/guides/spec-tdd-shippable-ai-generated-code ; https://www.kinde.com/learn/ai-for-software-engineering/best-practice/beyond-tdd-why-spec-driven-development-is-the-next-step/
- 2026 landscape overviews — https://dev.to/krlz/spec-driven-development-in-2026-what-it-is-the-tooling-and-how-teams-actually-use-it-2fk2 ; https://thebcms.com/blog/spec-driven-development ; Mercari ASDD coverage via the same landscape reports
- Team experience reports — Prezi Engineering: https://engineering.prezi.com/we-tried-spec-driven-development-so-you-dont-have-to-56d52231c19e
- Claude Code plan mode as lightweight SDD — https://code.claude.com/docs/en/common-workflows ; https://www.datacamp.com/tutorial/spec-driven-development-with-claude-code
