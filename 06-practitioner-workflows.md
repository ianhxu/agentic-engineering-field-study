# Practitioner Workflows and Best Practices for Agentic Coding (as of mid-2026)

Research date: 2026-07-03. Sources weighted toward 2025–2026 primary material: official vendor guides and canonical posts by expert individual engineers.

## Overview

By mid-2026 a remarkably consistent day-to-day playbook has emerged among expert practitioners and vendors, even as terminology settled on "agentic engineering" (Simon Willison notes the term won out over his own "vibe engineering"; Addy Osmani credits Karpathy for it). The consensus core:

- **Context is the scarce resource.** Anthropic's official guide is explicit that almost every best practice derives from one constraint: "Claude's context window fills up fast, and performance degrades as it fills." Practitioners manage context aggressively — clearing between tasks, using subagents for investigation, keeping instruction files lean.
- **Plan before implementing** anything non-trivial; skip planning for one-sentence-diff tasks.
- **Close the loop with verification the agent can run itself** — tests, builds, linters, screenshots. This is the single most repeated recommendation across every source.
- **The human's job moved up the stack**: from implementer to orchestrator/architect/reviewer. Anthropic's 2026 Trends Report frames this as the "orchestration era"; its usage research shows humans keep ~70% of planning decisions while delegating ~80% of execution decisions.
- **Review remains the bottleneck.** Nearly everyone agrees the constraint on throughput is not generation speed but how fast a human can review and trust the output — though practitioners disagree sharply on how much of the code you must actually read.

Genuine disagreements persist on: spec-driven vs conversational prompting, subagents/multi-agent value, worktrees vs shared checkout, MCP vs CLI tools, and how much autonomy to grant (detailed in the Disagreements section).

## Vendor guides

### Anthropic — Claude Code best practices (code.claude.com/docs/en/best-practices)

The current official guide (successor to the April 2025 anthropic.com/engineering/claude-code-best-practices post) is organized around the context-window constraint. Concrete recommendations:

- **Give Claude a way to verify its work.** "Give Claude a check it can run: tests, a build, a screenshot to compare. It's the difference between a session you watch and one you walk away from." Escalating mechanisms: verification criteria in the prompt → `/goal` conditions re-checked every turn → deterministic Stop hooks → an adversarial verification subagent with fresh context. Have Claude show evidence (test output, command results, screenshots), not assertions of success.
- **Explore → Plan → Implement → Commit.** Use plan mode for exploration and planning; press Ctrl+G to edit the plan directly in your editor before implementation. Caveat: plan mode "adds overhead" — "if you could describe the diff in one sentence, skip the plan."
- **Prompt specificity.** Scope the task, point to sources ("look through ExecutionFactory's git history"), reference existing patterns ("HotDogWidget.php is a good example"), describe symptoms plus likely location plus what "fixed" looks like. Vague prompts are acceptable only when exploring.
- **CLAUDE.md discipline.** Run `/init` to bootstrap; then keep it short and prune ruthlessly: "For each line, ask: would removing this cause Claude to make mistakes? If not, cut it. Bloated CLAUDE.md files cause Claude to ignore your actual instructions!" Include: bash commands Claude can't guess, style rules that differ from defaults, test instructions, repo etiquette, environment quirks, gotchas. Exclude: anything inferable from code, standard conventions, frequently-changing info. Check it into git; treat it like code. Move sometimes-relevant knowledge into skills (loaded on demand) instead.
- **Permissions**: three paths to fewer interruptions — auto mode (a classifier blocks only risky actions), allowlists (`/permissions`), and OS-level sandboxing. Rationale: "After the tenth approval you're not really reviewing anymore, you're just clicking through."
- **Prefer CLI tools (`gh`, `aws`, `sentry-cli`) over MCP** as "the most context-efficient way to interact with external services"; Claude can learn unknown CLIs via `--help`. Use hooks "for actions that must happen every time with zero exceptions" (hooks are deterministic; CLAUDE.md is advisory).
- **Let Claude interview you** for larger features using the AskUserQuestion tool, write a spec to SPEC.md, then execute in a fresh session. "Time spent making the spec precise pays off more than time spent watching the implementation."
- **Session management**: course-correct early (Esc, `/rewind`, checkpoints); `/clear` between unrelated tasks; after two failed corrections, `/clear` and write a better prompt — "a clean session with a better prompt almost always outperforms a long session with accumulated corrections." Use subagents for investigation so exploration doesn't consume main context.
- **Scale out**: headless `claude -p` for CI and fan-out migrations (test the prompt on 2–3 files first, restrict with `--allowedTools`); parallel sessions via worktrees, the desktop app, cloud, or agent teams; Writer/Reviewer split across two sessions because "a fresh context improves code review since Claude won't be biased toward code it just wrote."
- **Named failure patterns**: the kitchen-sink session, correcting over and over, the over-specified CLAUDE.md, the trust-then-verify gap ("If you can't verify it, don't ship it"), the infinite exploration.
- Closing advice: rules are starting points; "develop your intuition" about when to break them.

### Anthropic — "How Claude Code is used in practice" (research, 2026)

Privacy-preserving analysis of ~400k sessions from ~235k users (Oct 2025–Apr 2026):

- **Domain expertise, not coding skill, predicts success**: expert-rated users hit verified success in 28–33% of sessions vs 15% for novices; most of the gain comes from novice→intermediate ("competence, not mastery").
- **Division of labor**: users make ~70% of planning decisions; Claude makes ~80% of execution decisions. Experts delegate bigger chunks — ~2x the actions (12 vs 5) and ~5x the output per instruction.
- **Occupational convergence**: software engineers achieve 34% verified success in code-producing sessions vs 29% for other professions — a five-point gap, and every top-ten occupation lands within seven points.
- **Persistence matters**: novices abandon 19% of sessions when hitting problems vs 5–7% for others; error-recovery skill is part of the craft.

### Anthropic — 2026 Agentic Coding Trends Report

Key findings (report published Q2 2026; Claude Code at ~$2.5B ARR context):

- **The delegation gap**: ~95% of developers use AI weekly and report AI involvement in ~60% of work, but can fully delegate only 0–20% of tasks. The report treats this not as lagging adoption but as evidence that "human judgment isn't a transitional state — it's the permanent layer that makes agentic systems work."
- **The orchestration era**: the engineer's core work shifts from writing code to coordinating agents; multi-agent architectures (orchestrator + specialized subagents) become the standard pattern for complex tasks.
- **Expanded scope**: 27% of AI-assisted work is entirely new capacity (tasks never attempted without AI); feature-development usage jumped from 14% to 37%.
- **Phase compression**: coding 60–70% faster, testing 50–60%, review 30–40%; average session length grew from 4 to 23 minutes with ~47 tool calls; agents average ~20 autonomous actions before needing human input.
- **Context engineering as the critical skill**: "find the smallest set of high-signal tokens that maximize the likelihood of your desired outcome"; projects with maintained context files report ~40% fewer errors.

### OpenAI — Codex best practices (developers.openai.com/codex)

- **Four-element task framing** for every non-trivial prompt: Goal (outcome, not method), Context (files/docs/errors that matter), Constraints (standards, architecture, safety), "Done when" (a verifiable completion condition).
- **AGENTS.md is "the most important configuration artifact"**: durable team standards — repo layout, build/test commands, conventions, verification methods. Files are injected root-to-leaf (global → repo root → subdirectory). Don't repeat durable rules in prompts; move them to AGENTS.md.
- **Plan mode** (`/plan` or Shift+Tab) for complex/ambiguous tasks; the PLANS.md cookbook pattern maintains a living plan document for multi-hour autonomous problem solving.
- **Verification**: "Codex produces higher-quality outputs when it can verify its work" — include repro steps, lint/pre-commit checks; use `/review` for PR-style review of diffs.
- **Reasoning-level selection** by task complexity (low for scoped edits, high/extra-high for reasoning-heavy work); speech dictation recommended for faster task communication.
- **MCP only when data lives outside the repo or changes frequently**; start with 1–2 high-value integrations. Package repeated prompts into Skills; promote stable skills into scheduled Automations. One thread per coherent task; subagents for bounded offloaded work.
- Anti-patterns called out: skipping planning on multi-step tasks, granting full permissions before understanding the workflow, and "treating Codex as requiring constant supervision."

### Cursor — Best practices for coding with agents

- **"The most impactful change you can make is planning before coding"** — plan mode researches the codebase and asks clarifying questions; plans are editable Markdown saved to `.cursor/plans/`. If implementation goes wrong, "instead of trying to fix it through follow-up prompts, go back to the plan."
- **Mental model**: treat the agent as "a smart, but low-context human developer" — success depends on giving it the context and tools a human would have.
- **Rules files** (`.cursor/rules/`): commands, style preferences, canonical file references; add rules only when you notice repeated mistakes; check into git.
- **Explicit TDD support**: write tests from input/output pairs first, confirm they fail, tell the agent you're doing TDD so it avoids mock implementations, instruct it not to modify tests, "keep iterating until all tests pass."
- **Parallel agents with automatic worktrees**; a distinctive recommendation is **model racing** — run several models on the same problem and pick the best result, which "significantly improves the final output."
- **Local runnability requirement**: "if it is hard for a human developer to test locally, it will also be hard for an agent."
- Cloud agents for drive-by bugs/refactors/test generation; local agents for interactive problem-solving.

## Practitioners

### Simon Willison (simonwillison.net)

- **"Vibe engineering"** (Oct 2025, https://simonwillison.net/2025/Oct/7/vibe-engineering/): vibe coding = "fast, loose and irresponsible... no attention paid to how the code actually works"; the opposite end is seasoned professionals "proudly and confidently accountable" for the software. His list of skills agents *reward*: automated testing ("with a robust test suite, agentic coding tools can fly"), advance planning, comprehensive documentation, strong version control (git bisect etc.), CI/preview automation, code-review proficiency, management-adjacent skills (clear instructions, context, actionable feedback), manual QA, research skill, outsourcing judgment, and estimation. Core insight: "AI tools amplify existing expertise." Feb 2026 update: "agentic engineering" is winning as the term.
- **"Embracing the parallel coding agent lifestyle"** (Oct 2025, https://simonwillison.net/2025/Oct/5/parallel-coding-agents/): parallelize research/POCs, "how does this system work" documentation, low-stakes maintenance, and carefully specified work; "the natural bottleneck on all of this is how fast I can review the results." YOLO mode only for low-risk tasks; `/tmp` checkouts over worktrees for himself; mixes Claude Code, Codex CLI/Cloud, Copilot agent, Jules.
- **Agentic Engineering Patterns** (guide launched Feb 2026, https://simonwillison.net/guides/agentic-engineering-patterns/): a living not-quite-book. Published chapters include "Writing code is cheap now," "Hoard things you know how to do," anti-patterns (don't share unreviewed AI code with collaborators), subagents (parallel + specialist), red/green TDD, "first run the tests," agentic manual testing via browser automation, and linear code walkthroughs for understanding.

### Armin Ronacher (lucumr.pocoo.org)

- **"Agentic Coding Recommendations"** (Jun 2025, https://lucumr.pocoo.org/2025/6/12/agentic-coding/): runs Claude Code with `--dangerously-skip-permissions` (in isolation); optimizes the *codebase* for agents — Go over Python for backends (simplicity, fast builds, test caching; "Go is sloppy" in a good way), plain SQL, long descriptive function names, no clever patterns, no inheritance, write code instead of adding dependencies ("have the agent do the dumbest possible thing that will work"). Tooling: everything in a Makefile, sub-5-second builds, protect against double-spawned dev servers, log everything to files so agents can self-diagnose. MCP "only when alternatives are unreliable; prefer simple script tools."
- **"Agentic Coding Things That Didn't Work"** (Jul 2025, https://lucumr.pocoo.org/2025/7/30/things-that-didnt-work/): slash commands (never became muscle memory), hooks ("guides through denies don't work in yolo mode"), print mode (unreliable), sub-tasks/sub-agents (poor outside investigation). What works: speech-to-text ("talking to the machine means you're more likely to share more about what you want"), manual context provision, reusable prompt snippets. Rule: only automate what you do regularly; delete failed automations promptly.
- **2026 posture**: uses Pi, a deliberately minimal agent ("Pi: The Minimal Agent," Jan 2026), almost exclusively. **"The Coming Loop"** (Jun 2026, https://lucumr.pocoo.org/2026/6/23/the-coming-loop/) describes the outer harness loop (queue → attempt → harness decides: continue session, inject message, fresh session, or reroute) but admits limited success with hands-off loops "for code he cares about"; models still produce "overly defensive, complex code." Loops shine for short-shelf-life work: porting, performance exploration, security research. He insists on being able to explain his systems without asking an AI.

### Mitchell Hashimoto (mitchellh.com, Ghostty)

- **"Vibing a Non-Trivial Ghostty Feature"** (https://mitchellh.com/writing/non-trivial-vibing): human-driven architecture sketch first, then interactive plan creation with an agent ("a really important first-step for anything non-trivial"); incremental scoped prompts (UI before backend; scaffolding with TODO comments for the agent to "fill in the blank"); ends sessions with "what am I missing?" passes. Reads and understands **all** generated code: "I'm not shipping code I don't understand." Regularly throws away agent output; does substantial manual polish. Delegates: styling iteration, test/simulation generation, filling scaffolds, build fixes during breaks. Keeps: core architecture, view-model restructuring, fundamental bugs, final review. Economics from the post: 16 Amp sessions, ~$16, ~8 hours over 3 days. Lessons: clean architecture dramatically improves agent performance; smaller chunks are easier to review; periodic "cleanup sessions" prevent the "slop zone."
- Runs **model competitions**: multiple checkouts (ghostty, ghostty2, ...) with different models/agents given the same prompt, keeping the best (Zed "Agentic Engineering in Action" session, Fragmented podcast #310). Positions agents as junior/mid-level implementers whose output needs review and follow-ups to reach senior quality.

### Peter Steinberger (steipete.me)

- **"Just Talk To It"** (Oct 2025, https://steipete.me/posts/just-talk-to-it): agents write "pretty much 100%" of his code. Runs 3–8 agents in parallel in a 3x3 terminal grid — **mostly in the same folder, having abandoned worktrees** because they slow testing (one dev server, click through multiple changes at once). Thinks in "blast radius": how many files a change touches determines whether parallel work is safe. Prompts are short — "1–2 sentences + an image"; "at least 50% of my prompts contain a screenshot"; voice input via Wispr Flow.
- **Contrarian takes**: MCP is mostly "something for the marketing department" — CLIs are superior with zero context tax; subagents are "rebranded subtasks" — separate terminal panes give "complete control and visibility over the context I engineer"; spec-driven development is "the old way of thinking"; RAG is unnecessary ("GPT-5 is so good at searching you don't need a separate vector index"); custom agent frameworks have "no moat."
- **AGENTS.md**: ~800 lines of accumulated "scar tissue" (symlinked as claude.md) — git rules for multi-agent coordination, product naming, React patterns, testing strategy, ast-grep lint rules. Notes prompting styles differ per model: for GPT-5, drop "SCREAMING ALL-CAPS" and "use words like a human."
- **Quality**: ~20% of time on refactoring, entirely agent-executed; tests written right after features in the same context; `jscpd`/`knip`/eslint tooling; agents make atomic per-agent commits. Tricks: queue continue messages, trigger words ("take your time," "comprehensive"), ask for intent-preserving comments. Final philosophy: "Just talk to it. Play with it. Develop intuition." In 2026 he built OpenClaw (viral personal-agent project; Lex Fridman #491), extending the same philosophy beyond coding.

### Addy Osmani (addyosmani.com, "Beyond Vibe Coding")

- Book: *Beyond Vibe Coding* (O'Reilly, https://beyond.addy.ie/) — framework of two dimensions (developer proficiency × AI abstraction level); core teachings: formulate clear goals and constraints, review critically, integrate coherently; "the quality of AI output is directly proportional to the quality and relevance of the context provided."
- **"The 80% Problem in Agentic Coding"** (2026, https://addyo.substack.com/p/the-80-problem-in-agentic-coding): agents reach 80% but the last 20% is *qualitatively different* — conceptual failures (faulty assumptions, abstraction bloat, dead code) rather than syntax bugs. Coins **"comprehension debt"**: when generation outpaces your reading comprehension you shift from engineering to rubber-stamping. Successful engineers invert ratios: ~70% problem definition + verification strategy, ~30% execution. Named patterns: declarative communication (success criteria and test cases, not implementation steps), agent-first drafts with **fresh-context self-review** before human review, test-first, automated verification at every step, deliberate rotation between AI-assisted and manual coding to maintain fundamentals. Data points he cites: only 48% consistently review AI code before committing; 38% say AI code review takes *more* effort.
- 2026 posts ("Agentic Engineering," "Conductors to Orchestrators," "Agent Harness Engineering," "Agentic Code Review"): the engineer's role moves implementer → conductor → orchestrator; "the hard part of engineering moved from writing code to deciding whether to trust it, which makes review the most leveraged skill in software right now"; "the single biggest differentiator between agentic engineering and vibe coding is testing."

### Drew Breunig (dbreunig.com)

- **"10 Lessons for Agentic Coding"** (May 2026, https://www.dbreunig.com/2026/05/04/10-lessons-for-agentic-coding.html):
    1. Implement to learn — writing code surfaces decisions and improves the spec.
    2. Rebuild often — cheap code makes rebuild-to-explore viable.
    3. Invest in end-to-end tests — behavioral contracts "that grant us the freedom to rebuild and reimplement."
    4. Document intent — code encodes methods, tests encode goals, neither captures *why*.
    5. Keep specs in sync — a frozen pre-work spec "fails to capture learnings during implementation."
    6. Find the hard stuff — "the hard work is where the value is" (design, performance, security, architecture).
    7. Automate everything that's easy.
    8. Develop your taste — domain expertise and user understanding substitute for slow external feedback.
    9. Agents amplify experience — the right terms/framing/specificity cut wasted exploration.
    10. Code is cheap, but maintenance, support, and security aren't — agentic code is "free as in puppies."
- Related: "The Problem is Prompt Debt" (Jun 2026) and "The 2nd Phase of Agentic Development" (Apr 2026) extend the spec/intent-maintenance theme.

### Boris Cherny (Claude Code creator)

From his widely shared setup thread (X/Threads, late 2025) and follow-ups — self-described as "surprisingly vanilla":

- **Most sessions start in plan mode** (Shift+Tab twice): "I will use Plan mode, and go back and forth with Claude until I like its plan. From there, I switch into auto-accept edits mode and Claude can usually 1-shot it. A good plan is really important!" He edits plans inline in his editor, adding notes that correct assumptions and inject domain knowledge; never lets Claude code before approving a written plan.
- Runs ~5 parallel Claudes in numbered terminal tabs, plus worktrees for isolation, with system notifications when a session needs input.
- Uses the strongest model (Opus) with thinking — "less steering and better tool use make it faster end-to-end than smaller models."
- **Team-maintained CLAUDE.md** checked into git: every Claude mistake gets documented so it doesn't recur; PR reviewers tag @.claude to update it via GitHub Action.
- Slash commands in `.claude/commands/` for every high-frequency inner loop (e.g. `/commit-push-pr` daily); subagents for common per-PR workflows and verification; a PostToolUse hook runs the formatter after each edit; pre-allowed safe permissions (e.g. `Bash(git log *)`).
- Estimates the verification loop (tests/feedback the agent can iterate against) gives a 2–3x quality improvement.

### Jesse Vincent (blog.fsck.com, Superpowers)

- **"Superpowers: How I'm using coding agents in October 2025"** (https://blog.fsck.com/2025/10/09/superpowers/) and the resulting plugin (most-recommended skills framework of 2026, 170k+ GitHub stars): an enforced pipeline — brainstorm → written plan (agreement required) → git worktree → subagent-driven implementation with **RED/GREEN TDD** ("writing a failing test, implementing only enough code to make that test pass") → fresh-agent code review → finish (PR or merge). "The workflow is the skills, in order."
- Skills are reusable markdown instruction files, self-improving (a skill teaches Claude to write skills), pressure-tested against simulated subagents; he found Cialdini persuasion principles (authority, commitment, social proof) measurably improve agent compliance with process.
- Also credited by Willison for the architect-agent pattern: one agent iterates on a plan, fresh instances review and implement it.

### Others repeatedly cited

- **Thorsten Ball** (ampcode.com): "How to Build an Agent" (Apr 2025) — a working code-editing agent in ~300 lines of Go; "an agent is an LLM, a loop, and enough tokens... There is no moat." The canonical demystification that shaped how practitioners think about harnesses; his "Raising an Agent" podcast continued the theme at Amp.
- **Kenton Varda** (Cloudflare): built the production `workers-oauth-provider` OAuth 2.1 library "mostly with Claude" in days rather than weeks/months, publishing every prompt in the commit history. A former skeptic; the team "thoroughly reviewed every line" with security-grade attention and hand-fixed bugs Claude couldn't resolve — the flagship existence proof that security-critical code + agents works *with* rigorous review.

## Cross-cutting patterns

- **AGENTS.md / CLAUDE.md files** — universal, with a shared philosophy: short, high-signal, continuously pruned, checked into git, updated whenever the agent repeats a mistake ("scar tissue" — Steinberger; team-contributed via PR reviews — Cherny; "would removing this cause mistakes? If not, cut it" — Anthropic; add rules only on repeated mistakes — Cursor). Contents: build/test commands, deviations from default conventions, repo etiquette, environment quirks. Anti-pattern: long files whose rules get ignored. (Steinberger's 800-line file is the notable outlier, though it is agent-written and agent-consumed.)
- **Plan-then-implement** — the single most institutionalized pattern: Anthropic's Explore/Plan/Code/Commit, Cursor's plan mode + `.cursor/plans/`, Codex's `/plan` + PLANS.md, Cherny's plan-mode-by-default, Hashimoto's interactive plan step, Vincent's brainstorm→plan gate. Shared nuance: plans are *editable artifacts* the human marks up before execution, and everyone exempts trivially scoped tasks. Breunig adds the maintenance corollary: keep the spec in sync as implementation teaches you things.
- **Small, verifiable tasks with closed loops** — give the agent a pass/fail signal it can run itself (tests, builds, linters, screenshot diffs); demand evidence, not claims. TDD specifically is endorsed by Cursor (explicit TDD instructions), Willison (red/green chapter), Vincent (enforced RED/GREEN), Osmani (test-first pattern), and Anthropic (writer/tester session split).
- **Code review of agent output** — three tiers in practice: machine review first (fresh-context subagent or `/review`; Anthropic warns to instruct reviewers to report only correctness-relevant gaps lest they invent findings), then human review as the throughput bottleneck (Willison), with Osmani naming the failure mode (comprehension debt / rubber-stamping) and Hashimoto/Varda anchoring the strict end (read every line of what ships).
- **Git hygiene** — frequent atomic commits (often agent-made), worktrees for parallel isolation (Cherny, Cursor, Vincent, Hashimoto's multi-checkout races) though not universal (Steinberger abandoned them; Willison prefers /tmp checkouts), checkpoints/rewind as intra-session undo, and git history as context (Anthropic's "look through the git history"; Varda's published prompt history).
- **Parallel agents** — mainstream but bounded by review bandwidth. Variants: task parallelism across worktrees (Cherny ~5, Steinberger 3–8), model racing on the same prompt (Hashimoto, Cursor), and role parallelism (writer/reviewer, architect/implementer). Willison's filter for what to parallelize: research, POCs, low-stakes maintenance, and precisely specified work only.
- **Prompting style** — converged advice: outcome + context + constraints + done-when (Codex's four elements); point at files and examples rather than describing them; screenshots are high-bandwidth (Steinberger: 50% of prompts). Precision is favored over vibes for anything that will be kept, but reverse-prompting (agent interviews you — Anthropic; "give me a few options" — Steinberger) and deliberately vague exploratory prompts have a place.
- **Voice input** — a real minority-mainstream pattern: Ronacher (speech-to-text makes you share more context), Steinberger (Wispr Flow), OpenAI (dictation in the Codex app).
- **Cost/model selection** — two camps: strongest-model-by-default because it needs less steering and is faster end-to-end (Cherny/Opus; Steinberger "mid" reasoning as the sweet spot), vs cheaper-model pragmatism (Ronacher on Sonnet in 2025). Codex formalizes reasoning-level selection per task. Subscriptions over API pricing for heavy users (Steinberger: ~$1k/month for 4 subscriptions). Hashimoto's data point: non-trivial feature for ~$16.
- **When NOT to delegate** — novel architecture and core design (Hashimoto), the "hard stuff" that constitutes the value (Breunig), long-lived code you must be able to explain (Ronacher), security-critical logic without line-by-line review (Varda), code you can't verify (Anthropic: "if you can't verify it, don't ship it"), and anything arriving faster than you can comprehend (Osmani).

## Disagreements

- **Spec-driven vs conversational.** Cherny ("never write code before an approved written plan"), Vincent (enforced pipeline), and vendor plan modes vs Steinberger ("that's the old way of thinking... just talk to it," 1–2 sentence prompts, deliberate under-specification for UI work). Breunig splits the difference: specs matter but as living documents, and implementation should feed back into them.
- **Subagents/multi-agent.** Anthropic's docs and Trends Report push subagents and agent teams as the standard pattern; Vincent builds his whole framework on them. Ronacher found sub-tasks/sub-agents poor outside investigation; Steinberger calls them "rebranded subtasks" and prefers visible terminal panes for full context control.
- **Read every line?** Hashimoto: "I'm not shipping code I don't understand"; Varda's team reviewed every line of the OAuth library. Steinberger ships agent-written code at volume with tool-assisted quality gates rather than exhaustive reading; the delegation-gap data suggests most practitioners sit uncomfortably between. Osmani frames the stakes (comprehension debt) without resolving them.
- **Worktrees.** Recommended by Anthropic, Cursor, Vincent, used by Cherny — rejected by Steinberger (slows testing; same-folder + blast-radius thinking) and sidestepped by Willison (/tmp checkouts).
- **MCP.** Vendors ship it but hedge (Anthropic: CLIs are most context-efficient; OpenAI: only for out-of-repo data). Steinberger is bluntly negative ("marketing checkbox"); Ronacher prefers simple scripts. The practitioner consensus tilts CLI-first, MCP-when-necessary.
- **Autonomy / outer loops.** The Trends Report and Osmani describe an inexorable move to orchestration of long-running agents; Ronacher — who *builds* harnesses — reports hands-off loops still fail for code he cares about in mid-2026, and warns of cognitive dependency. Willison confines YOLO-mode autonomy to low-risk tasks.
- **Slash commands & hooks.** Cherny: essential daily automation. Ronacher: tried both, deleted both ("never became muscle memory"; hooks can't steer in yolo mode). The reconciliation most cite: automate only your own genuinely repeated loops.
- **Custom harnesses/frameworks.** Vincent's Superpowers thrives as a shared methodology layer; Steinberger argues custom agent frameworks have "no moat" and the first-party agents will absorb everything; Ball's "there is no moat" cuts both ways — harnesses are easy to build *and* easy to replace.

## Key takeaways

1. The craft has stabilized around a loop: **context-curate → plan (editable artifact) → small verifiable task → agent-run verification → fresh-context review → commit**, with instruction files as the compounding memory layer.
2. **Verification design is the highest-leverage act** — every vendor and practitioner independently converged on "give the agent a check it can run"; Cherny puts its value at 2–3x quality.
3. **Human review is the throughput ceiling and the main unresolved tension** — from Hashimoto's read-everything to Steinberger's trust-the-gates, with "comprehension debt" naming the cost of getting it wrong.
4. **Expertise amplification, not replacement**, is the empirical reality: domain competence (not coding skill) predicts success; experts delegate bigger chunks; the delegation gap (60% AI-involved work, 0–20% fully delegable) persists by design.
5. **Simplicity keeps winning**: short prompts pointing at real artifacts, CLIs over MCP, lean instruction files, minimal agents (Pi), 300-line harnesses — elaborate scaffolding repeatedly loses to "just talk to it" plus good engineering fundamentals.
6. Practices are **model- and person-specific and decay fast**: Ronacher's deleted automations, Steinberger's per-model prompting styles, and Anthropic's own "develop your intuition" closing all warn against cargo-culting any fixed playbook — including this one.

## Sources

- Anthropic, Best practices for Claude Code — https://code.claude.com/docs/en/best-practices (successor to https://www.anthropic.com/engineering/claude-code-best-practices)
- Anthropic, How Claude Code is used in practice — https://www.anthropic.com/research/claude-code-expertise
- Anthropic, 2026 Agentic Coding Trends Report — https://resources.anthropic.com/2026-agentic-coding-trends-report (summary details via https://byteiota.com/anthropics-2026-agentic-coding-report-8-trends-now/)
- OpenAI, Codex best practices — https://developers.openai.com/codex/learn/best-practices ; AGENTS.md guide — https://developers.openai.com/codex/guides/agents-md ; PLANS.md cookbook — https://developers.openai.com/cookbook/articles/codex_exec_plans
- Cursor, Best practices for coding with agents — https://cursor.com/blog/agent-best-practices
- Simon Willison, Vibe engineering — https://simonwillison.net/2025/Oct/7/vibe-engineering/ ; Embracing the parallel coding agent lifestyle — https://simonwillison.net/2025/Oct/5/parallel-coding-agents/ ; Agentic Engineering Patterns — https://simonwillison.net/guides/agentic-engineering-patterns/
- Armin Ronacher, Agentic Coding Recommendations — https://lucumr.pocoo.org/2025/6/12/agentic-coding/ ; Things That Didn't Work — https://lucumr.pocoo.org/2025/7/30/things-that-didnt-work/ ; The Coming Loop — https://lucumr.pocoo.org/2026/6/23/the-coming-loop/ ; Pi — https://lucumr.pocoo.org/2026/1/31/pi/
- Mitchell Hashimoto, Vibing a Non-Trivial Ghostty Feature — https://mitchellh.com/writing/non-trivial-vibing ; Zed, Agentic Engineering in Action — https://zed.dev/blog/agentic-engineering-with-mitchell-hashimoto
- Peter Steinberger, Just Talk To It — https://steipete.me/posts/just-talk-to-it
- Addy Osmani, Beyond Vibe Coding — https://beyond.addy.ie/ ; The 80% Problem — https://addyo.substack.com/p/the-80-problem-in-agentic-coding ; Agentic Engineering — https://addyosmani.com/blog/agentic-engineering/ ; Conductors to Orchestrators — https://addyosmani.com/blog/future-agentic-coding/
- Drew Breunig, 10 Lessons for Agentic Coding — https://www.dbreunig.com/2026/05/04/10-lessons-for-agentic-coding.html ; The Problem is Prompt Debt — https://www.dbreunig.com/2026/06/22/the-problem-is-prompt-debt.html
- Boris Cherny setup thread — https://x.com/bcherny/status/2007179832300581177 (details corroborated via https://github.com/onmyway133/blog/issues/1026 and Threads posts)
- Jesse Vincent, Superpowers — https://blog.fsck.com/2025/10/09/superpowers/
- Thorsten Ball, How to Build an Agent — https://ampcode.com/notes/how-to-build-an-agent
- Kenton Varda / Cloudflare workers-oauth-provider — https://github.com/cloudflare/workers-oauth-provider ; quote — https://simonwillison.net/2025/Jun/2/kenton-varda/
