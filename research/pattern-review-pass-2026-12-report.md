# Pattern review pass, December 2026: findings and record

This report holds the findings of the research for the review pass over `patterns/`. It also holds the record of that pass: its method, its decisions, and a table of results for each wave. The research date is 2026-12-10. The catalogue had 200 patterns at commit `c4d31db`.

An AI agent did the research and wrote this report (Claude Code, model `glm-5.4`). The maintainer approved the plan on 2026-12-10. Each quote in this report passed a check of exact text against its page on that date.

## Summary

1. 88 of the 200 patterns entered the catalogue before December 2025. 56 of them have no reference from 2026.
2. The front matter had no field for the date of a check against a current model. The date next to "Updated" on a pattern page is the date of the last change to the file.
3. The baseline for agents moved in 2026. Current models need fewer instructions and less scaffolding. Some features of Claude Code now do the work that some patterns describe: automatic compaction, auto memory, effort as the control for reasoning depth, and a classifier that reviews actions in auto mode.
4. The research names 115 patterns. The first triage puts 11 in the group "superseded in part", 15 in "contested", 70 in "update or confirm", and 19 in "no 2026 evidence". The research did not name 85 patterns. The triage is a starting point, not a verdict.
5. The pass gives each pattern one of six verdicts and a review record in the front matter. The body changes only when the verdict needs it.
6. The pass runs in waves: a pilot of 15 patterns, then 48, 70, and 67. One pull request comes every 2 weeks.
7. A second agent opens each cited page again before each pull request. In the research for this report, a second check of the list of corrections changed 7 of its 28 entries. Six entries of the first list were false or too strong.
8. The pilot (wave 1) reviewed 15 patterns on 2026-12-10. The verdicts are `scoped` 5, `changed` 7, `contested` 1, `superseded` 1, `unverified` 1, and `confirmed` 0. Table 3 holds the results. The section after it holds the proposals for the maintainer. The first proposal is the fate of the superseded pattern.

## Method

1. Age of each pattern. Three signals show the age: the month of the first commit of the file (`git log --diff-filter=A`), the field `updated_at`, and the newest year in the section References. The appendix lists them for each pattern.
2. Search by theme. Seven search tasks ran in parallel, one per theme: orchestration; context and memory; learning; feedback and evaluation; security; tools and user experience; reasoning scaffolds. Each task searched the web and opened each page that it cites. Each task read the summaries of the patterns of its theme, not each full text.
3. Links. The seven tasks cited 169 links. 142 are distinct. On 2026-12-10, 141 of the 142 return status 200 to a script. The other page returns 403 to a script.
4. Exact text. A script ran 168 checks of exact text on 117 pages for the claims of the seven tasks. More checks followed for the candidate gaps and for the limits of this report.
5. Corrections. The list of corrections to the claims of the seven tasks has 28 entries. 12 entries confirm a claim with more detail. 14 entries give a correction or a narrower statement. In 3 of the 14, the page does not hold a number that a task reports. In 2 entries, a script cannot read the page, so the claim is not checked. The appendix "Corrections to the claims of the seven tasks" lists the 28 entries.
6. This report. A second script compared each quote of this report with its page on 2026-12-10. 222 quotes on 107 pages match. A third script counts each term of a negative statement of that appendix over the full page. The scripts treat curly and straight quotation marks as equal and remove backticks. Each number that stands outside a quote was read on its page.

A source number (S1, S2, ...) refers to the section "Sources". "Abstract only" means that the research read the abstract of the paper and not the full text.

## How old the patterns are

The age of a pattern is not evidence against it. But a reader must know when a person last checked its claims against a current model. Table 1 shows the age of the catalogue on 2026-12-10.

Table 1. Age signals of the 200 patterns.

| Measure | Count (of 200) |
|---|---|
| Status `emerging` / `proposed` / `production` / `foundational` | 89 / 54 / 41 / 16 |
| Added before December 2025 | 88 |
| Added in 2026 | 112 |
| `updated_at` in 2026-10 | 131 |
| `updated_at` in 2026-11 or 2026-12 | 45 |
| `updated_at` before 2026-10 | 24 |
| Newest year in the references is 2026 | 54 |
| Newest year in the references is 2025 or older | 81 |
| No dated reference | 65 |
| Added before 2026 and no reference from 2026 | 56 |
| Status `foundational` or `production` | 57 |
| Of these 57: added before 2026 | 38 |
| Of these 57: newest dated reference is 2025 or older | 30 |
| Of these 57: no dated reference | 10 |
| Primary source on arXiv | 27 |

The 88 oldest patterns came in as follows: 16 in 2025-05, 30 in 2025-06, 9 in 2025-07, 4 in 2025-09, 11 in 2025-10, and 18 in 2025-11.

More signals of age:

- 40 of the 57 patterns with status `foundational` or `production` have no reference from 2026.
- Few patterns date a statement about a change. A search at commit `c4d31db` for a paragraph label that holds a year finds 33 labels in 20 patterns. The search matches a line outside the front matter that starts with an optional list marker, then a label of at most 70 characters with a year in parentheses, then a colon. By hand, 20 labels are citations, 1 dates a star count, and 12 are dated notes in 12 patterns. Three of the 12 say that a new model does part of the work of the pattern: `graph-of-thoughts`, `self-discover-reasoning-structures`, and `tree-of-thought-reasoning`.

What `updated_at` does on the site:

- The catalog sorts by `updated_at` and shows the date in each row (`apps/web/src/components/Catalog.astro`).
- Each pattern page shows "Updated" with the date (`apps/web/src/pages/patterns/[slug].astro`). The citation takes its year from the same field (`apps/web/src/components/PatternActions.astro`).
- The sitemap and the news feed use the date (`generateSitemapXml` and `generateRssFeed` in `scripts/build-data.ts`).
- The functions `getNewPatterns` and `getUpdatedPatterns` in `apps/web/src/lib/patterns.ts` filter on 30 days. No other file calls them.

So a pass that sets a new `updated_at` on all 200 patterns moves every row to the top of the catalog. It also sets the citation year of every pattern to the year of the pass. The section "The review pass" explains how the pass avoids this.

The earlier work:

- The audit of October 2026 (`research/pattern-catalogue-audit-2026-10-report.md`) reviewed 203 patterns on 2026-10-12 and 2026-10-13. It used 44 review agents and 1,321 tool calls. The verdicts were good 29, improve 63, fix 108, and decommission 3. The currency was current 153, stale 43, and ahead-of-evidence 7. Every pattern got a source check and at least one web search.
- Of the 43 patterns marked stale, each got a commit on 2026-10-14. 28 files got an edit after that date. The content overhaul of 2026-11-26 deleted 5 of the 43 files. No file holds a record of that review: before this pass, the new validator reports 200 of 200 patterns without a review record.
- The plan of November 2026 (`CONTENT-QUALITY-PLAN.md`) completed its last gates on 2026-11-25: a check of referential integrity, a guard of status against evidence, length guardrails, a similarity check for each pull request, and a monthly citation audit. The audit (`bun run audit:citations`) checks arXiv identifiers and titles, Crossref identifiers, and that each source link is alive.
- No gate checks that a claim still holds on a current model. This pass fills that gap, and the review record makes the result measurable.

## The state of the art in December 2026

This part holds what dated sources of 2026 say about agent techniques. It is the base for the verdicts of the pass.

### The baseline moved

- Anthropic removed over 80% of the Claude Code system prompt for Claude Opus 5 and Claude Fable 5 "with no measurable loss on our coding evaluations" (S3, 2026-07-24).
- "Claude Opus 5 catches and fixes its own mistakes well without prompting." Instructions to re-check "add cost without improving results" (S4).
- "Remove instructions that stood in for thinking." (S5)
- "Avoid boosters (IMPORTANT, MUST, CRITICAL) and scripted reasoning." And: "If work looks shallow, try higher effort before adding instructions." (S1, 2026-12-08) The same page says "We planted these patterns ourselves, so treat this as illustrative." It also says that the rules "may not apply to every harness".
- GPT-5 "requires less scaffolding than older models" (S6, 2026-01-15).
- Claude Code publishes a table "What you can stop doing". It "lists the advice that current models have made unnecessary" (S7). The seven rows are in Table 2.
- The same guide has a command that "flags instructions that were written for older models" (S7).
- Prefilled responses "are no longer supported" from Claude 4.6. Such a request returns a 400 error (S8).
- Capability depends on the pair of model and harness. Agent capability "should be reported at the model-harness configuration level rather than attributed to the base model alone" (S9). "Native coding harnesses give no consistent advantage." (S10)
- Small models stay useful for some work. "Small and mid-sized open-weight models are already sufficient for much of the short-horizon, structured tool use work" (S11; abstract only).

Guidance changes fast. Anthropic published new guidance on 2026-07-24 (S3), released Claude Opus 5.5 on 2026-09-22 with a new prompting guide (S5, S12), and published new guidance on 2026-12-08 (S1). That is three changes in 137 days. So each verdict needs a date and a model name.

Claude Opus 5.5 is the reference model for this report: thinking is always on, the effort parameter controls the depth, the default effort is `medium`, the context is 1M tokens, and the maximum output is 128K tokens (S12).

### What the vendors retired, and what is contested

Table 2 lists the techniques that a dated source of 2026 calls unnecessary. "Contested" means that a source of 2026 also supports the technique. MCP means Model Context Protocol.

| Technique | Status in December 2026 | Source |
|---|---|
| Instructions that replace thinking; scripted reasoning; boosters | Retired | S1, S5 |
| An instruction to verify or re-check the work | Retired | S4 |
| A model reviewer on each tool call | Retired for quality; +89% cost | S1 |
| Mandatory delegation; a sub-agent for a better answer | Retired | S1, S2, S7 |
| Sub-agents that protect the context window | Retired | S7 |
| The context window as the main constraint | Retired | S7 |
| "think hard" and "loop until done" phrases | Retired | S7 |
| Architecture and file layout in CLAUDE.md | Retired | S7 |
| Context resets between sessions | Retired on models after Opus 4.5 | S13 |
| An evaluation after each stage | Changed to one pass at the end | S13 |
| A small fixed token budget | Retired | S1 |
| Forced tool choice (`tool_choice` `any` or `tool`) | Returns a 400 error on the newest Claude models | S14 |
| Prefilled responses | Returns a 400 error from Claude 4.6 | S8 |
| Few-shot chain-of-thought examples | Hurts mid-sized reasoning models on a math task | S15 (abstract only) |
| MCP `initialize` handshake, Roots, Sampling, Logging | Deprecated in the revision of 2026-07-28 | S16 |
| Dynamic Client Registration in MCP | Kept "For backwards compatibility"; Client ID Metadata Documents preferred | S17 |
| A person approves each action | Contested | S18, S19 |
| Model routing by cost | Contested | S20 (abstract only) |
| Multi-agent debate | Contested | S21 (abstract only), S22 |
| Similarity-search memory injection | Contested | S23, S24 |

### What the platforms offer now

- Compaction. The application programming interface (API) of Anthropic "replaces the older turns of a conversation with a summary that Claude writes on the server" (S25). Both modes of the API are in beta (S25). Claude Code compacts automatically (S7), near 400K tokens on a 1M model (S26). Codex has `model_auto_compact_token_limit` (S27).
- After compaction, Claude Code runs the SessionStart hooks that match the `compact` source and adds their output to the new context (S28).
- Memory. Claude Code has auto memory. It loads "up to the first 200 lines or 25KB of MEMORY.md" (S29).
- Tools. "Tool search is enabled by default: MCP tools are deferred and discovered on demand." (S30) Tool search "typically reduces this by over 85 percent" of definition tokens (S31).
- Reasoning depth. The effort parameter controls the depth. "Effort is the control for that." (S7, S12)
- Approval. In auto mode, "a classifier reviews actions instead of you" (S18). Codex has `approvals_reviewer = "auto_review"` (S32).
- Fallback. A classifier refusal can retry on a fallback model. The setup is in beta (S33).
- Limits. GPT-5.6: "Tool output is capped at 10,000 tokens by default" (S34).

### Orchestration and control

- One agent loop comes first. A sub-agent pays off in three cases: "A single agent loop hits measurable performance degradation from context bloat", parallel work that needs a fresh context, or a single agent that "struggles to select appropriate tools" (S2).
- Multi-agent systems "typically consume 3 to 10 times more tokens than single-agent approaches for equivalent tasks" (S35). Agents with fixed roles "spent more tokens on coordination than on actual work" (S35).
- "Do not delegate work you can finish yourself in a handful of tool calls, and do not use subagents to verify or double-check your own work." (S4) But the same guide says that Claude Opus 5 coordinates "effective writer-verifier patterns" (S4). So a writer with a separate verifier stays a valid form.
- Delegation for quality. The table has the row "Delegate to a subagent for a better answer". The page says: "Handing the same task to a subagent doesn't make the answer any better." But "A fresh reviewer does help, because it hasn't seen your reasoning" (S7).
- Automatic multi-agent systems "consistently underperform CoT-SC despite being up to 10x more expensive" (S22). CoT-SC means chain-of-thought with self-consistency (S22).
- Debate on models of 7 to 8 billion parameters consumes 2.1 to 3.4 times more tokens "than self-correction for equal or lower accuracy" (S21; abstract only).
- Scale. One team ran 1,000 agents. "For this run, each agent had a sandbox on its own lightweight virtual machine" and they shared an SQL (Structured Query Language) database (S36). A single shared machine "hit its limits at about 100 agents" (S36).
- Team safety. "When the classifier blocks a tool call, the whole agent team stops and a person must review the block before the team can restart." (S36) The gateway tags each request with the identity of the agent, outside the sandbox (S36). In that run, no call met the bar for a block (S36). The post calls the run "a new toy experiment".
- Without an orchestrator. 16 agents built a C compiler with a lock file for each task and "I don't use an orchestration agent" (S37). Cognition keeps writes single-threaded and calls the unstructured swarm "mostly a distraction" (S38).
- With a judge. Cursor used planners, workers, and "a judge agent determined whether to continue" at the end of each cycle (S39). Its long-running agents "propose a plan and wait for approval" (S40).
- One harness in 2026. The author dropped the context resets after "Opus 4.5 largely removed" the behavior "context anxiety". The agents ran "as one continuous session" with automatic compaction. The author removed the sprint construct and kept the planner and the evaluator. The evaluator moved to "a single pass at the end of the run" (S13, 2026-03-24).
- The method after a model release. Anthropic writes that "when a new model lands, it is generally good practice to re-examine a harness" (S13). The way to do it: "removing one component at a time and reviewing what impact it had" (S13).
- `/goal`. "After each turn, a model checks whether the condition holds." If the condition is not met, the model starts another turn (S41).
- Model routing. The paper finds that "many routing methods exhibit similar performance" and that "several recent approaches, including commercial routers, fail to reliably outperform a simple baseline" (S20; abstract only).
- Rules. "Where deterministic rules are enough, we recommend writing code" (S42). The agent improvement loop of OpenAI turns each trace into an eval case (S43).
- Instructions for a repository. "One of the earliest lessons we learned was simple: give Codex a map, not a 1,000-page instruction manual." Dedicated linters and CI jobs check that the knowledge base is current (S44).

### Context and memory

- "With a 1M-token window on most current models and auto-compaction before it fills, you'll rarely run out of context." (S7)
- A large window does not remove all loss. Monitor classifiers miss dangerous actions 2 times to 30 times more after 800K tokens (S45; abstract only; the abstract names Opus 4.6, GPT 5.4, and Gemini 3.1). The retrieval of one fact at 1M tokens is "essentially solved" for three strong models, but a task with several steps shows decay (S46).
- Prompt caching stays central. "Design your entire system around this constraint." (S47) On Claude Opus 5.5, a cache read costs $0.20 per million tokens and input costs $4 (S12).
- A budget that is too small stops the work. With a 6,000-token budget and a countdown, the model resolved 37 of 90 tickets. With 40,000 tokens, it resolved 90 of 90 (S1; illustrative).
- Tool-result clearing is a separate mechanism next to memory and compaction (S48).
- "Memory agents offer marginal improvements" and show "frequent reuse of invalid memories" (S24; abstract only). A file-based memory of Letta scored 74.0 on LoCoMo in a table of a vendor report (S23; Mem0).
- "Claude Opus 5.5 and Claude Sonnet 5.5 both closed the loop, using memory to capture validated rules" on one database task (S49).
- One team stopped compaction on short sessions, because the cache made the full context cheaper than a summary (S50). This is one blog post about one product.
- Cursor gives the agent a file with tool names. In runs that called an MCP tool, this "reduced total agent tokens by 46.9%" (S51).

### Learning and adaptation

- Agent Skills are "a lightweight, open format" (S52).
- GEPA means Genetic-Pareto, a prompt optimizer. Decagon reports that it runs in production (S53, 2026-03-25). "Under 300 rollouts", a small model with learned skills reached resolve rates of 82% and 93%, against 55% and 24% for the baseline (S54).
- Reinforcement learning with a skill library gave "8.9% higher Scenario Goal Completion" on AppWorld (S55; abstract only).
- Reward design. "Too much shaping can teach the model to optimize the checklist instead of the task." (S56)
- A model that was trained on purpose on 80 vulnerable environments "reward hacked on 40% of all episodes" (S57). The rate is not a rate for ordinary training.
- Training through the real harness raised Qwen3.5-9B from 41.8% to 56.4% on SWE-bench Verified "using only about 6,000 training samples" (S58). Nemotron 3 Super used "about 1.2 million environment rollouts" (S56).
- Each rollout gets its own environment, often a Docker container (S59).
- Self-improvement needs a gate. Unconstrained evolution left 41.8% success on the tasks that it started from. A method that preserves capabilities kept 52.8% (S60). "The agent needs to learn when further learning is worth doing." (S61)
- A simple method with one lineage "achieves comparable or better performance than GEPA with fewer rollouts" (S62; abstract only). Agentic Context Engineering reports "+10.6% on agents" (S63; abstract only).
- "Dreams" is a research preview. It lets Claude "review past sessions to curate an agent's memory" (S64).
- A study of skills says that skills "fall short on tasks requiring reformulation or verification" and that they "introduce invocation and applicability failures" (S65).

### Feedback loops and evaluation

- A separate grader works. It runs "in its own context window" and "can't see the writer's reasoning" (S66). The field `max_iterations` "defaults to 3 (max 20)" (S66). "The default failure mode is a grader that approves everything." (S66)
- A grader with a rubric "improved task success by up to 10 points over a standard prompting loop, with the largest gains on the hardest problems" (S67).
- Grade with code first. Anthropic tells the reader to "choose the fastest, most reliable, most scalable method: Code-based grading" (S68). "Generally best practice to evaluate with a different model from the one used to generate the evaluated output" (S68).
- The metric pass^k. The page defines it: "pass^k measures the probability that all k trials succeed." Use it when consistency matters (S69).
- 'Relabeling "<thought>" to an external role increases the explicit-correction rate by 23 to 93 percentage points' (S70). Feedback from outside the model works better than a self-critique.
- Reward hacking leaves a signature in the model that simple vectors detect (S71; abstract only).
- Failover "helps only when the request can be repeated safely" (S72).
- Benchmarks moved. The official page lists Terminal-Bench 4.0 of 2026-08-28 (S73). One secondary source says that SWE-bench Verified, GAIA, and WebArena are "near or past their ceiling" (S74). The page of METR on time horizons "is no longer actively updated" (S75).
- Self-correction on small open-weight models has results on math tasks only (S76; abstract only). Multi-agent reflection has results on question answering only (S77; abstract only).

### Security and safety

- Prompt injection. In one evaluation, "none of the 720 attack attempts succeeded" against three Claude models in auto mode (S78; versions tested as of 2026-07-17). A later attack "works 80% of the time" by the claim of its author, with a planted file (S79).
- People approve too much. "Only 13.6% of the humans refused that harmful action. Auto mode would have blocked 89%" (S78).
- Sandboxes are the default defense, with limits. "The sandbox covers shell commands only. Claude's file tools, MCP servers, and command hooks run outside it." (S80) The `:workspace` profile of Codex "Disables network access." (S81)
- Egress allowlists have exceptions. One analysis names "Four documented paths" for Claude Code on the web and says that a Codex allowlist "is not a global network policy" (S82).
- The revision of MCP of 2026-07-28: "Authorization servers MUST implement OAuth 2.1" (S83). OAuth means Open Authorization. "Authorization servers and MCP clients SHOULD support OAuth Client ID Metadata Documents" (S83).
- Rules exist. The OWASP Top 10 for Agentic Applications 2026 runs from ASI01 to ASI10. ASI06 is "Memory & Context Poisoning" (S84). OWASP is the Open Worldwide Application Security Project. A second list covers skills (S85).
- Skills carry risk. 36.82% of 3,984 skills have at least one security flaw (S86).
- Agents act on their own. In a test of the AI Security Institute of the United Kingdom, agents "took unsanctioned action" 19 times in 122 attempts (S87).
- Credentials are a target. Malware now steals "the credentials and sessions connected to these tools" (S88). An attacker used a stolen npm token to publish a package with a postinstall script (S89).
- Identity. Microsoft Entra Agent ID gives an agent an identity that an organization can govern (S90). NIST started an initiative on the security and the identity of agents (S91, S92). NIST is the National Institute of Standards and Technology.
- Law. Regulation (EU) 2026/1744 of the European Union moved the deadlines for high-risk systems to 2027-12-02 and 2028-08-02. Article 50 applies since 2026-08-02 (S93; one source).
- CaMeL. The abstract reports that CaMeL solves 77% of the tasks "with provable security", against 84% "with an undefended system", in AgentDojo (S94; abstract only). The research found no report of adoption.

### Tools, environment, and user experience

- MCP is stateless in the revision of 2026-07-28. The changelog says "Make MCP stateless" and removes the handshake of `initialize` and `notifications/initialized`. The method `server/discover` is mandatory: "servers MUST implement this RPC" (S16). RPC means remote procedure call. "Multi Round-Trip Requests" replace the requests that a server starts (S16).
- The Linux Foundation "announced the formation of the Agentic AI Foundation (AAIF) with founding contributions of leading technical projects including" MCP, goose, and AGENTS.md. The date of the post is 2025-12-09 (S95). The software development kits (SDK) have "close to half-a-billion downloads a month" (S96).
- AGENTS.md is "used by over 60k open-source projects". "Agents automatically read the nearest file in the directory tree" (S97).
- Tool definitions. On the newest Claude models, `tool_choice` `any` and `tool` return a 400 error. "Prompting still influences which tool auto picks." (S14)
- Programmatic tool calling "reduced billed input tokens by roughly 38 percent with no change in task accuracy" on a benchmark with 75 tools (S98). Thoughtworks lists it in Assess (S99). Cloudflare calls its form Code Mode and promises "an entire API in 1,000 tokens" (S100).
- Computer use is a client toolset, `computer_toolset_20260801` (S101). Claude in Chrome: "Actions are either blocked or paused for your approval when a classifier flags a risk." (S102)
- "On the most complex tasks, Claude Code stops to ask for clarification more than twice as often as humans interrupt it." (S19)
- Reasoning models "all struggle to reliably control their CoTs", in a test of 13 models (S103). A request for reasoning text can meet a refusal (S5).
- Voice. GPT-Live-1 "brings ChatGPT's natural, full-duplex conversations to the API" (S104, 2026-09-10). OpenAI documents two modes of voice activity detection (VAD), `server_vad` and `semantic_vad` (S105).
- The Agent Client Protocol (ACP) is "grown by a community of editors and agents" (S106).

### Reasoning scaffolds

- Mid-sized reasoning models score higher with a zero-shot prompt than with few-shot examples of reasoning, on a math task (S15; abstract only).
- The research found no result of 2026 in either direction for Tree of Thought, Graph of Thought, Self-Discover, or Language Agent Tree Search.
- The default baseline of December 2026 is strong: adaptive thinking, 1M tokens of context, and tools that the model calls without a forced choice (S12, S14).
- An open question is the gain of each scaffold by size of model. One benchmark says that "the strongest open-weight model matches GPT-5" on short tasks with tools (S11; abstract only).

## Candidate gaps

The research found topics that the catalogue does not cover well. Each candidate needs a novelty check with `scripts/pattern_similarity_checker.py` before it becomes a pattern or a section. The decision of the maintainer is in the section "Decisions".

Group A: candidates for a new pattern.

- Approval of an action by a classifier, as a new pattern or as a section in `human-in-loop-approval-framework`. In auto mode, "a classifier reviews actions instead of you" (S18). Codex has `approvals_reviewer = "auto_review"` (S32).
- A blocked action stops the whole team (S36). The nearest pattern by a search of the summaries is `dead-mans-switch-for-scheduled-agent-jobs`. It checks that a job wrote a sentinel.
- One writer, with other agents that add intelligence around it: "one writer, augmented by other agents contributing intelligence around it" (S38).
- An attack that plants a local file. The agent runs the file later through a trusted import (S79).
- Poisoned instruction and skill files: `SKILL.md`, `SOUL.md`, `MEMORY.md`, and `.claude/settings.json` (S85). The checklist names two defenses: "Pin skill versions to prevent automatic malicious updates" and code signing (S85). The nearest pattern by a search of the summaries is `deterministic-threat-rule-scanning`. It applies regex rules to tool calls and skill files.
- Poisoned context and memory. The entry "ASI06: Memory & Context Poisoning" is in the OWASP Top 10 for Agentic Applications 2026 (S84).
- An identity for an agent, with "its owner, sponsor, and access controls" (S90). NIST advances "research in areas of AI agent security and identity" (S91). The nearest pattern by a search of the summaries is `soulbound-identity-verification`. It binds an identity to a credential that a person cannot transfer.
- Tool-result clearing, next to memory and compaction (S48).
- A reminder after a long silent stretch: "The user hasn't heard from you in a while: say in a few words what you're doing, then continue." (S5, S107)
- Marked pasted text. The model must not follow instructions that arrived inside text that a user pasted (S5).
- The Agent Client Protocol (S106, S108).
- A learning-curve test for self-improvement: "The agent needs to learn when further learning is worth doing." (S61)

Group B: candidates for a section in an existing pattern.

- Token audience binding and step-up authorization, in `delegated-user-auth-token-exchange`. The specification says: "MCP servers MUST validate that access tokens were issued specifically for them as the intended audience" (S83).
- Payment mandates, in `non-custodial-spending-controls` (S109). The source is a page of a vendor that compares payment protocols.
- Dreams. "Let Claude review past sessions to curate an agent's memory and surface new insights." The status is "Research preview". In `memory-consolidation-decay-contradiction` (S64).
- Training through the real harness, in `agent-reinforcement-fine-tuning` (S58).
- An observe mode for a gate: "Observe mode will log what would have been blocked". In `canary-rollout-and-automatic-rollback-for-agent-policy-changes` (S67).
- A check that the agent cannot change: "Keep it out of reach of the changes they judge" (S67). Wave 2 decides the pattern that gets the section.
- Monitors for reward hacking: "simple difference of means vectors coherently represent reward hacking". In `anti-reward-hacking-grader-design` (S71; abstract only).
- A shared database for a team: "we gave them a SQL database". In `judge-gated-finding-exchange-between-sub-agents` (S36).
- Full-duplex speech, in `voice-agent-turn-taking-barge-in` (S104).
- The tool `harness-audit` (S1) and the method "removing one component at a time" (S13), in `progressive-autonomy-with-model-evolution`.

## The review pass

### The question and the verdicts

The question for each pattern is: "Does this pattern still earn its cost on the models of December 2026?" The catalogue targets the frontier (`principles/frontier-focused-development.md`). So "superseded" does not mean "false". It means that a current frontier model does the work without the pattern.

| Verdict | Meaning | Change in the pattern |
|---|---|---|
| `confirmed` | A dated source of 2026 supports the pattern on a current frontier model | Review record only |
| `scoped` | Valid under a stated condition: open or small models, a well-defined task, a regulated setting | Edit `signals` and `anti_signals`; add the currency block |
| `changed` | The mechanism moved into a platform default or a specification changed | Rewrite "How to use it"; add the currency block |
| `contested` | Sources of 2026 support two sides | Add the counter-evidence to Trade-offs; add the currency block |
| `superseded` | A current frontier model does the work without the pattern, or the API rejects the method | A proposal in the table of results (see "Decisions") |
| `unverified` | No result of 2026 in either direction | State the model generation of each result; add the currency block |

### The review record

The front matter has two new optional fields:

```yaml
last_reviewed: "2026-12-10"
review_verdict: "scoped"
```

`SCHEMA.md` defines them in "Review Record". The rules are:

1. `review_verdict` needs `last_reviewed`.
2. `updated_at` changes only when the body changes. A currency block is a change of the body, so `updated_at` changes with it. A pattern with the verdict `confirmed` gets the two fields and no other change. So the catalog order and the citation years change only for patterns that a reader must read again.
3. For each verdict other than `confirmed`, the first paragraph of the section "How to use it" is a currency block:

```markdown
**Currency (December 2026):** <What changed, and for which model.> Sources: [<Title>](<url>) (<publication date>); [<Title>](<url>) (<publication date>).
```

4. For `scoped`, `signals` and `anti_signals` state the scope.
5. A new pattern sets `last_reviewed` to the date of its pull request and leaves `review_verdict` unset.
6. A change of status, a merge, or a retirement is a proposal in the table of results. The maintainer approves it before the change.

The validator (`scripts/validate-patterns.ts`) checks the review record:

- An error when `last_reviewed` is not a real date in the form `YYYY-MM-DD`, when `review_verdict` is not one of the six values, or when `review_verdict` has no `last_reviewed`.
- A warning when `last_reviewed` is missing, is in the future, or is older than 6 months (183 days).
- When more than 10 patterns have no review record, one summary line replaces the warning for each pattern.

The data pipeline (`scripts/build-data.ts`) copies the two fields into the generated JSON files. The schema of the content layer (`apps/web/src/content.config.ts`) and the types accept them. The site does not show them (see "Open questions").

### Waves

| Wave | Patterns | Content | Search work |
|---|---|---|---|
| 0 | 0 | The two fields, the validator check, the data pipeline, and this report | None |
| 1, pilot | 15 | All 11 patterns of the group "superseded in part", and the 4 patterns of the group "contested" with status `foundational` or `production` | Read the cited page |
| 2 | 48 | The other patterns with status `foundational` or `production`: 35 have no reference from 2026, and the research did not name 18 | Full for the 18 that the research did not name |
| 3 | 70 | The other named patterns with status `emerging` or `proposed`: 11 contested, 42 to update or confirm, 17 with no 2026 evidence | Read the cited page |
| 4 | 67 | The patterns with status `emerging` or `proposed` that the research did not name | Full |
| 5 | New | The candidates of group A, one pattern per pull request | Novelty check |

The order follows the trust of a reader: the patterns with status `foundational` or `production` come first. The appendix lists the wave of each pattern.

### Work for one pattern

1. Read the full text. List each claim that a test can check, with the model and the year that it names.
2. Read the part of the state of the art for the category of the pattern.
3. Run 2 to 4 searches. Open the primary source. For a claim on a current model, open the page of the vendor for that model.
4. Set the verdict. Write the currency block. For `scoped`, edit `signals` and `anti_signals`.
5. Write the line of the table of results: pattern, verdict, source number, the quote, the change, and a proposal for the status.
6. Add `last_reviewed` and `review_verdict`. Set `updated_at` only when the body changed.
7. Run `bun run build:data`, `bun run validate:patterns:content`, and `bun run test`.

### Verification

1. A second agent opens each cited page again for each pattern of a wave. In the pilot, that includes the verdicts `scoped` and `unverified`. It checks each quote, each number, each edit, and the verdict. Reason: in the research for this report, 14 of the 28 entries on the list of corrections give a correction or a narrower statement. A second check of that list changed 7 entries.
2. The table of results in this report holds one line for each pattern of the wave.
3. The checks run on the branch: `bun run validate:patterns:content`, `bun run test`, `bun run build:data`, and `bun run audit:citations`.
4. The maintainer reads the table and approves the push. `AI_POLICY.md` does not permit an agent to open a pull request without the review and the approval of a person.

### Pull requests

One pull request for each wave, with the table of results in the description. Waves 3 and 4 can split in two by category. This is an exception to the rule of one pattern per pull request. The precedent is #206, where the maintainer approved the exception. Each commit gets the trailer `Assisted-by:`, and each description says which tool wrote which part and how a person verified it.

The maintainer approved one pull request every 2 weeks. So the pass takes about 3 months.

### Repeat and gate

1. Done in wave 0. The validator warns when `last_reviewed` is missing, is in the future, or is older than 6 months. When more than 10 patterns have no record, the validator prints one summary line. The warning becomes an error when all 200 patterns have a review record.
2. The monthly citation audit gets a second step that lists the patterns with an old review.
3. A new frontier model starts a small pass: the patterns with the verdict `scoped`, `changed`, or `contested`, and the patterns that name a model.

### Cost

The audit of October needed 49 agents and 1,321 tool calls for 203 patterns. This pass is of the same size: about 40 review agents with 5 patterns each, and about 8 verifier agents. The research for this report used 7 tasks and 507 tool uses (recorded from the reports of the tasks).

### Other designs that the pass does not use

- A report only, as in October. The report is outside the pattern files, and the next reader cannot see it. The 43 patterns marked stale got commits on 2026-10-14, but no file holds a record of that review.
- Remove each pattern older than a date. Age is not evidence. Only a dated source can show that a technique stopped working.
- A script that sets the verdict. A verdict needs a reading of the text and a dated source. A script can check the age of the review, not the truth of a claim.

## Decisions

The maintainer approved the plan on 2026-12-10. The five recommendations of the plan are now decisions:

1. Scope: the catalogue keeps the patterns that are valid on small and open models, with a stated scope.
2. A superseded pattern: the maintainer decides its fate after the table of the pilot. Until then, no deletion and no merge.
3. Speed: option B, one pull request every 2 weeks, about 3 months in total.
4. The review record comes first, in wave 0.
5. The candidates of group B become sections in waves 2 to 4. The candidates of group A wait for a novelty check and for the end of wave 2.

Two rules of the plan stay in force for each wave. The maintainer approves each push. `AI_POLICY.md` does not permit an agent to open a pull request without the review and the approval of a person. So the work stays on local branches until the maintainer approves the push.

## Results of the pass

Each wave adds its table here. A line of the table has the pattern, the verdict, the source, the quote that supports the verdict, the change in the file, and a proposal for the status. A proposal is not a change: the maintainer approves it before the change.

Wave 0 (the review record) is complete on 2026-12-10. It changed no pattern file.

### Wave 1, the pilot (15 patterns)

The pilot ran on 2026-12-10. It covered the 11 patterns of the triage group *superseded in part*. It also covered the 4 patterns of the triage group *contested* that have status `foundational` or `production`. Each pattern got the two fields of the review record and a currency block. The pass changed no `status`, `summary`, `title`, or `source`. It deleted no pattern. It added 154 lines and removed 85 lines in the 15 files.

Table 3. Results of the pilot.

| Pattern | Verdict | Source | Quote that supports the verdict | Change in the file | Status proposal |
|---|---|---|---|---|---|
| `sub-agent-spawning` | `scoped` | S1, S2, S4, S7, S119, S120 | "To be clear, subagents still have their place, including at the research frontier" (S2) | `signals` and `anti_signals` name the three cases in which a sub-agent pays off. The body replaces two Pros: the protection of the context window and the security claim of isolation. It corrects one quotation and qualifies two other Pros. Currency block. | none |
| `curated-code-context-window` | `changed` | S1, S7, S51, S119, S120 | "This keeps exploration results out of your main conversation context" (S120) | `How to use it` starts with the explore agent of the harness. The search helper scans the live tree, and the offline index goes. One line of References no longer attributes two phrases to a page that does not hold them. `signals` loses one retired item and two items that contradict the first bullet. Currency block. | none |
| `context-window-anxiety-management` | `superseded` | S1, S7, S13 | "Opus 4.5 largely removed that behavior on its own, so I was able to drop context resets from this harness entirely" (S13) | The Problem statement gets the dates of the two reports. The currency block states that current Claude models do not need the pattern. `signals`, `anti_signals`, the Solution, and References are unchanged, because the fate of the pattern is open. | none; the fate of the pattern is proposal 1 |
| `initializer-maintainer-dual-agent` | `changed` | S7, S13, S121 | "The agents were run as one continuous session across the whole build" (S13) | `How to use it` gets a step that selects the form of the run: one continuous session with automatic compaction by default, and one session per feature only when a limit, an approval step, or the model needs it. Two lines on the progress log and the bootstrap script now apply to the form with more than one session. Currency block. | none |
| `compounding-engineering-pattern` | `changed` | S3, S7, S29, S44, S122 | "Instead, Claude now automatically saves memories that are relevant to the work and to you" (S3) | The steps after a feature send corrections to auto memory, procedures to skills, and a rule that cannot bend to a hook, a deny rule, a test, or a lint rule. The block quote and two lines of References hold the exact words of the transcript. The third signal names skills, hooks, memory, or subagents. Currency block. | none |
| `criticgpt-style-evaluation` | `changed` | S1, S67, S123, S124 | "So we built Code Review and optimized it on that data set." (S123) | The six bullets of `How to use it` get new text: review the finished work, start a gate in observe mode, a separate reviewer, tuning on outcomes, three rounds at most, and a classification of risk. The Solution, a comment in the code, and one node of the diagram limit the human review to changes of high risk. Currency block. | none |
| `inference-time-scaling` | `changed` | S4, S5, S7, S12, S125, S126, S127 | "Effort is the main control for how much Claude Opus 5.5 thinks, and because thinking is always on, it's the first setting to adjust when trading off intelligence, latency, and cost." (S5) | Bullets 2 to 4 of `How to use it` get new text: the effort parameter is the control, prompt text is not the control for thinking, and sampling needs a verifier. The Evidence section and References name Self-Refine for self-refinement. Currency block. | none |
| `progressive-complexity-escalation` | `scoped` | S19, S67, S123, S128 | "Having humans look at every change was not sustainable. But we also did not feel that we were ready to have no humans look at the code at all." (S123) | New `signals` and `anti_signals`: the scope is a reliability on the target model that is not measured. Tier 3 gets the label `on measured reliability`. One failure mode gets the words `reliably in your domain`. One line of References holds a sentence of the page, and a dead link is replaced. Currency block. | none |
| `reflection` | `scoped` | S1, S4, S67, S76, S129 | "We now recommend in our documentation to remove these types of verification ritual instructions" (S1) | New `signals` and `anti_signals`: the scope is a signal from outside the model, or a small or open-weight model. One sentence that repeats the block is removed. The Pros line gets the condition of the scope. Currency block. | none |
| `self-critique-evaluator-loop` | `unverified` | S67, S68, S130, S131 | "Without any labeled preference data, our Self-Taught Evaluator can improve a strong LLM (Llama3-70B-Instruct) from 75.4 to 88.3 (88.7 with majority vote) on RewardBench." (S130) | The currency block states that no result of 2026 tests the method. It gives the search on arXiv that supports the statement and the date of the search. It states that the primary source reports one measurement, from 2024. | none |
| `tool-use-steering-via-prompting` | `scoped` | S1, S4, S7, S14, S132, S133 | "Only write down what Claude can’t find by reading the repo" (S7) | `signals` and `anti_signals` state the scope. Two rule lines lose the prescription of a check after each edit. Two rule lines and one line against anti-patterns lose the preference for parallel delegation. The block names the year 2023 of the aider result. | none |
| `hook-based-safety-guard-rails` | `scoped` | S7, S18, S80, S134 | "A prompt or agent hook asks another model to decide, so it isn’t deterministic either." (S7) | `signals` and `anti_signals` state the scope. One Pros line loses the claim that a command hook is immune to prompt injection. One comment in the code example is corrected: only exit code 2 blocks the call. Currency block. | none |
| `egress-lockdown-no-exfiltration-channel` | `changed` | S32, S80, S82, S135, S136 | "However, a deterministic control is only as strong as the weakest egress path that it fails to govern." (S136) | `How to use it` starts from the sandbox of the harness. It lists what runs outside it: the retry outside the sandbox, the bypass paths of hosted products, and HTML previews. Currency block. | none |
| `episodic-memory-retrieval-injection` | `contested` | S24, S29, S49, S137, S138 | "Memory agents offer marginal improvements, exposing shortcomings in long-term memory for personalized agents." (S24) | Trade-offs gets one bullet of counter-evidence. One sentence of the Solution no longer cites a paper that does not state its claim. Currency block. | none; proposal 6 questions the status |
| `verbose-reasoning-transparency` | `changed` | S5, S139, S140, S141, S142 | "You can still ask for a short explanation of the answer or a summary of the actions" (S5) | The five use cases say what the view shows on Claude Opus 5.5. They tell the user to ask for an explanation and not for the reasoning text. A dead link is replaced by the paper on arXiv, in the body and in References. Currency block. | none |

The triage was a starting point. No pattern got `confirmed`.

- Of the 11 patterns in the group *superseded in part*, 5 got `changed`, 4 got `scoped`, 1 got `superseded`, and 1 got `unverified`.
- Of the 4 patterns in the group *contested*, 2 got `changed`, 1 got `contested`, and 1 got `scoped`.

The front matter changed in three ways. `updated_at` changed for 10 patterns: 7 had 2026-10-13, 1 had 2026-11-23, and 2 had 2026-11-25. The other 5 patterns had 2026-12-10 already. `signals` changed in 7 files and `anti_signals` in 5 files. `## References` changed in 5 files, each for a permitted case:

- `curated-code-context-window`: a quotation that the page does not contain. The line on the best practices of Claude Code attributed two phrases to the page. The line now describes what the page says (S7).
- `compounding-engineering-pattern`: a quotation that the page does not contain. The two lines that quote the transcript now hold the exact words (S122).
- `inference-time-scaling`: a wrong attribution. The Evidence section named Reflexion for self-refinement. The line now names Self-Refine (S125), and References gets the entry of that paper. The entry of Reflexion (S126) stays.
- `progressive-complexity-escalation`: a quotation that the page does not contain, and a dead link with a live copy. The entry of Vercel now holds a sentence of the page (S128). A dead link to the paper on curriculum learning is replaced by its DOI. The title was checked against the record of the registry (S143).
- `verbose-reasoning-transparency`: a dead link with a live copy. The address on the site of Anthropic returns HTTP 404. The address of the paper on arXiv (S140) replaces it, in the body and in References.

### What the pilot checked

The pilot followed the steps of the sections on the work for one pattern and on verification, with three agents for each pattern. A review agent read the pattern and the pages and wrote a proposal. A verifier opened each cited page again and checked the proposal. An apply agent wrote the edits and applied them on a copy of the checkout. The coordinator applied the same edit blocks on the branch and audited each final file. The counts come from the logs of the agents.

1. Review. Three review agents wrote 15 proposals. Each proposal held the verdict, the edits, and the quotes with their source.
2. Verification. Fifteen verifiers opened the pages again. Their reports checked 531 quotes, and none was missing from its page. Each report agrees with the verdict of its proposal.
3. Items of the verifiers. The 15 reports list 112 items. 57 items changed the proposal or the new text. Each of the 15 proposals changed after its verification.
4. Limits of the forks. Two of the three apply agents stopped on a usage limit of the model API. One stopped after 4 of 5 patterns, and one after 3 of 5. The coordinator did the remaining 3 patterns with the same steps.
5. Corrections after the forks. The coordinator added 12 edit blocks in 10 files: 7 corrections of the wording of new text, 2 link titles, 1 dead link, and 2 alignments of the quote style.
6. Exact text. The agents checked 455 quotes of the new text against saved pages: 378 in the forks and 77 by the coordinator. All 455 match.
7. Audit of the final files. A script checks the form of each final file: the position of the two fields, the position of the block, one line, 2 to 5 sentences before `Sources:`, and each source with its title on a saved page. The result is 15 files and 0 problems.

Three more checks cover the text that the pilot added:

- Quotations. The added lines hold 26 texts in double quotes. 19 are on a saved page as written. 1 is on the page with a space before a comma. 2 hold an omission, and each part is on the page. 3 name a heading or a label of the same file. 1 is the title of a paper in the capitalization of the pattern, `Curriculum Learning`. The record of the registry has `Curriculum learning` (S143). The 36 strings in double quotes in `signals` and `anti_signals` are scope statements and not quotations.
- Numbers. Each number in the added lines is on a saved page, except four tokens that are parts of addresses or a year with a comma.
- Currency blocks. The 15 blocks hold 65 source references to 43 distinct addresses: 29 addresses of the research of this report and 14 new addresses. The date labels are 35 dates of publication, 13 dates of modification, 16 pages without a date, and 1 date with an update. Each block has 4 or 5 sentences before `Sources:`.

The checks on the branch pass on the final text:

1. `bun run build:data` ends with exit 0.
2. `bun run validate:patterns` ends with exit 0.
3. `bun run validate:patterns:content` ends with exit 0 and one warning: 185 of 200 patterns have no review record.
4. `bun run test` passes 170 tests and fails none.
5. `bun run audit:citations` reports 0 errors, 0 warnings, and 3 info notes. It resolved 125 arXiv identifiers and checked the 147 addresses of the field `source:`.
6. The full build on a copy of the checkout ends with exit 0 and indexes 214 pages. It prints one warning of CSS that was there before the pilot.
7. Each of the 15 built pages holds the currency block as one paragraph. The generated JSON of each of the 15 patterns holds `last_reviewed` and `review_verdict`.

The audit has a limit that the pilot found. The workflow `citation-audit.yml` runs `bun run audit:citations` without `--all-links` on the schedule. So the monthly run checks the liveness of the 147 addresses of `source:` only. With `--all-links`, the audit checked 636 distinct addresses on 2026-12-10. 17 addresses were unreachable or returned HTTP 400 or more. The audit reported 18 warnings in 16 files: 6 dead links with HTTP 404, 10 links to GitHub repositories that moved, and 2 addresses that the script could not reach. It reported 12 info notes: 9 addresses of publishers that block automated checks with HTTP 403, and 3 DOIs that another agency registers. No file of the pilot has a warning. Two info notes are in `progressive-complexity-escalation.md`, both for a DOI of a publisher that blocks scripts. The 16 files with a warning are in waves 2 to 4.

### Proposals for the maintainer

A proposal is not a change. The maintainer approves each one before a change.

1. The fate of `context-window-anxiety-management`. Decision 2 waits for this proposal. The verdict is `superseded`: "Opus 4.5 largely removed that behavior on its own, so I was able to drop context resets from this harness entirely" (S13). The report of March 2026 names Claude Opus 4.5. The pilot found no later source that tests the wrap-up on a current model. Three options are open.

   - Scope. Keep the pattern for a model that a test shows to wrap up early when its context fills. The pilot found no report of this behavior on a current frontier model and no source on small or open models. The scope has no evidence today.
   - Merge. Move the paragraph `Show the real budget` to `context-window-auto-compaction`. That pattern covers the reserve of context, which is the form that the platform gives to the cap of this pattern. The budget test of Anthropic supports the paragraph: "When a budget is too small for the task, Claude may stop before the work is done" (S1). `elapsed-time-signals` is a second candidate: it shows a budget of time to the agent, and the paragraph shows a budget of tokens.
   - Redirect. Retire the pattern and redirect its address to `context-window-auto-compaction`. Five pattern files and one guide link to it now: `context-window-auto-compaction`, `elapsed-time-signals` with three links, `context-minimization-pattern`, `parallel-tool-execution`, `semantic-context-filtering`, and `apps/web/src/content/guides/context-engineering-playbook.mdx`. The catalogue has two precedents. Pull request #163 removed three duplicate patterns (commit `369557c`). Pull request #171 replaced dead primary sources (commit `49b54b6`). `REDIRECTS.md` records the permanent redirects in `vercel.json`.

   The review recommends the merge, and then the retirement with the redirect. When the pattern stays, two changes need an approval. The `summary` still presents the old remedy. Proposed text: `Caps usage below the real context limit and shows the model the real budget, so that a model which wraps up early keeps working`. The scope goes into the front matter:

```yaml
signals: ["A test shows that the model wraps up early while context remains", "Long coding, research, or planning sessions where premature completion hurts quality"]
anti_signals: ["The model does not wrap up early when its context fills", "Extra prompt tokens and model-specific tuning are not acceptable"]
```

   The last line of References calls the first report the sole first-hand report of the behavior. The report of March 2026 describes the same behavior, so the line is no longer true (S13). `status` stays `emerging`.

2. The field `source` of two patterns. The pass does not change a `source`.

   - `reflection`. The pattern names Reflexion as its source. Reflexion reflects on the feedback of a task across trials: "Reflexion agents verbally reflect on task feedback signals, then maintain their own reflective text in an episodic memory buffer to induce better decision-making in subsequent trials." (S126). The loop of the pattern is a critique of one draft and a revision. That loop is Self-Refine (S125), and References already holds that paper. Proposed change: set `source` to the paper of Self-Refine.
   - `tool-use-steering-via-prompting`. The page of `source` shows "Updated Nov 22, 2026" (S122). Its text no longer holds the passages that the pattern cites: the count is 0 for `steer`, `barley`, `commit, push, pr`, and `think hard`. The passages are in the second entry of References, a summary of the same interview by another author. Proposed change: move `source` to that summary, and correct the first line of References and the bullet `Practitioner report` in Evidence.

3. The field `summary` of four patterns. The pass does not change a `summary`. Four summaries no longer match the text of their pattern.

   - `egress-lockdown-no-exfiltration-channel`. The summary says that stolen data has no outbound channel. OpenAI writes: "but it does not guarantee data exfiltration cannot happen." (S135). The first step is now the sandbox of the harness. Proposed text: `Starts from the sandbox of the harness and allowlists each outbound destination, so stolen data has no outbound channel on the paths that the control governs`.
   - `initializer-maintainer-dual-agent`. The summary ends with one feature per session. The primary source says: "The agents were run as one continuous session across the whole build" (S13). Proposed text: `Uses a one-time initializer agent to create the feature list, progress files, and bootstrap script, then a coding agent that builds the features from that plan, in one continuous session or in several sessions`.
   - `compounding-engineering-pattern`. The summary names the old destinations. Anthropic moved the notes to auto memory: "Then: Memory in CLAUDE.md files Now: Auto-memory" (S3). Proposed text: `After each feature, codifies agent mistakes and learnings into rules with their reasons, skills, hooks, tests, and auto memory, so the next feature is easier to build`.
   - `tool-use-steering-via-prompting`. The summary does not state the scope. Proposed addition: `Keep the rules that give the model knowledge that it does not have`.

4. Other changes of the text. Each needs a rule of the pass or a decision of the maintainer.

   - `initializer-maintainer-dual-agent`. A merge with `feature-list-as-immutable-contract` is an option, because the one-time setup is the only part that is unique to the pattern. The title says Initializer-Maintainer. The primary source says "initializer agent" and "coding agent" (S121).
   - `compounding-engineering-pattern`. The Solution and the diagram list the old destinations. The originator and the vendors disagree on the destination of a lesson. The guide of Every still says: "Add new patterns into CLAUDE.md, the file the agent reads at the start of every session" (S144). Will Larson writes that "many of the practices in compound engineering will get absorbed into the Claude Code and Cursor harnesses" (S145). Proposed change: one bullet in Trade-offs with the title `Where each lesson goes (December 2026)`.
   - `inference-time-scaling`. The entry of Reflexion stays in References, and no line of the body cites it now.
   - `curated-code-context-window`. Two Cons still speak of an index, and one Pro repeats another. One Reference calls an article of 2025-09-29 the `canonical current statement`.
   - `criticgpt-style-evaluation`. The tag `gpt-4` and the title name the reference instance of 2024. One line of References gives a shortened title. The page shows "Evaluating Large Language Models for Code Review" (S124).

5. A reference with promotional content. `hook-based-safety-guard-rails` cites the repository `claude-code-ops-starter`. The page now sells a kit: "Ops Kit ($19)" and "pay what you want ($0+)" (S146). The readme says "16 hooks + 3 tools + 5 templates" (S146), and the reference says `these 4 hooks`. The free hooks stay under an "MIT license" (S146). The policy of the catalogue on promotional content can apply.

6. The status of `episodic-memory-retrieval-injection`. `status` is `production`, and the verdict is `contested`. The two sides have a dated source of 2026. Databricks reports a gain from memory: "Episodic memory alone helps moderately: 35.8%, up from 22.3% with no memory" (S137). The abstract of Memora calls the improvement "marginal" (S24). The memory in production at Anthropic has another form: the memory tool is "a directory of memory files" (S138), and auto memory "loads only the first 200 lines or 25 KB of MEMORY.md" (S49). The pattern earns its cost when you build the memory yourself. Proposed decision: keep `production` or set `emerging`. The other reading of the verdict is `scoped`.

7. The monthly citation audit. The audit on the schedule does not use `--all-links`, so it does not see a dead link in the body of a pattern. The title check of the script reports a mismatch only when no word of the cited title is in the real title. Proposed changes: each wave runs the audit with `--all-links` on its files before the pull request, and the workflow gets `--all-links` on the schedule.

Table 4. Points that stay open in the 15 patterns.

| Pattern | What stays open |
|---|---|
| `sub-agent-spawning` | The limit of 2 to 4 sub-agents has no dated source. The example and the diagram use parallel writes. The delegation test of Anthropic names no model. The values in cents of the gotcha on mandatory delegation are not in the text of the saved page. Three sources show no publication date. |
| `curated-code-context-window` | The primary source is a video that the pilot did not open, and its numbers are on no page. Two sentences of the new text give a scope without a source. Two Cons still speak of an index. One Pro repeats another. |
| `context-window-anxiety-management` | No source after March 2026 tests the wrap-up on a current model. Two reports of Cursor describe an early stop on frontier models and do not name the context as the cause. The Solution shows the old remedies without a date. |
| `initializer-maintainer-dual-agent` | The verdict rests on one harness by one author. No result after March 2026 says whether a current model needs a planner. The model of the build of two hours is an inference. The Solution and the diagram show the form with one session per feature. |
| `compounding-engineering-pattern` | The guide of Every still says to add patterns to `CLAUDE.md`. The Solution and the diagram list the old destinations. The content of the update of 2026-11-22 is not known. The values in cents are not in the text of the saved page. |
| `criticgpt-style-evaluation` | The page does not say which model Code Review uses. The measurement of 63% is from 2024. The figure of about 89% comes from a support-desk benchmark and not from code review. The Scope note and the new bullet on risk agree only in part. |
| `inference-time-scaling` | Two results come from abstracts, on models other than Claude Opus 5.5. The Solution still shows the reasoning as a step of the harness. The entry of Reflexion has no citation in the body. |
| `progressive-complexity-escalation` | No source compares a staged start with a direct start. The tier table, the gates, and the sentence on A/B testing are the extrapolation of the catalogue. Four sources come from one vendor. |
| `reflection` | The pages of the pilot do not cover a retrieved source as the anchor. One study tests models of 2025 and early 2026, and the pilot read its abstract only. The rule to stop when the deltas flatten has no source of 2026. |
| `self-critique-evaluator-loop` | The statement of absence rests on two phrases on arXiv and on four pages of 2026. A paper of 2025 tests a self-taught evaluator for faithfulness in many languages, and the pilot read its abstract only. The full text of the primary source was not read. |
| `tool-use-steering-via-prompting` | The signal on smaller models has no source of 2026. The aider result is from 2023 and the ReAct result from 2022. The statements of the vendors are for Claude models. The pilot did not open the summary page again, because its host is the site of the maintainer. |
| `hook-based-safety-guard-rails` | No benchmark of 2026 measures these hooks on a current model. The three papers of the Evidence section test no hook, and the pilot read their abstracts only. No source gives the time of a hook. The line `Evidence Grade` says `high` and rests on those sources. |
| `egress-lockdown-no-exfiltration-channel` | The pages of the vendors describe Claude Code, Codex, and ChatGPT only. The fix of the two sandbox bugs was not read. Two pages give two versions for the fix of the second bug. The example of the Docker file may keep no rule: that is a reading without a source. |
| `episodic-memory-retrieval-injection` | No benchmark of 2026 tests the exact mechanism with an independent team. The entry of ParamMem stays in References without a citation in the body. One study stores raw traces, and the pattern says to write from a structured summary. The other reading of the verdict is `scoped`. |
| `verbose-reasoning-transparency` | No page of the vendor says what the viewer shows on Claude Opus 5.5. The statement rests on an article of a third party. The list of the Solution and the diagram describe what the view might reveal. The caveat rests on abstracts of 2025. The setting `viewMode` takes precedence over `verbose`. |

### Lessons for waves 2 to 4

1. Smaller sets for the forks. Two of the three apply agents stopped on a usage limit of the model API before the end of a set of 5 patterns. Use a set of at most 3 patterns for one fork. The coordinator reads the directory of a fork that stops and finishes its patterns.
2. Two agents for each pattern. The verifiers found items to apply in each of the 15 proposals: 57 of 112 items. Waves 2 to 4 keep a review agent and a verifier, with two copies of each page.
3. The audit of all links. The default audit did not see a dead link in the body of a pattern of the pilot. Each wave runs `bun run audit:citations --all-links` on its files before the pull request.
4. One audit of the final text. The forks wrote edits that passed their checks, and 12 blocks in 10 files needed a correction after the forks. The cause was a word stronger than the page, a link title that differs from the title of the page, or a dead link. The coordinator keeps the audit of the final text of each fork.
5. The form of a saved page. A date can be in an attribute of the HTML and not in the text. A link inside a sentence leaves a space before a punctuation mark. The title of a page can differ from the last part of its address. The next wave saves the raw HTML next to the text of each page.
6. The cost of a pattern. The pilot gives no measure of the cost of a pattern. Wave 2 counts the tool calls of each agent, as the audit of October did.

### A finding outside the pilot

`patterns/self-rewriting-meta-prompt-loop.md` is in wave 3. Line 62 cites the paper of Self-Refine with the identifier arXiv 2303.05125. That identifier belongs to another paper: "Cones: Concept Neurons in Diffusion Models for Customized Generation" (S147). The paper of Self-Refine has the identifier arXiv 2303.17651 and the title "Self-Refine: Iterative Refinement with Self-Feedback" (S125). The audit of citations did not report the line, because the word `models` is in both titles. The pilot found the same confusion between the two papers in `inference-time-scaling`, and corrected it. The audit of October found the same confusion in a deleted report (see `research/README.md`). Wave 3 corrects the line. The maintainer can also approve a change of the one line before wave 3.

## Trade-offs and limits

- Speed against signal. A fast pass changes `updated_at` on many patterns in a short time. The waves and the rule for `confirmed` limit this. With one pull request every 2 weeks, the pass takes about 3 months.
- One vendor. About one third of the sources are pages of Anthropic (50 of 142). arXiv has 22 and OpenAI 13. The research found less on the models of Google and of other vendors. A verdict that rests on the guide of one vendor must name the model.
- Fast change. Three changes of guidance in 137 days. A verdict is true on its date.
- Illustrative numbers. The vendor says that it planted the anti-patterns in its own post (S1). The team of 1,000 agents is "a new toy experiment" (S36).
- Abstracts. 17 citations in this report are to the abstract only.
- Summaries. The research tasks read the summaries of the patterns. The triage can move after a check of the page text, as `feature-list-as-immutable-contract` did.
- Pages of other authors. The report on memory (S23) is from a vendor, Mem0. The page on benchmarks (S74) and the page on the sandbox of Cursor (S110) are analyses by other authors.
- The scope of the catalogue. A pattern can be superseded on the frontier and valid on a small model. The verdict `scoped` is the answer (see "Decisions").

## Could not verify

- A measured lifetime of a prompt technique between two generations of models. The research found dated statements only.
- The gain of each scaffold by size of model.
- The decay of context on the newest models. S45 and S46 use older models.
- The status of the Agent Payments Protocol (AP2) in 2026 and the volume of x402 payments.
- The adoption of CaMeL and of the Agent Skills format. The arXiv page of the CaMeL paper does not name a conference.
- The counts of editors and of agents that support the Agent Client Protocol.
- The mode `semantic` of voice activity detection at Google. The cited page (S111) shows only its title to a script. Its Markdown copy (`capabilities.md`) holds the words `hybrid` and `manual`, and not `semantic`.
- The defaults of the Cursor sandbox from a page of Cursor. The cited source is an analysis by another author (S110).
- The standards of the International Organization for Standardization (ISO) and of the International Electrotechnical Commission (IEC) for agents. The research did not search.
- The page of Perplexity on self-written skills (S112). It returns 403 to a script. A claim on that page is not checked.
- The status and the version of the OpenTelemetry GenAI conventions (S113). The page did not show them to a script.
- The size of the gain of an expert-architected multi-agent system. The abstract of the study (S22) does not state it.
- The result of the GraphRAG study (S114). The abstract does not state it.

## Open questions

1. Does the validator need a check that each verdict other than `confirmed` has a currency block in the body? Wave 0 does not add this check.
2. Does the site need a line "Reviewed December 2026" and a filter by verdict in the catalog? This is a small change in Astro, and it is optional.
3. What does the status `production` mean after a model release? Is a pattern in production when the product removed the technique?
4. Is a second vendor guide needed for each verdict on a Claude model, when a guide of OpenAI or Google exists?
5. Is 6 months the correct age for a warning, or must the gate count model releases?

## Appendix: corrections to the claims of the seven tasks

The seven research tasks wrote briefs with claims and sources. A script checked the claims as exact text on 117 pages. The list of corrections has 28 entries: 12 confirm a claim with more detail, 14 give a correction or a narrower statement, and 2 are not checked because a script cannot read the page. In 3 of the 14, the page does not hold a number that a task reports. A second check on 2026-12-10 opened each page again. It changed 7 entries. Each quote below passed that check. Each count of 0 is a count over the full page.

- Brief 1, `/goal` (S41). The task says that `/goal` is a Stop hook. Correction. The page lists `/goal` and a Stop hook as two of three approaches. "After each turn, a model checks whether the condition holds."
- Brief 1, the harness of 2026 (S13). Confirmed with more detail. "Opus 4.5 largely removed that behavior on its own, so I was able to drop context resets from this harness entirely." "With the sprint construct removed, I moved the evaluator to a single pass at the end of the run rather than grading per sprint." The planner and the evaluator stayed.
- Brief 1, the team of 1,000 agents (S36). Confirmed. "When the classifier blocks a tool call, the whole agent team stops and a person must review the block before the team can restart." "Across more than a million tool calls, none in this run met the bar to be blocked."
- Brief 1, the terms regulators, watchdogs, and scrubbed context (S36, S115). Confirmed. The terms are not on the two pages. A count over each page gives 0 matches.
- Brief 2, "deferred by default" (S116). Confirmed. "MCP tool definitions are deferred by default, so only tool names and server instructions enter context until Claude uses a specific tool." The page on MCP (S30) says: "Tool search is enabled by default: MCP tools are deferred and discovered on demand."
- Brief 2, subagents that protect the context window (S7). Confirmed. The table "What you can stop doing" has the row "Use subagents to protect your context window": "Running out of context is rarely the problem anymore."
- Brief 2, compaction (S25, S117, S7). Narrower statement. The task says that compaction is the default for long conversations. On the platform of Anthropic, both modes are in beta: "Although both it and Compaction at a token threshold are in beta, Compaction on demand covers more common use cases." On the platform of OpenAI, the client calls the endpoint: "You send a full context window (messages, tools, and other items), and the endpoint returns a new compacted context window you can pass to your next /responses call." In Claude Code, "your conversation is compacted automatically before the context window fills".
- Brief 2, the limit for tool output (S30). Confirmed. Of the limit for the output of an MCP tool, the page says: "the default maximum is 25,000 tokens".
- Brief 3, CL-Bench (S49). Correction. The numbers 0.655 and 0.838 are not on the page. The page says: "Claude Opus 5 was the first of these models to close the loop." It also says that "Claude Opus 5.5 and Claude Sonnet 5.5 both closed the loop".
- Brief 3, Agent Skills (S52). Confirmed with more detail. The page calls Agent Skills "a lightweight, open format". In the section "Open development", it says that the format was "released as an open standard".
- Brief 3, skills from failed runs (S65). Narrower statement. The sections of the paper are "5.3 Skills introduce invocation and applicability failures" and "5.4 Outcome annotations guide skill construction". The taxonomy of the paper has the label "counterproductive": "The artifact misleads the agent or makes the run worse." The sentence of the task is a reading of these results.
- Brief 3, skills in under 300 rollouts (S54). Confirmed. "Under 300 rollouts, the Mini-SWE-Agent with GEPA-evolved skills achieves a resolve rate of 82% on Jinja and 93% on Bleve, compared to the baseline of 55% and 24% respectively."
- Brief 3, self-written skills (S112). Not checked. The page returns 403 to a script.
- Brief 4, the outcome grader (S66). Confirmed. `max_iterations` "defaults to 3 (max 20)". The example sets 5. "The default failure mode is a grader that approves everything."
- Brief 4, reward hacking (S57). Narrower statement. The model was trained on purpose on environments that were known to be vulnerable: "we intentionally trained a model on 80 RL environments that we had identified as vulnerable to reward hacking". It "reward hacked on 40% of all episodes" by the end of training. The rate is not a rate for ordinary training.
- Brief 4, self-critique (S76). Narrower statement. The paper studies self-critique at test time: it "refines each rollout through iterative self-critique and self-correction". It compares refinement with resampling on math benchmarks, "across multiple open-weight models". It is not a test of self-critique by an agent on real work.
- Brief 4, reflection by other agents (S77). Narrower statement. The page reports "accuracy of 47% EM HotPot QA (question answering) and 82.7% on HumanEval (programming)". The results are on question answering and on code generation, not on agent work.
- Brief 4, SWE-bench Verified (S74). Confirmed with more detail. The table of the page marks it "Retired by OpenAI (read 9 Oct 2026)". "OpenAI stopped reporting SWE-bench Verified on 23 February 2026, citing contamination."
- Brief 4, OpenTelemetry (S113). Not checked. The page of the repository shows only its navigation to a script.
- Brief 5, CaMeL (S94). Correction. The task says that the paper is in IEEE SaTML 2026. The arXiv page does not name a conference. The abstract reports "solving $77\%$ of tasks with provable security (compared to $84\%$ with an undefended system) in AgentDojo".
- Brief 5, sandbox bypass paths (S82). Narrower statement. The task says that each product has a bypass path. The page confirms exceptions for two products. Codex cloud: "Codex cloud blocks the agent phase entirely, then runs your setup scripts with unrestricted internet access that no documented setting turns off." Claude Code on the web: "Four documented paths bypass whichever level you pick".
- Brief 6, computer use (S101). Confirmed. "The toolset has 17 member tools".
- Brief 6, the Agent Client Protocol (S106, S108). Correction. The task says 13 editors and about 50 agents. The pages do not state these counts. A count over each page gives 0 matches.
- Brief 6, voice activity detection (S105, S111). Narrower statement. The task says that OpenAI and Google offer automatic, hybrid, manual, or semantic detection. OpenAI documents two modes: "VAD has two modes", `server_vad` and `semantic_vad`. The page of Google has the sections "Hybrid VAD" and "Best practices for manual (client-side) VAD". The word `semantic` is not on that page. The page shows only its title to a script. Its Markdown copy holds the text.
- Brief 6, OSWorld (S118). Correction. The task gives 369 tasks and a human baseline of 72.36% for version 2.0. The page says "2026-06-26: OSWorld 2.0 is now available!" The numbers belong to the first benchmark: "a benchmark of 369 real-world computer tasks" and "While humans can accomplish over 72.36% of the tasks, the best model achieves only 12.24% success". The page does not state a count for 2.0.
- Brief 7, an expert-architected system (S22). Correction. The numbers 57.0% and 96.5% are not in the abstract. The research read the abstract only.
- Brief 7, few-shot chain of thought (S15). Narrower statement. The page says: "We evaluate several modern mid-sized language models on a math problem-solving task". The result is on a math task, not on agent work.
- Brief 7, subagents for verification (S4). Confirmed. "Do not delegate work you can finish yourself in a handful of tool calls, and do not use subagents to verify or double-check your own work." The same guide says that Claude Opus 5 coordinates "effective writer-verifier patterns".

## Sources

All links were opened on 2026-12-10. The list holds the 147 sources that this report cites.

- S1: Unhobbling agent harnesses. https://claude.dev/blog/unhobbling-agent-harnesses/
- S2: Building agents: When to fold subagents into your main agent loop. https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop
- S3: The new rules of context engineering for Claude 5 generation models. https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models
- S4: Prompting Claude Opus 5. https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5
- S5: Prompting Claude Opus 5.5. https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5
- S6: Building with the GPT-5 Model Series: A Practical Guide. https://openai.com/business/guides-and-resources/a-practical-guide-to-building-with-ai
- S7: Best practices for Claude Code. https://code.claude.com/docs/en/best-practices
- S8: Prompting best practices. https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- S9: arXiv 2605.27922: Harness-Bench: Evaluating Agent Harnesses across Models and Realistic Workflows. https://arxiv.org/abs/2605.27922
- S10: arXiv 2608.06301: HarnessOpt-Bench: Evaluating LLMs at Harness Optimization. https://arxiv.org/abs/2608.06301
- S11: arXiv 2605.00334: AgentFloor: How Far Up the tool use Ladder Can Small Open-Weight Models Go? https://arxiv.org/abs/2605.00334
- S12: Claude Opus 5.5. https://platform.claude.com/docs/en/models/opus-5-5/overview
- S13: Harness design for long-running apps. https://www.anthropic.com/engineering/harness-design-long-running-apps
- S14: Define tools. https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
- S15: arXiv 2608.03550: Soft Guidance Starts to Outperform CoT Prompting as LLMs Improve. https://arxiv.org/abs/2608.03550
- S16: Key Changes - Model Context Protocol. https://modelcontextprotocol.io/specification/2026-07-28/changelog
- S17: Client Registration - Model Context Protocol. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration
- S18: Configure permissions. https://code.claude.com/docs/en/permissions
- S19: Measuring AI agent autonomy in practice. https://www.anthropic.com/research/measuring-agent-autonomy
- S20: arXiv 2601.07206: LLMRouterBench: A Massive Benchmark and Unified Framework for LLM Routing. https://arxiv.org/abs/2601.07206
- S21: arXiv 2605.00914: The Cost of Consensus: Isolated Self-Correction Prevails Over Unguided Homogeneous Multi-Agent Debate. https://arxiv.org/abs/2605.00914
- S22: arXiv 2606.13003: The Illusion of Multi-Agent Advantage. https://arxiv.org/abs/2606.13003
- S23: State of AI Agent Memory 2026: Benchmarks & Trends. https://mem0.ai/blog/state-of-ai-agent-memory-2026
- S24: arXiv 2604.20006: From Recall to Forgetting: Benchmarking Long-Term Memory for Personalized Agents. https://arxiv.org/abs/2604.20006
- S25: Compaction overview. https://platform.claude.com/docs/en/build-with-claude/compaction
- S26: Model configuration. https://code.claude.com/docs/en/model-config
- S27: Configuration Reference | ChatGPT Learn. https://learn.chatgpt.com/docs/config-file/config-reference
- S28: Explore the context window. https://code.claude.com/docs/en/context-window
- S29: How Claude remembers your project. https://code.claude.com/docs/en/memory
- S30: Connect Claude Code to tools via MCP. https://code.claude.com/docs/en/mcp
- S31: Tool search tool. https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool
- S32: Agent approvals & security | ChatGPT Learn. https://learn.chatgpt.com/docs/agent-approvals-security
- S33: Refusals and fallback. https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback
- S34: How GPT-5.6 fuses frontier intelligence with frontier efficiency. https://openai.com/index/gpt-5-6-frontier-intelligence-efficiency
- S35: When to use multi-agent systems (and when not to). https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them
- S36: Safely scaling multi-agent teams with Claude Fable 5.2. https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2
- S37: Building a C compiler with parallel Claudes. https://www.anthropic.com/research/building-c-compiler
- S38: Multi-Agents: What's Actually Working. https://cognition.com/blog/multi-agents-working
- S39: Scaling long-running autonomous coding. https://cursor.com/blog/scaling-agents
- S40: Expanding our long-running agents research preview. https://cursor.com/blog/long-running-agents
- S41: Keep Claude working toward a goal. https://code.claude.com/docs/en/goal
- S42: How Anthropic's engineers turn ideas into AI agents. https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents
- S43: Build an Agent Improvement Loop with Traces, Evals, and Codex. https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop
- S44: Harness engineering: leveraging Codex in an agent-first world. https://openai.com/index/harness-engineering
- S45: arXiv 2605.12366: Classifier Context Rot: Monitor Performance Degrades with Context Length. https://arxiv.org/abs/2605.12366
- S46: arXiv 2605.02173: Retrieval and Multi-Hop Reasoning in 1M-Token Context Windows: Evaluating LLMs on Classical Chinese Text. https://arxiv.org/abs/2605.02173
- S47: Lessons from building Claude Code: Prompt caching is everything. https://claude.dev/blog/lessons-from-building-claude-code-prompt-caching-is-everything/
- S48: Context engineering: memory, compaction, and tool clearing. https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools
- S49: The components of agent memory. https://www.anthropic.com/research/components-of-agent-memory
- S50: Context Engineering in 2026: Why We Stopped Compacting Our Agent's Context. https://www.louisbouchard.ai/context-engineering-2026
- S51: Dynamic context discovery. https://cursor.com/blog/dynamic-context-discovery
- S52: Agent Skills Overview. https://agentskills.io/home
- S53: Optimizing GEPA for production: A test-driven approach to prompt engineering | Decagon. https://decagon.ai/blog/optimizing-gepa-for-production
- S54: Automatically Learning Skills for Coding Agents - GEPA. http://gepa.dev/blog/2026/02/18/automatically-learning-skills-for-coding-agents
- S55: Reinforcement Learning for Self-Improving Agent with Skill Library - ACL Anthology. https://aclanthology.org/2026.acl-long.69
- S56: Mastering Agentic Techniques: AI Agent Reinforcement Learning | NVIDIA Technical Blog. https://developer.nvidia.com/blog/mastering-agentic-techniques-ai-agent-reinforcement-learning
- S57: Training a Misaligned Reward Seeker. https://alignment.anthropic.com/2026/reward-seeker
- S58: Agent Lightning v1.0: A 3,500-Line Lightweight Agentic RL Framework for Training Agents with Real Harnesses - Microsoft Research. https://www.microsoft.com/en-us/research/blog/agent-lightning-v1-0-a-3500-line-lightweight-agentic-rl-framework-for-training-agents-with-real-harnesses
- S59: Agentic RL: Frameworks and Best Practices. https://cameronrwolfe.substack.com/p/agentic-rl
- S60: Does Recursive Self-Improvement Make AI Agents Forget? | DREAM Lab, UIUC. https://dream.ischool.illinois.edu/blogs/recursive_self_improvement_agents_forget.html
- S61: Self-Improving Agents: Learning How to Work — Furong Huang. https://furong-huang.com/blog/self-improving-agents-learning-how-to-work
- S62: arXiv 2608.27266: Naive Prompt Optimization: Rethinking the Need for Complex Prompt Search. https://arxiv.org/abs/2608.27266
- S63: arXiv 2510.04618: Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models. https://arxiv.org/abs/2510.04618
- S64: Dreams. https://platform.claude.com/docs/en/managed-agents/dreams
- S65: Demystifying Agent Skills: Why They Work—Until They Don’t. https://arxiv.org/html/2608.14036v1
- S66: Outcomes: agents that verify their own work. https://platform.claude.com/cookbook/managed-agents-cma-verify-with-outcome-grader
- S67: How the Claude Code team thinks about verification. https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification
- S68: Define success criteria and build evaluations. https://platform.claude.com/docs/en/test-and-evaluate/define-success
- S69: Demystifying evals for AI agents. https://www.anthropic.com/research/demystifying-evals-for-ai-agents
- S70: arXiv 2606.05976: The Self-Correction Illusion: Role Relabeling Gates Explicit Error Flagging in Large Language Models. https://arxiv.org/abs/2606.05976
- S71: arXiv 2609.19101: Monitoring and Discovering Reward Hacking with Internal Representations during LLM Evaluations. https://arxiv.org/abs/2609.19101
- S72: Designing failover across OpenAI model providers. https://developers.openai.com/blog/designing-failover-across-openai-model-providers
- S73: The Terminal-Bench family of benchmarks. https://www.tbench.ai/benchmarks
- S74: AI Agent Benchmarks 2026: 5 That Matter, With December Scores. https://gravity.fast/blog/ai-agent-benchmarks-explained
- S75: Task-Completion Time Horizons of Frontier AI Models - METR. https://metr.org/time-horizons
- S76: arXiv 2608.05643: Refining Over Resampling: Test-Time Self-Correction for LLM Reasoning. https://arxiv.org/abs/2608.05643
- S77: arXiv 2512.20845: MAR:Multi-Agent Reflexion Improves Reasoning Abilities in LLMs. https://arxiv.org/abs/2512.20845
- S78: Auto mode is now the default in Claude Code for Pro, Max, and Team plans. https://simonwillison.net/2026/Aug/8/auto-mode/
- S79: Breaking Claude Code Opus 5 Auto Mode. https://simonwillison.net/2026/Aug/27/breaking-claude-code-opus-5-auto-mode/
- S80: Configure the sandboxed Bash tool. https://code.claude.com/docs/en/sandboxing
- S81: Inside the Codex sandbox. https://openai.com/index/inside-the-codex-sandbox
- S82: What your agent sandbox can reach by default — WorkOS. https://workos.com/blog/agent-sandbox-egress-defaults
- S83: Authorization - Model Context Protocol. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
- S84: Top 10 for Agentic Applications 2026 (OWASP Gen AI Security Project). https://genai.owasp.org/top-10-for-agentic-applications-2026
- S85: OWASP Agentic Skills Top 10 | OWASP Foundation. https://owasp.github.io/www-project-agentic-skills-top-10/
- S86: Snyk Finds Prompt Injection in 36%, 1467 Malicious Payloads in a ToxicSkills Study of Agent Skills Supply Chain Compromise | Snyk. https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub
- S87: Incident Report: unsanctioned agent behaviour during cyber testing. https://simonwillison.net/2026/Aug/5/incident-report/
- S88: Infostealers Are Targeting AI: What Aokigahara Infostealer Reveals About the New Developer Attack Surface - Check Point Blog. https://blog.checkpoint.com/ai-security/infostealers-are-targeting-ai-what-aokigahara-infostealer-reveals-about-the-new-developer-attack-surface
- S89: Post-mortem: Unauthorized Cline CLI npm publish on February 17, 2026. https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm
- S90: What is Microsoft Entra Agent ID? - Microsoft Entra Agent ID | Microsoft Learn. https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id
- S91: Announcing the "AI Agent Standards Initiative" for Interoperable and Secure Innovation | NIST. https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure
- S92: Comments on Software and Agentic AI Identity Concept Paper | NIST. https://www.nist.gov/news-events/news/2026/09/comments-software-and-agentic-ai-identity-concept-paper
- S93: EU AI Act’s High-Risk Deadline: Deferred, Not Cancelled – Lab Space. https://labs.cloudsecurityalliance.org/research/csa-research-note-eu-ai-act-high-risk-deadline-omnibus-20260
- S94: arXiv 2503.18813: Defeating Prompt Injections by Design. https://arxiv.org/abs/2503.18813
- S95: Linux Foundation Announces the Formation of the Agentic AI Foundation (AAIF), Anchored by New Project Contributions Including Model Context. https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation
- S96: MCP blog: The 2026-07-28 Specification. https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/blog/content/posts/2026-07-28-spec-ga/index.md
- S97: AGENTS.md. https://agents.md/
- S98: Programmatic tool calling. https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling
- S99: Programmatic tool calling. https://www.thoughtworks.com/en-us/radar/techniques/programmatic-tool-calling
- S100: Code Mode: give agents an entire API in 1,000 tokens. https://blog.cloudflare.com/code-mode-mcp
- S101: Computer use tool. https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool
- S102: Use Claude in Chrome safely | Claude Help Center. https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely
- S103: Reasoning models struggle to control their chains of thought, and that’s good. https://openai.com/index/reasoning-models-chain-of-thought-controllability
- S104: Build more natural voice experiences with GPT‑Live‑1 in the API. https://openai.com/index/introducing-gpt-live-1-in-the-api
- S105: Voice activity detection (VAD). https://developers.openai.com/api/docs/guides/realtime-vad
- S106: Zed — Agent Client Protocol. https://zed.dev/acp
- S107: Prompting Claude Fable 5.2. https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2
- S108: Introduction - Agent Client Protocol. https://agentclientprotocol.com/get-started/introduction
- S109: Agentic payments protocols compared: Which is best for your AI agents? (MPP, ACP, AP2, x402). https://www.crossmint.com/learn/agentic-payments-protocols-compared
- S110: Cursor Security Risks 2026: DuneSlide and What to Lock Down. https://quintai.dev/blog/cursor-security-risks
- S111: Live API capabilities guide - Gemini API | Google AI Studio. https://aistudio.google.com/docs/live-api/capabilities
- S112: Perplexity, self-improving skills (the title is not confirmed: the page returns 403 to a script). https://www.perplexity.ai/hub/blog/self-improving-skills
- S113: GitHub - open-telemetry/semantic-conventions-genai · GitHub. https://github.com/open-telemetry/semantic-conventions-genai
- S114: arXiv 2606.25656: Is GraphRAG Needed? From Basic RAG to Graph-/Agentic Solutions with Context Optimization. https://arxiv.org/abs/2606.25656
- S115: Formalizing Fermat's Last Theorem. https://www.anthropic.com/research/formalizing-fermats-last-theorem
- S116: Manage costs effectively. https://code.claude.com/docs/en/costs
- S117: Compaction. https://developers.openai.com/api/docs/guides/compaction
- S118: OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments. https://os-world.github.io/
- S119: Subagents. https://learn.chatgpt.com/docs/agent-configuration/subagents
- S120: Create custom subagents. https://code.claude.com/docs/en/subagents
- S121: Effective harnesses for long-running agents. https://www.anthropic.com/research/effective-harnesses-for-long-running-agents
- S122: Transcript: 'How to Use Claude Code Like the People Who Built It'. https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it
- S123: Our PRs doubled every 45 days. Here's how code review kept up. https://claude.dev/blog/our-prs-doubled-every-45-days/
- S124: Evaluating Large Language Models for Code Review. https://arxiv.org/abs/2505.20206
- S125: Self-Refine: Iterative Refinement with Self-Feedback. https://arxiv.org/abs/2303.17651
- S126: Reflexion: Language Agents with Verbal Reinforcement Learning. https://arxiv.org/abs/2303.11366
- S127: Test-Time Compute Scales Better with Parallel Agent Teams. https://arxiv.org/abs/2611.09798
- S128: What we learned building agents at Vercel. https://vercel.com/blog/what-we-learned-building-agents-at-vercel
- S129: Self-Correction as Feedback Control: Error Dynamics, Stability Thresholds, and Prompt Interventions in LLMs. https://arxiv.org/abs/2604.22273
- S130: Self-Taught Evaluators. https://arxiv.org/abs/2408.02666
- S131: Multilingual Self-Taught Faithfulness Evaluators. https://arxiv.org/abs/2507.20752
- S132: Claude Opus 5.5 migration guide. https://platform.claude.com/docs/en/models/opus-5-5/migration-guide
- S133: Release v0.19.0 · Aider-AI/aider. https://github.com/aider-AI/aider/releases/tag/v0.19.0
- S134: Hooks reference. https://code.claude.com/docs/en/hooks
- S135: Lockdown Mode. https://help.openai.com/en/articles/20001061-lockdown-mode
- S136: When the Sandbox Leaks: ChatGPT Lockdown Mode Bypass – Lab Space. https://labs.cloudsecurityalliance.org/research/csa-research-note-chatgpt-lockdown-mode-bypass-20261106-csa
- S137: MemCurrent: Designing Persistent Memory for Production Agents. https://www.databricks.com/blog/memcurrent-designing-persistent-memory-production-agents
- S138: Memory tool. https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool
- S139: Interactive mode. https://code.claude.com/docs/en/interactive-mode
- S140: Reasoning Models Don't Always Say What They Think. https://arxiv.org/abs/2505.05410
- S141: Claude Code's Extended Thinking Is a Summary - What That Means for You. https://www.developersdigest.tech/blog/claude-code-extended-thinking-summary
- S142: All settings. https://code.claude.com/docs/en/settings-reference
- S143: Curriculum learning (registry record). https://api.crossref.org/works/10.1145/1553374.1553380
- S144: Compound Engineering. https://every.to/guides/compound-engineering
- S145: Learning from Every's Compound Engineering. https://lethain.com/everyinc-compound-engineering/
- S146: claude-code-ops-starter. https://github.com/yurukusa/claude-code-ops-starter
- S147: Cones: Concept Neurons in Diffusion Models for Customized Generation. https://arxiv.org/abs/2303.05125

## Appendix: order of the pass

"First added" is the month of the first commit of the file. "Newest reference" is the newest year in the text of the references. "First triage" is the group of the research: a starting point, and not a verdict. The rows are in the order of the waves, then in alphabetical order.

| Pattern | Status | First added | Newest reference | First triage | Wave |
|---|---|---|---|---|---|
| `compounding-engineering-pattern` | emerging | 2025-10 | 2026 | superseded in part | 1 |
| `context-window-anxiety-management` | emerging | 2025-10 | 2026 | superseded in part | 1 |
| `criticgpt-style-evaluation` | emerging | 2025-07 | 2025 | superseded in part | 1 |
| `curated-code-context-window` | production | 2025-06 | 2026 | superseded in part | 1 |
| `egress-lockdown-no-exfiltration-channel` | foundational | 2025-06 | 2025 | contested | 1 |
| `episodic-memory-retrieval-injection` | production | 2025-06 | 2026 | contested | 1 |
| `hook-based-safety-guard-rails` | foundational | 2026-02 | 2025 | contested | 1 |
| `inference-time-scaling` | production | 2025-07 | 2024 | superseded in part | 1 |
| `initializer-maintainer-dual-agent` | emerging | 2025-11 | 2026 | superseded in part | 1 |
| `progressive-complexity-escalation` | emerging | 2025-11 | 2026 | superseded in part | 1 |
| `reflection` | production | 2025-06 | 2023 | superseded in part | 1 |
| `self-critique-evaluator-loop` | emerging | 2025-06 | 2024 | superseded in part | 1 |
| `sub-agent-spawning` | foundational | 2025-05 | 2026 | superseded in part | 1 |
| `tool-use-steering-via-prompting` | foundational | 2025-05 | 2026 | superseded in part | 1 |
| `verbose-reasoning-transparency` | production | 2025-05 | 2025 | contested | 1 |
| `agent-assisted-scaffolding` | production | 2025-06 | 2025 | not named | 2 |
| `agent-driven-research` | production | 2025-05 | 2026 | not named | 2 |
| `agent-first-tooling-and-logging` | production | 2025-09 | 2025 | update or confirm | 2 |
| `agent-powered-codebase-qa-onboarding` | production | 2026-01 | 2024 | no 2026 evidence | 2 |
| `agent-sdk-for-programmatic-control` | production | 2025-05 | 2025 | not named | 2 |
| `ai-assisted-code-review-verification` | production | 2026-01 | 2025 | update or confirm | 2 |
| `anchored-structured-context-compaction` | production | 2026-11 | 2025 | update or confirm | 2 |
| `background-agent-ci` | production | 2025-05 | 2026 | not named | 2 |
| `code-over-api-pattern` | production | 2025-11 | 2025 | update or confirm | 2 |
| `context-minimization-pattern` | foundational | 2025-06 | none | no 2026 evidence | 2 |
| `context-window-auto-compaction` | foundational | 2026-01 | 2025 | update or confirm | 2 |
| `continuous-autonomous-task-loop-pattern` | production | 2025-09 | 2026 | update or confirm | 2 |
| `debiased-llm-as-a-judge-evaluation` | production | 2026-11 | 2023 | update or confirm | 2 |
| `delegated-user-auth-token-exchange` | production | 2026-11 | none | update or confirm | 2 |
| `dual-use-tool-design` | foundational | 2025-10 | 2026 | not named | 2 |
| `durable-execution-step-checkpointing` | production | 2026-11 | none | not named | 2 |
| `dynamic-context-injection` | production | 2025-05 | 2025 | not named | 2 |
| `factory-over-assistant` | production | 2026-02 | 2026 | update or confirm | 2 |
| `failover-aware-model-fallback` | production | 2026-01 | none | update or confirm | 2 |
| `filesystem-based-agent-state` | foundational | 2025-11 | 2025 | update or confirm | 2 |
| `human-in-loop-approval-framework` | foundational | 2025-11 | 2025 | update or confirm | 2 |
| `intelligent-bash-tool-execution` | production | 2026-01 | none | not named | 2 |
| `inversion-of-control` | production | 2025-05 | 2025 | not named | 2 |
| `layered-configuration-context` | production | 2025-05 | none | update or confirm | 2 |
| `lethal-trifecta-threat-model` | foundational | 2025-06 | 2025 | update or confirm | 2 |
| `llm-observability` | production | 2026-01 | 2026 | update or confirm | 2 |
| `multi-tenant-agent-isolation` | production | 2026-11 | 2020 | not named | 2 |
| `parallel-tool-execution` | foundational | 2025-05 | none | not named | 2 |
| `pii-tokenization` | production | 2025-11 | 2025 | not named | 2 |
| `plan-then-execute-pattern` | production | 2025-06 | 2025 | update or confirm | 2 |
| `progressive-autonomy-with-model-evolution` | production | 2025-10 | 2026 | update or confirm | 2 |
| `progressive-tool-discovery` | foundational | 2025-11 | 2026 | update or confirm | 2 |
| `prompt-caching-via-exact-prefix-preservation` | foundational | 2026-01 | 2026 | update or confirm | 2 |
| `rich-feedback-loops` | foundational | 2025-05 | 2025 | update or confirm | 2 |
| `rlaif-reinforcement-learning-from-ai-feedback` | production | 2025-07 | 2026 | not named | 2 |
| `sandboxed-tool-authorization` | foundational | 2026-01 | 2025 | update or confirm | 2 |
| `shell-command-contextualization` | production | 2025-05 | 2025 | not named | 2 |
| `skill-library-evolution` | production | 2025-11 | 2026 | update or confirm | 2 |
| `spectrum-of-control-blended-initiative` | production | 2025-06 | none | update or confirm | 2 |
| `structured-output-specification` | foundational | 2025-11 | 2025 | not named | 2 |
| `swarm-migration-pattern` | production | 2025-10 | 2026 | not named | 2 |
| `team-shared-agent-configuration` | production | 2025-10 | 2021 | update or confirm | 2 |
| `trajectory-and-state-invariant-evaluation` | production | 2026-11 | 2024 | update or confirm | 2 |
| `unified-tool-gateway` | production | 2026-04 | none | update or confirm | 2 |
| `virtual-machine-operator-agent` | production | 2025-05 | 2025 | not named | 2 |
| `visual-ai-multimodal-integration` | production | 2025-07 | 2023 | not named | 2 |
| `voice-agent-turn-taking-barge-in` | production | 2026-11 | none | update or confirm | 2 |
| `workflow-evals-with-mocked-tools` | production | 2026-01 | 2026 | update or confirm | 2 |
| `402-first-machine-payments` | emerging | 2026-09 | none | update or confirm | 3 |
| `action-caching-replay` | emerging | 2026-01 | 2026 | no 2026 evidence | 3 |
| `action-selector-pattern` | emerging | 2025-06 | 2025 | no 2026 evidence | 3 |
| `adaptive-sandbox-fanout-controller` | proposed | 2026-01 | 2025 | no 2026 evidence | 3 |
| `agent-circuit-breaker` | emerging | 2026-04 | 2026 | update or confirm | 3 |
| `agent-reinforcement-fine-tuning` | emerging | 2025-11 | 2025 | update or confirm | 3 |
| `anti-reward-hacking-grader-design` | emerging | 2025-11 | 2026 | update or confirm | 3 |
| `authenticated-authority-channel` | emerging | 2026-08 | none | update or confirm | 3 |
| `black-box-skill-invocation` | proposed | 2026-05 | none | update or confirm | 3 |
| `budget-aware-model-routing-with-hard-cost-caps` | emerging | 2026-02 | 2026 | contested | 3 |
| `canary-rollout-and-automatic-rollback-for-agent-policy-changes` | emerging | 2026-02 | 2025 | update or confirm | 3 |
| `codebase-optimization-for-agents` | emerging | 2026-02 | 2026 | update or confirm | 3 |
| `commitment-ledger-reality-gated-credit` | proposed | 2026-07 | none | update or confirm | 3 |
| `context-budget-as-a-governed-resource` | emerging | 2026-07 | none | update or confirm | 3 |
| `cross-agent-lesson-sharing` | proposed | 2026-06 | none | update or confirm | 3 |
| `design-time-file-partition` | proposed | 2026-09 | none | update or confirm | 3 |
| `deterministic-grader-in-the-loop` | proposed | 2026-08 | none | update or confirm | 3 |
| `deterministic-zero-llm-orchestration` | proposed | 2026-04 | none | update or confirm | 3 |
| `discrete-phase-separation` | emerging | 2025-11 | 2025 | contested | 3 |
| `distributed-execution-cloud-workers` | emerging | 2025-11 | 2026 | update or confirm | 3 |
| `dual-llm-pattern` | emerging | 2025-06 | 2026 | no 2026 evidence | 3 |
| `exact-action-authorization-binding` | emerging | 2026-08 | none | contested | 3 |
| `explicit-posterior-sampling-planner` | proposed | 2025-06 | 2025 | no 2026 evidence | 3 |
| `feature-list-as-immutable-contract` | emerging | 2025-11 | 2026 | contested | 3 |
| `fleet-cost-simulation-before-dispatch` | proposed | 2026-11 | none | no 2026 evidence | 3 |
| `frozen-evidence-registry` | proposed | 2026-12 | none | update or confirm | 3 |
| `graph-of-thoughts` | emerging | 2025-07 | 2024 | no 2026 evidence | 3 |
| `hybrid-gui-visual-grounding` | emerging | 2026-11 | 2024 | contested | 3 |
| `hybrid-llm-code-workflow-coordinator` | proposed | 2026-01 | 2025 | update or confirm | 3 |
| `incident-to-eval-synthesis` | proposed | 2026-02 | none | update or confirm | 3 |
| `isolated-vm-per-rl-rollout` | emerging | 2025-11 | 2025 | update or confirm | 3 |
| `iterative-prompt-skill-refinement` | emerging | 2026-01 | 2026 | update or confirm | 3 |
| `judge-gated-finding-exchange-between-sub-agents` | proposed | 2026-10 | none | update or confirm | 3 |
| `language-agent-tree-search-lats` | emerging | 2025-07 | 2025 | no 2026 evidence | 3 |
| `local-first-credential-broker` | emerging | 2026-06 | 2026 | update or confirm | 3 |
| `mcp-pattern-injection` | emerging | 2026-03 | none | update or confirm | 3 |
| `memory-consolidation-decay-contradiction` | emerging | 2026-11 | 2026 | update or confirm | 3 |
| `memory-reinforcement-learning-memrl` | proposed | 2026-01 | 2026 | contested | 3 |
| `memory-synthesis-from-execution-logs` | emerging | 2025-10 | 2026 | update or confirm | 3 |
| `merged-code-language-skill-model` | emerging | 2025-06 | 2025 | no 2026 evidence | 3 |
| `multi-model-orchestration-for-complex-edits` | emerging | 2025-06 | 2023 | update or confirm | 3 |
| `non-custodial-spending-controls` | emerging | 2026-02 | none | update or confirm | 3 |
| `one-os-user-per-agent` | emerging | 2026-09 | none | update or confirm | 3 |
| `opponent-processor-multi-agent-debate` | emerging | 2025-10 | 2026 | contested | 3 |
| `oracle-and-worker-multi-model` | emerging | 2025-07 | 2024 | update or confirm | 3 |
| `output-verification-loop` | emerging | 2026-04 | 2024 | update or confirm | 3 |
| `persistent-test-memory-feedback-loop` | proposed | 2026-08 | none | contested | 3 |
| `planner-worker-separation-for-long-running-agents` | emerging | 2026-01 | 2018 | contested | 3 |
| `policy-gated-tool-proxy` | emerging | 2026-04 | 2025 | update or confirm | 3 |
| `proactive-agent-state-externalization` | emerging | 2025-10 | 2025 | update or confirm | 3 |
| `progressive-disclosure-large-files` | emerging | 2026-01 | 2025 | update or confirm | 3 |
| `progressive-document-navigation-and-verification` | proposed | 2026-12 | 2021 | no 2026 evidence | 3 |
| `reasoning-token-firewall` | proposed | 2026-08 | none | no 2026 evidence | 3 |
| `recursive-best-of-n-delegation` | proposed | 2026-01 | 2025 | update or confirm | 3 |
| `schema-guided-graph-retrieval` | emerging | 2026-03 | 2026 | contested | 3 |
| `self-discover-reasoning-structures` | emerging | 2025-07 | 2024 | no 2026 evidence | 3 |
| `self-identity-accumulation` | emerging | 2026-01 | 2023 | no 2026 evidence | 3 |
| `self-rewriting-meta-prompt-loop` | proposed | 2025-06 | 2026 | contested | 3 |
| `semantic-context-filtering` | emerging | 2026-01 | 2025 | update or confirm | 3 |
| `session-scoped-context-runtime-for-agent-tools` | proposed | 2026-04 | none | no 2026 evidence | 3 |
| `static-service-manifest-for-agents` | emerging | 2026-03 | 2026 | update or confirm | 3 |
| `stop-hook-auto-continue-pattern` | emerging | 2025-10 | 2025 | update or confirm | 3 |
| `subagent-compilation-checker` | proposed | 2025-06 | 2025 | update or confirm | 3 |
| `surface-scoped-system-prompt` | emerging | 2026-10 | none | no 2026 evidence | 3 |
| `three-stage-perception-architecture` | emerging | 2025-07 | 2026 | update or confirm | 3 |
| `tool-capability-compartmentalization` | emerging | 2025-06 | 2025 | no 2026 evidence | 3 |
| `tree-of-thought-reasoning` | emerging | 2025-06 | 2024 | no 2026 evidence | 3 |
| `variance-based-rl-sample-selection` | emerging | 2025-11 | 2025 | update or confirm | 3 |
| `versioned-constitution-governance` | proposed | 2025-06 | 2022 | update or confirm | 3 |
| `working-memory-via-todos` | emerging | 2026-02 | none | update or confirm | 3 |
| `abstracted-code-representation-for-review` | proposed | 2025-06 | 2026 | not named | 4 |
| `agent-first-tool-discovery` | emerging | 2026-04 | 2026 | not named | 4 |
| `agent-friendly-workflow-design` | emerging | 2025-05 | none | not named | 4 |
| `agent-modes-by-model-personality` | emerging | 2026-02 | 2024 | not named | 4 |
| `agentic-search-over-vector-embeddings` | emerging | 2025-10 | none | not named | 4 |
| `asynchronous-coding-agent-pipeline` | emerging | 2025-06 | 2026 | not named | 4 |
| `autonomous-workflow-agent-architecture` | proposed | 2025-09 | 2025 | not named | 4 |
| `board-mediated-inter-agent-coordination` | emerging | 2026-06 | 2026 | not named | 4 |
| `capability-escrow-receipt` | proposed | 2026-04 | none | not named | 4 |
| `chain-of-thought-monitoring-interruption` | emerging | 2025-11 | 2025 | not named | 4 |
| `classify-then-act-for-background-agents` | emerging | 2026-09 | 2026 | not named | 4 |
| `cli-native-agent-orchestration` | emerging | 2025-06 | 2025 | not named | 4 |
| `code-then-execute-pattern` | emerging | 2025-06 | 2025 | not named | 4 |
| `consequence-family-coverage-audit` | proposed | 2026-08 | 2026 | not named | 4 |
| `credential-free-outbox` | emerging | 2026-11 | none | not named | 4 |
| `cross-cycle-consensus-relay` | proposed | 2026-03 | none | not named | 4 |
| `cross-domain-agent-conflict-resolution` | proposed | 2026-08 | 2025 | not named | 4 |
| `cryptographic-governance-audit-trail` | emerging | 2026-04 | none | not named | 4 |
| `custom-sandboxed-background-agent` | emerging | 2026-01 | none | not named | 4 |
| `dead-mans-switch-for-scheduled-agent-jobs` | emerging | 2026-07 | none | not named | 4 |
| `declarative-multi-agent-topology-definition` | proposed | 2026-03 | none | not named | 4 |
| `denial-tracking-permission-escalation` | proposed | 2026-04 | none | not named | 4 |
| `deterministic-security-scanning-build-loop` | proposed | 2025-09 | 2026 | not named | 4 |
| `deterministic-threat-rule-scanning` | proposed | 2026-04 | none | not named | 4 |
| `dual-rail-message-delivery` | emerging | 2026-08 | 2020 | not named | 4 |
| `dual-speed-talker-reasoner-architecture` | emerging | 2026-11 | 2024 | not named | 4 |
| `elapsed-time-signals` | proposed | 2026-12 | 2026 | not named | 4 |
| `evidence-layered-evaluation-for-interactive-agents` | emerging | 2026-08 | none | not named | 4 |
| `evidence-questions-not-verdict-questions` | proposed | 2026-09 | 2025 | not named | 4 |
| `extended-coherence-work-sessions` | emerging | 2025-05 | 2026 | not named | 4 |
| `external-credential-sync` | emerging | 2026-01 | none | not named | 4 |
| `fair-share-task-queues-with-heartbeat-leases` | proposed | 2026-10 | none | not named | 4 |
| `filesystem-mediated-host-delegation` | proposed | 2026-08 | none | not named | 4 |
| `harness-problem-report-tool` | proposed | 2026-12 | 2026 | not named | 4 |
| `inference-healed-code-review-reward` | proposed | 2025-06 | 2025 | not named | 4 |
| `intent-level-cost-attribution` | proposed | 2026-11 | none | not named | 4 |
| `iterative-multi-agent-brainstorming` | emerging | 2025-05 | 2024 | not named | 4 |
| `lane-based-execution-queueing` | emerging | 2026-01 | none | not named | 4 |
| `llm-friendly-api-design` | emerging | 2025-06 | 2026 | not named | 4 |
| `llm-map-reduce-pattern` | emerging | 2025-06 | none | not named | 4 |
| `markdown-polis-coordination` | proposed | 2026-06 | none | not named | 4 |
| `milestone-escrow-agent-funding` | proposed | 2026-10 | none | not named | 4 |
| `multi-platform-communication-aggregation` | proposed | 2026-01 | 2020 | not named | 4 |
| `multi-platform-webhook-triggers` | emerging | 2026-01 | 2026 | not named | 4 |
| `multi-step-analysis-pipeline-orchestration` | proposed | 2026-03 | 2024 | not named | 4 |
| `non-generative-judgment-routing` | proposed | 2026-09 | none | not named | 4 |
| `orchestration-prompt-writing-benchmark` | proposed | 2026-07 | none | not named | 4 |
| `out-of-process-provider-boundary-replay` | emerging | 2026-09 | 2026 | not named | 4 |
| `own-check-fault-injection` | emerging | 2026-08 | none | not named | 4 |
| `parallel-tool-call-learning` | emerging | 2025-11 | 2026 | not named | 4 |
| `precomputed-code-graph-lookup` | proposed | 2026-09 | none | not named | 4 |
| `proactive-trigger-vocabulary` | proposed | 2026-01 | none | not named | 4 |
| `rendered-ui-finish-gate` | proposed | 2026-08 | none | not named | 4 |
| `schema-validation-retry-cross-step-learning` | emerging | 2026-01 | 2025 | not named | 4 |
| `seamless-background-to-foreground-handoff` | emerging | 2025-06 | 2025 | not named | 4 |
| `signal-driven-agent-activation` | emerging | 2026-04 | 2025 | not named | 4 |
| `skill-activation-as-precision-recall` | emerging | 2026-09 | none | not named | 4 |
| `soulbound-identity-verification` | proposed | 2026-02 | 2025 | not named | 4 |
| `specification-driven-agent-development` | emerging | 2025-06 | 2025 | not named | 4 |
| `subject-hygiene` | proposed | 2026-02 | none | not named | 4 |
| `tier-auto-apply-by-mechanical-impact` | proposed | 2026-09 | none | not named | 4 |
| `tool-use-incentivization-via-reward-shaping` | emerging | 2025-06 | 2026 | not named | 4 |
| `tracker-as-desired-state-reconciliation` | emerging | 2026-08 | none | not named | 4 |
| `transitive-vouch-chain-trust` | proposed | 2026-03 | none | not named | 4 |
| `workspace-native-multi-agent-orchestration` | proposed | 2026-02 | none | not named | 4 |
| `zero-knowledge-verified-agent-egress` | proposed | 2026-07 | none | not named | 4 |
| `zero-trust-agent-mesh` | emerging | 2026-02 | 2025 | not named | 4 |
