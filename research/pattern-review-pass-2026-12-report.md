# Pattern review pass, December 2026: findings and record

This report holds the findings of the research for the review pass over `patterns/`. It also holds the record of that pass: its method, its decisions, and a table of results for each wave. The research date is 2026-12-10. The catalogue had 200 patterns at commit `c4d31db`.

An AI agent did the research and wrote this report (Claude Code, model `glm-5.4`). The maintainer approved the plan on 2026-12-10. Each quote in this report passed a check of exact text against its page on 2026-12-10 and 2026-12-11.

## Summary

1. 88 of the 200 patterns entered the catalogue before December 2025. 56 of them have no reference from 2026.
2. The front matter had no field for the date of a check against a current model. The date next to "Updated" on a pattern page is the date of the last change to the file.
3. The baseline for agents moved in 2026. Current models need fewer instructions and less scaffolding. Some features of Claude Code now do the work that some patterns describe: automatic compaction, auto memory, effort as the control for reasoning depth, and a classifier that reviews actions in auto mode.
4. The research names 115 patterns. The first triage puts 11 in the group "superseded in part", 15 in "contested", 70 in "update or confirm", and 19 in "no 2026 evidence". The research did not name 85 patterns. The triage is a starting point, not a verdict.
5. The pass gives each pattern one of six verdicts and a review record in the front matter. The body changes only when the verdict needs it.
6. The pass runs in waves: a pilot of 15 patterns, then 48, 70, and 67. One pull request comes every 2 weeks.
7. A second agent opens each cited page again before each pull request. In the research for this report, a second check of the list of corrections changed 7 of its 28 entries. Six entries of the first list were false or too strong.
8. The pilot (wave 1) reviewed 15 patterns on 2026-12-10. The verdicts are `scoped` 5, `changed` 7, `contested` 1, `superseded` 1, `unverified` 1, and `confirmed` 0. Table 3 holds the results. The section after it holds the proposals for the maintainer. The first proposal is the fate of the superseded pattern.
9. Wave 2 reviewed 48 patterns on 2026-12-10 and 2026-12-11. The verdicts are `scoped` 11, `changed` 22, `contested` 2, `superseded` 0, `unverified` 0, and `confirmed` 13. Table 5 holds the results. The table holds all the patterns of the wave. The section after it holds the numbers of the wave, what wave 2 checked, and the proposals for the maintainer.
10. On 2026-12-12, the maintainer delegated the open proposals to the agent: the 7 of the pilot and the 4 of wave 2. The agent decided each one. It retired 1 pattern with a permanent redirect, changed `source` in 1 file, and changed the text of 54 pattern files. The catalogue has 199 patterns. The last section of the results holds each decision with its reason.

## Method

1. Age of each pattern. Three signals show the age: the month of the first commit of the file (`git log --diff-filter=A`), the field `updated_at`, and the newest year in the section References. The appendix lists them for each pattern.
2. Search by theme. Seven search tasks ran in parallel, one per theme: orchestration; context and memory; learning; feedback and evaluation; security; tools and user experience; reasoning scaffolds. Each task searched the web and opened each page that it cites. Each task read the summaries of the patterns of its theme, not each full text.
3. Links. The seven tasks cited 169 links. 142 are distinct. On 2026-12-10, 141 of the 142 return status 200 to a script. The other page returns 403 to a script.
4. Exact text. A script ran 168 checks of exact text on 117 pages for the claims of the seven tasks. More checks followed for the candidate gaps and for the limits of this report.
5. Corrections. The list of corrections to the claims of the seven tasks has 28 entries. 12 entries confirm a claim with more detail. 14 entries give a correction or a narrower statement. In 3 of the 14, the page does not hold a number that a task reports. In 2 entries, a script cannot read the page, so the claim is not checked. The appendix "Corrections to the claims of the seven tasks" lists the 28 entries.
6. This report. A second script compared each quote of this report with a saved copy of its page on 2026-12-10 and 2026-12-11. 250 quotes on 135 pages match. 22 quotes on 16 pages have no saved copy in the work directory; the check of the pilot matched them on 2026-12-10. A third script counts each term of a negative statement of that appendix over the full page. The scripts treat curly and straight quotation marks as equal and remove backticks. Each number that stands outside a quote was read on its page.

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

### Wave 2 (48 patterns)

Wave 2 has 48 patterns in 17 sets of 2 or 3 patterns. The sets are SA, CA, OA, TA, RA, UA, CB, LA, TB, RB, UB, OB, OC, CC, TC, SB, and RC. The review ran on 2026-12-10 and 2026-12-11. The rows are in the order of the commits of the sets, from `22eb4f5` (SA) to `9c5f878` (RC). Three commits after the sets correct the final text: `b255f77`, `e06f50d`, and `84e46da`. Each number on the final text comes from the files at `84e46da`, the last commit that changes a pattern.

One review agent and one verifier worked on each set. The review agents of the first 12 sets (SA to OB) and the verifiers of the first 11 sets (SA to UB) were forks of the session of the coordinator. The other 11 agents were fresh agents. Each fresh agent read a preamble and a file that holds its directive. The review agent read the patterns of the set and their pages, and wrote one proposal for each pattern. The verifier opened each cited page again on a copy of its own and checked each proposal. The review agent then revised its proposals. An apply step wrote the edits and ran the checks. The coordinator read the diff of the trial apply, applied the edit blocks on the branch, and audited each final file.

Table 5. Results of wave 2 (48 patterns).

| `lethal-trifecta-threat-model` | `confirmed` | S5, S78, S79, S148, S149 | "Even the best model in the updated results still fails 24% of scenarios." (S148) | Review record only. | none |
| `sandboxed-tool-authorization` | `changed` | S150, S151, S152, S153 | "Five layers matter:" (S150) | The Solution gets the five policy layers in the order of the documentation. Step 4 of `How to use it` gets the layer that restricts a sub-agent and the `delegateToolsTo` grant. One sentence on the paper now quotes its text. Currency block. | none |
| `pii-tokenization` | `scoped` | S154, S155, S156 | "Reversible tokenization is required when the agent reads a value, reasons about it, and then writes it back." (S154) | `signals` and `anti_signals` state the scope: a write-back of a value for which the model sees only the token, and a hard redaction otherwise. Currency block. | none |
| `context-minimization-pattern` | `scoped` | S5, S157, S158 | "Claude Opus 5.5 resists indirect prompt injection, meaning instructions that arrive through tool results, webpages, and on-screen or browser content, better than any earlier Opus model." (S5) | New `signals` and `anti_signals`: the scope is a model that does not resist prompt injection reliably. One line of the Solution gets a correction. Currency block. | none |
| `anchored-structured-context-compaction` | `scoped` | S25, S48, S117, S159 | "On them, the summary alone kept no more first-window facts than the old code (15.0% vs 16.3%); with lookup tools it kept 43.8%." (S159) | New `signals` and `anti_signals`: the scope is a harness that writes its own summary of the session. One line of Evidence and one Pros line get the numbers of the replay. Currency block. | none |
| `context-window-auto-compaction` | `changed` | S7, S48, S117, S160 | "your conversation is compacted automatically before the context window fills." (S7) | `How to use it` starts with the token trigger of the provider. The recovery of an overflow becomes a fallback with one compaction and one retry, and a new step names what must survive. Six passages get a correction, three of them on the attempt limit of 3. Currency block. | none |
| `continuous-autonomous-task-loop-pattern` | `changed` | S4, S5, S7, S13, S41, S161, S162 | "Set a completion condition with /goal and Claude keeps working until it’s met, a model judges it impossible, or an error you have to fix clears the goal." (S41) | Four items of the Solution and step 3 of the steps lose the two subagents and the exponential backoff. The first item gets the fact that the model no longer needs a reset of the context. `How to use it` gets a bullet on `/goal`. Currency block. | none |
| `plan-then-execute-pattern` | `scoped` | S1, S13, S40, S122, S158, S163, S164 | "Avoid prescribing steps unless their order or completeness matters." (S1) | `signals` and `anti_signals` get the condition: the order or the completeness of the steps matters, or a person must approve the plan. The section on plan mode says that plan mode does not fix the sequence of tool calls. The bullet on the gain of 2 to 3 times becomes a dated statement, and two quotations of References hold the words of the page. Currency block. | none |
| `progressive-autonomy-with-model-evolution` | `confirmed` | S1, S3, S4, S5, S13, S165, S166 | "But, as Claude gets more capable, it's important to get out of Claude's way by removing structure that is no longer helpful" (S1) | Review record only. | none |
| `progressive-tool-discovery` | `changed` | S16, S30, S31, S34, S167 | "Tool search is enabled by default: MCP tools are deferred and discovered on demand." (S30) | The paragraph `When to enable` says that Claude Code and the Agent SDK enable tool search by default. Two new bullets cover `anthropic/alwaysLoad` and the caching of `tools/list` in the revision of 2026-07-28 of MCP. Currency block. | none |
| `unified-tool-gateway` | `changed` | S168, S169, S170, S171 | "Method and tool names travel in the Mcp-Method and Mcp-Name HTTP headers, so gateways can route and authorize on headers directly." (S169) | `How to use it` gets one bullet on the revision of 2026-07-28 of MCP: no session handshake, the method name in an HTTP header, and two revisions on one endpoint. Currency block. | none |
| `agent-first-tooling-and-logging` | `changed` | S16, S34, S172, S173 | "log to stderr (stdio) or use OpenTelemetry instead of Logging." (S16) | The bullet on output drops the word verbose and asks for compact output when the agent is the only reader. Steps 2 and 4 use OpenTelemetry and the same condition. Currency block. | none |
| `debiased-llm-as-a-judge-evaluation` | `contested` | S68, S69, S174, S175 | "ensembling multiple judges helps mitigate SPB, but without fully eliminating it" (S174) | The Solution says Reduce and no longer Remove. One Pros line loses its absolute form. Trade-offs gets one bullet on the measured limits. Currency block. | none |
| `trajectory-and-state-invariant-evaluation` | `confirmed` | S69, S176 | "it’s often better to grade what the agent produced, not the path it took" (S69) | Review record only. | none |
| `workflow-evals-with-mocked-tools` | `contested` | S69, S176, S177, S178 | "Treat a broken hard invariant as a release blocker and a score drop as something to investigate." (S176) | Trade-offs gets one bullet of counter-evidence: a structural check can gate a release. Currency block. | none |
| `human-in-loop-approval-framework` | `changed` | S7, S19, S163, S179 | "With Claude Code v2.1.283 or later, auto mode is the built-in starting permission mode for interactive terminal and VS Code sessions." (S163) | Two lines of `How to use it` state the rule of the `ask` list in auto mode and follow the revision of 2026-07-28 of MCP. One line of References loses a quotation that its page does not hold. Currency block. | none |
| `spectrum-of-control-blended-initiative` | `confirmed` | S19, S163, S180 | "Among new users, roughly 20% of sessions use full auto-approve, which increases to over 40% as users gain experience." (S19) | Review record only. | none |
| `agent-assisted-scaffolding` | `scoped` | S180, S181, S182 | "Plan Mode creates detailed implementation plans before writing any code." (S180) | `signals` gets a third item: you want to review or fix the file structure before the core logic is written. One line of References gets the case of one word. Currency block. | none |
| `dynamic-context-injection` | `changed` | S7, S183, S184, S185 | "Custom commands have been merged into skills." (S184) | Custom commands become skills: Claude Code loads the body of a skill only when Claude uses it, and Claude can start a skill by itself. The line on the mechanisms of Claude Code gets a correction. Currency block. | none |
| `filesystem-based-agent-state` | `scoped` | S7, S13, S29, S186 | "Most current models have a 1M-token window and compaction happens on its own, so running out is rare." (S7) | `signals` and `anti_signals` get the scope: an interruption, or a small model that reaches its context limit in one session. The example of LangChain gets the name of the class that the package defines. Currency block. | none |
| `layered-configuration-context` | `scoped` | S7, S29, S97, S187 | "Claude reads the repo itself. Only write down what isn’t in there." (S7) | `signals` and `anti_signals` get the scope: instructions that the agent cannot read in the repository or work out by itself. The body corrects the line on the project layer and the note on auto memory. Currency block. | none |
| `skill-library-evolution` | `changed` | S52, S54, S65, S184, S188 | "In a regular session, skill descriptions are loaded into context so Claude knows what’s available, but full skill content only loads when invoked." (S184) | Discovery and step 4 describe a harness that supports Agent Skills. `How to use it` gets a paragraph on a gate for each skill that the agent writes. Two lines of Trade-offs state the condition. Currency block. | none |
| `rich-feedback-loops` | `confirmed` | S67, S70 | "We’ve found that giving your agent a way to verify its work with a strong feedback loop makes all the difference." (S67) | Review record only. | none |
| `ai-assisted-code-review-verification` | `changed` | S4, S67, S123, S124, S189 | "We also built a set of classifiers that identify the risk and the scope of impact of any change." (S123) | Three bullets of `How to use it` become five: tune the reviewer on the outcomes of your own changes, sort each change by its risk and its scope of impact, and measure the outcomes after the merge. Currency block. | none |
| `agent-sdk-for-programmatic-control` | `confirmed` | S190, S191, S192, S193, S194, S195, S196, S197, S198 | "Use the Agent SDK to run Claude Code programmatically from the CLI, Python, or TypeScript." (S190) | Review record only. | none |
| `intelligent-bash-tool-execution` | `confirmed` | S199, S200, S201, S202, S203, S204, S205, S206, S207 | "Warning: No terminal was provided on this paired device. Use a command that does not need one." (S202) | Review record only. | none |
| `code-over-api-pattern` | `changed` | S98, S99, S100, S156, S208, S209, S210, S211 | "On a 75-tool project-management agent benchmark, enabling programmatic tool calling reduced billed input tokens by roughly 38 percent with no change in task accuracy." (S98) | The implementation steps start with the feature of the platforms: the code execution tool of the Claude API with `allowed_callers`, then Code Mode of Cloudflare. Two lines of Evidence get the figures of 2026. Currency block. | none |
| `failover-aware-model-fallback` | `changed` | S72, S212, S213 | "Before rotating profiles or changing models, the runner attempts bounded same-model recovery for temporary rate limits and provider failures." (S212) | The source retries the same model first, and auth and billing errors advance after a change of credential. One layer owns the retries. The allowlist does not filter the fallbacks. A dead link in References gets its live copy, the second edition. Currency block. | none |
| `llm-observability` | `confirmed` | S172, S214 | "each model request carries a W3C traceparent header set to the claude_code.llm_request span’s context" (S172) | Review record only. The documentation of Claude Code, modified 2026-12-10, describes a span for each model request and a metric for cost. Some attributes follow the conventions of OpenTelemetry for generative AI, which are still in development. | none |
| `background-agent-ci` | `changed` | S215, S216, S217, S218 | "CI completed - When a GitHub check finishes on a pull request or branch." (S215) | `How to use it` gets one bullet: the loop starts from a CI trigger of the platform. The body names the cloud agents of Cursor by their new name. Currency block. | none |
| `shell-command-contextualization` | `changed` | S139, S219, S220 | "Claude responds to the command output automatically once it lands in the transcript" (S139) | Two lines say that the Gemini CLI and the Cursor CLI document the prefix too. `How to use it` gets one bullet with the defaults of the shell mode of Claude Code. Currency block. | none |
| `team-shared-agent-configuration` | `changed` | S7, S29, S122, S184, S221 | "Custom commands have been merged into skills." (S184) | Five lines of the body state the skills, the trust dialog for the allow rules and the hooks, and the condition for `AGENTS.md`. The block quotation and one line of References get the words of the page. Currency block. | none |
| `voice-agent-turn-taking-barge-in` | `scoped` | S104, S222, S223 | "Realtime speech-to-speech services (like Gemini Live and OpenAI Realtime) handle interruption detection on the provider side." (S223) | `signals` and `anti_signals` state the scope: a pipeline that you assemble from speech-to-text, a language model, and text-to-speech. One sentence of Evidence holds for a regular tool only. Currency block. | none |
| `agent-driven-research` | `changed` | S224, S225, S226, S227 | "It runs multiple searches that build on each other and decides what to look into next based on what it finds." (S224) | The Solution says that the source lists four types of AI web search, and not three levels. `How to use it` gets a last bullet: start with the research mode or the web search tool of the provider. Currency block. | none |
| `factory-over-assistant` | `changed` | S7, S218, S228, S229 | "starts a session in a new worktree, the desktop app runs several of these side by side, and cloud sessions run them in the cloud instead of on your machine." (S7) | Step 3 of `How to use it` gets the three conditions for a run without supervision. One line names the two editors and the date of the announcement of Amp. One line of References holds the words of the page. Currency block. | none |
| `swarm-migration-pattern` | `changed` | S7, S122, S228 | "For one big mechanical change across many files, /batch migrate every handler to the v2 response helpers splits the work into 5 to 30 units and shows you the plan." (S7) | `How to use it` gets a paragraph on `/batch` of Claude Code. One line of Trade-offs gets the measured result of Asana. Two lines of References hold the exact words of the page. Currency block. | none |
| `durable-execution-step-checkpointing` | `confirmed` | S230, S231, S232, S233, S234, S235, S236, S237, S238 | "Completed LLM calls aren't repeated, preserving both token spend and wall-clock time." (S230) | Review record only. | none |
| `inversion-of-control` | `confirmed` | S1, S19, S41, S42, S44, S239 | "As users gain experience with Claude Code, they tend to stop reviewing each action and instead let Claude run autonomously, intervening only when needed." (S19) | Review record only. | none |
| `parallel-tool-execution` | `changed` | S7, S13, S240, S241, S242 | "Independent, read-only operations are usually safe to run in parallel for lower latency." (S240) | `How to use it` gets two bullets: the format of the results of a batch, and a batch action for two tools. The bullet of Trade-offs on the context gets the state of the current models. Currency block. | none |
| `agent-powered-codebase-qa-onboarding` | `scoped` | S7, S51, S183, S243, S244, S245, S246 | "Broad codebase searches go to the built-in Explore agent." (S7) | `signals` and `anti_signals` state the scope: an index that the organization already runs over a large repository, or an index that the harness supplies. Two lines of References get the words of the captions of a video. Currency block. | none |
| `prompt-caching-via-exact-prefix-preservation` | `changed` | S16, S47, S117, S242, S247, S248, S249, S250 | "Whether an MCP server change does this depends on whether tool search defers the session’s MCP tools, the default on supported models" (S247) | The core insight names the breakpoints of the two vendors. The row of the tool list and the paragraph on MCP servers get the deferred definitions of tool search and the opt-in of the revision of 2026-07-28. Currency block. | none |
| `dual-use-tool-design` | `changed` | S52, S122, S184, S251, S252 | "Custom commands have been merged into skills." (S184) | `How to use it` names skills in the bullet on slash commands. The sentence on academic support says that the survey reports no test of one interface that humans and agents share. References gets the exact words of one quotation. Currency block. | none |
| `virtual-machine-operator-agent` | `changed` | S80, S81, S253, S254, S255 | "Each session gets its own fresh Linux container on Anthropic-managed infrastructure, with common languages, databases, and utilities already installed." (S253) | `How to use it` starts with the sandbox that the platform ships. A second bullet says when a team builds its own machine. Currency block. | none |
| `visual-ai-multimodal-integration` | `scoped` | S101, S256, S257, S258 | "Each patch is a 28×28-pixel block of the image, referred to as a visual token." (S257) | `signals` and `anti_signals` state the scope: a loop on screenshots or video, a pipeline with many images, or a self-hosted open model. Trade-offs loses the line on larger model requirements. Currency block. | none |
| `delegated-user-auth-token-exchange` | `confirmed` | S79, S83, S84, S90, S170, S259, S260, S261, S262, S263 | "MCP servers MUST only accept tokens that are valid for use with their own resources. MCP servers MUST NOT accept or transit any other tokens." (S83) | Review record only. | none |
| `multi-tenant-agent-isolation` | `confirmed` | S78, S79, S80, S84, S247, S264, S265, S266, S267, S268, S269, S270, S271, S272, S273 | "Multi-tenant agent isolation needs an enforcement boundary that holds regardless of what the application or agent does." (S264) | Review record only. The Evidence section attributes one quotation to the paper of NSDI 2020, and the README of Firecracker holds it. The report lists the line for the maintainer. | none |
| `rlaif-reinforcement-learning-from-ai-feedback` | `scoped` | S130, S274, S275, S276, S277, S278, S279, S280, S281 | "So even when the reward comes from a model, that model is trained on checks you can execute." (S274) | `signals` and `anti_signals` state the scope: you train the policy or the reward model yourself, and the domain has no check that can serve as the reward. The note of Trade-offs loses its date and names the self-critic of one report. A dead link in References gets the live announcement of CriticGPT, on indirect evidence. Currency block. | none |
| `structured-output-specification` | `confirmed` | S128, S282, S283, S284, S285, S286, S287, S288 | "Every major provider now supports this. They all call it structured output. They all use constrained decoding under the hood." (S282) | Review record only. | none |

The triage was a starting point.

- Of the 28 patterns in the group *update or confirm*, 14 got `changed`, 7 got `confirmed`, 5 got `scoped`, and 2 got `contested`.
- Of the 18 patterns that the research did not name, 8 got `changed`, 6 got `confirmed`, and 4 got `scoped`.
- Of the 2 patterns in the group *no 2026 evidence*, 2 got `scoped`.

No pattern got `superseded` or `unverified`. No set proposes a change of `status`.

The front matter changed in four ways. `updated_at` changed for the 35 patterns that got a currency block: 24 had 2026-10-13, 5 had 2026-11-23, 3 had 2026-11-25, and 3 had one other date each. The 10 patterns of the sets SA, CA, OA, and TA got 2026-12-10, and the 25 others got 2026-12-11. The 13 patterns with `confirmed` keep their `updated_at`. Each of the 48 files holds `last_reviewed` and `review_verdict`. `signals` changed in the 11 files with `scoped`, and `anti_signals` in 10 of them. `## References` changed in 10 files, each for a permitted case:

- A quotation that the page does not contain, in 8 files. `plan-then-execute-pattern`, `swarm-migration-pattern`, and `agent-powered-codebase-qa-onboarding` get the exact words of the page in two lines each. `factory-over-assistant` and `team-shared-agent-configuration` get them in one line. `agent-assisted-scaffolding` gets the case of one word. `human-in-loop-approval-framework` loses a quotation in one line. `dual-use-tool-design` gets the words that stand between two sentences of the transcript (S122).
- A dead link with a live copy, in 2 files. `failover-aware-model-fallback`: the address of the first edition of Release It! fails with a certificate error. The line now links the second edition, and it gives the year of that edition. `rlaif-reinforcement-learning-from-ai-feedback`: the address of the announcement of CriticGPT answers HTTP 404 after a redirect. No archive copy of the old page exists, so nobody compared the two texts. The new page is the announcement of CriticGPT that the link text names (S280). The link text says June 2024 now, because the page shows June 27, 2024.

### What wave 2 checked

The sets followed the steps of the sections on the work for one pattern and on verification. The counts come from the proposals, the reports of the verifiers, the logs of the apply step, and the transcripts of the agents.

1. Review. 17 review agents wrote 48 proposals. Each proposal holds the verdict, the table of the claims, the edits, and the quotes with their source. The final proposals hold 2,350 quotes on 532 saved pages at 384 addresses.
2. Verification. 17 verifiers opened the pages again on their own copies. Their reports check 2,238 quotes. 2,214 are on the copy of the verifier. 7 are checks of absence, and the verifier confirms each. 12 are not on that copy, because the page changed between the two copies: a date stamp in the metadata of pages of Claude Code, one sentence of the page on goals, the title of the page on Bash sandboxing, or the line on the latest release in the documentation of OpenClaw. One quotation holds on a raw file of a README, and the verifier opened the page of GitHub that shows that file with spaces around the signs. One quotation is the old line of a reference of `dual-use-tool-design`. The verifier looked for it, to confirm that the page does not hold it. 3 are on the copy of the review only: two fetches of the verifier returned no text, and one file changed after the snapshot. Each of the 48 reports agrees with the verdict of its proposal.
3. Items of the verifiers. The 48 reports list 171 items. 169 items are applied. 2 items are applied in part. A set holds from 6 items (UB and OC) to 19 items (OB). Each proposal changed after its verification.
4. Limits of the agents. 8 agents stopped on the usage limit of the model API for 5 hours. The review agents of OA, TA, RA, and UA stopped at 23:41 to 23:46 UTC on 2026-12-10. The review agent of OB stopped at 09:49 UTC on 2026-12-11, and the verifiers of TB, RB, and UB stopped at 09:37 to 09:41 UTC. Each agent resumed its work about 8 to 10 hours later, after the reset of the limit. After the stop, these agents made 2, 9, 16, 97, 23, 0, 17, and 4 calls. The transcripts of the agents hold 8 stops on a rate limit of requests: the review agents of OA, CA, RA, and RC, and the verifier of OC. Three of them came between 20:20 and 20:27 UTC on 2026-12-11, when 5 or 6 agents ran at one time. The API rejects a request for about 4 minutes, and the agent then continues with its context. The session of the coordinator stopped 2 times on the usage limit, at 23:43 UTC on 2026-12-10 and at 09:41 UTC on 2026-12-11. The maintainer started it again each time.
5. Corrections after the revision of the proposals. The coordinator changed the final text of 4 files: a comment in the code example of `context-window-auto-compaction` and the first sentence of the block of `ai-assisted-code-review-verification` (both before the commit of the set), one quotation of `voice-agent-turn-taking-barge-in` (commit `b255f77`), and the link texts of two citations in the new bullet of Trade-offs of `debiased-llm-as-a-judge-evaluation` (commit `84e46da`). The coordinator also changed new text in 4 proposals before their commit: the date label of the Tools page of MCP in the block of `prompt-caching-via-exact-prefix-preservation`, the label of one bullet in `factory-over-assistant`, and two paraphrases in the blocks of `virtual-machine-operator-agent` and `visual-ai-multimodal-integration` that named more than their pages. The builder of this report then found 5 sentences of 40 to 47 words in the 3 blocks of the set CA. Commit `e06f50d` shortens them. The second sentence of the block of `anchored-structured-context-compaction` no longer says that each compaction updates the sections in place. Its fourth sentence no longer says that you control less. The coordinator accepted 5 dates by hand, because the audit reads no date in the form of the page. The files `dates-accepted.txt` of CA, RA, TB, and TC hold the lines. The section `Coordinator` of 27 proposals holds the record of this work and the decision of the coordinator on each edit that the rules limit. Of its notes, 5 say that the pattern gets the review record only. 10 notes explain a result of a check and changed nothing: 4 for a text NONE (UA, CB, CC, and UB), 2 for a number that a page holds in another form (RA and RB), and 4 for a date that a page shows in another form (RA, TB, and TC).
6. Exact text. A script checked each text in double quotes in the added lines of the 48 files against saved pages. The added lines are the lines of the diff from the commit before the wave to the last commit that changes a pattern. They hold 23 such texts. 18 are on a saved page as written. 5 get the result NONE, and a check by hand confirms each: 3 are quotations of a transcript with a time or a snippet on each line, and 2 are texts with an ellipsis. The 56 strings in double quotes in `signals` and `anti_signals` are scope statements and not quotations.
7. Numbers. The check read 534 numbers in the same added lines. It looked for each number on the saved pages of the proposal of its pattern (532 pages over the 48 patterns). Each number is on a saved page, except 3 tokens that are parts of date labels: `11`, `06`, and `09`.
8. Currency blocks. The 35 blocks hold 122 source references to 98 distinct addresses: 28 addresses that the report cites before wave 2 and 70 addresses that the wave adds. 16 of them are in a proposal and in no row of Table 5. The date labels are 58 dates of publication, 39 dates of modification, and 25 pages without a date. Each block has 3 to 5 sentences: 27 with 5 sentences and 7 with 4 sentences and 1 with 3 sentences. 0 blocks hold a sentence of more than 35 words. The limit is 35 words. The script `blocksent.py` counts the words of each sentence of the 50 blocks of the branch: 15 of the pilot and 35 of this wave.
9. Audit of the final files. A script checks each final file. It counts the sentences of the block and the words of each sentence. It checks the title and the date label of each source of the block on a saved page, the count of items in the two lists, `updated_at`, and `review_verdict`. The result is 2 or 3 files in a set and 0 problems in each set. After the last commit, the three checks ran again on the diff of the whole wave, with the script `wavefinal.sh`. That run gives 0 problems in the 17 sets, the same 5 texts NONE, and the same 3 numbers not found.
10. Cost. The transcripts of the 34 agents hold 2,278 tool calls: 1,573 by the review agents and 705 by the verifiers. A pattern costs about 47 calls, and a set from 79 calls (CB) to 247 calls (SA). The notes of the state file give counts for 9 sets, and these counts differ from the transcripts. The other 8 sets have no count in the note.

The checks on the branch pass on the final text:

1. `bun run test` passes 170 tests and fails none, in the log of each set.
2. The logs of the 14 sets CA, RA, UA, CB, LA, TB, RB, UB, OB, OC, CC, TC, SB, and RC hold `build:data exit 0` and the exit 0 of `validate:patterns` and `validate:patterns:content`. The logs of the sets SA, OA, and TA hold the output of the three commands and no error.
3. `validate:patterns:content` warns that patterns have no review record: 182 of 200 after SA and 137 of 200 after RC. It warns one time on length in each of the 16 sets from CA on: `context-window-auto-compaction` has 222 lines.
4. The audit of all links. No set ran `bun run audit:citations --all-links` in its apply step, so lesson 3 of the pilot did not reach the sets. The coordinator ran it two times on a copy of the final branch on 2026-12-11. The copy sends the user agent `link-check/1.0`, and it skips the 3 addresses of the personal site of the maintainer, as the order of the pass asks. The run of the pilot did not skip them: it checked the 3 addresses with the generic user agent only. The audit read the 200 patterns: the 131 identifiers of arXiv resolve, and it checked 704 addresses. The first run, on `9c5f878`, found 2 errors in one line that the set RA added. Commit `84e46da` corrects that line. The second run, on `84e46da`, reports 0 errors and 18 warnings. 5 warnings are dead links. One is in `progressive-autonomy-with-model-evolution`, line 184, and proposal 2 names it. The 4 others are in patterns outside wave 2. 10 warnings name a repository on GitHub that moved, and 3 connections closed before an answer came. One of the 3 is line 82 of `unified-tool-gateway`. Two addresses that the audit of the pilot reported are corrected in wave 2: the first edition of Release It!, and the address of the announcement of CriticGPT. The apply step calls the audit from wave 3 on, and it stops on an error in a file of the set.

### Proposals for the maintainer

A proposal is not a change. The maintainer approves each one before a change. The rules of the pass permit a change of the body only for a claim that a source contradicts, and a change of `## References` only for a dead link or for a quotation that the page does not hold. So the sets left many points open. The sections Open doubts of the 48 proposals hold 503 bullets, each with the line of the pattern and the saved page. The main points follow.

1. The field `summary` of eight patterns. The pass does not change a `summary`.

   - `continuous-autonomous-task-loop-pattern`. The summary says that subagents pick the next task and that each task runs in a fresh context. The body now says that the agent that does the work picks the next task. Proposed text: `Runs a loop that picks the next task from a todo file, executes it, commits it, and waits out rate limits`.
   - `context-window-auto-compaction`. The summary describes the recovery of an overflow only. The body starts with the token trigger. Proposed text: `Compacts a session when the tokens cross a threshold, with capped reserve headroom and validation of the transcript, and retries once after an overflow`.
   - `debiased-llm-as-a-judge-evaluation`. The summary says that the pattern removes the systematic distortions. The sources of 2026 support the word reduces.
   - `failover-aware-model-fallback`. The summary says that the source fails fast on auth and billing errors. The source now advances the fallback after a change of credential (S212). Proposed text: `Classifies each model failure by reason and falls back along a model chain for retryable errors, after a change of credential for auth and billing errors, and stops on user aborts`.
   - `agent-driven-research`. The summary says that the agent fans out parallel search workers. Research in Claude runs on Claude Opus 5.5 and runs several searches that build on each other (S224).
   - `swarm-migration-pattern`. The summary says 10 or more parallel subagents. The sources of 2026 give other counts: 5 to 30 units for `/batch` (S7) and up to four agents at Asana (S228).
   - `anchored-structured-context-compaction`. The summary says that the pattern keeps exact details. The replay shows that facts are still lost without a lookup of the stored history (S159).
   - `visual-ai-multimodal-integration`. The summary says that the pattern adds multimodal models to the agent. A current frontier model reads one image in the same request as the text. The pattern earns its cost for a loop on screenshots or video, for a pipeline with many images, or for a self-hosted open model. Proposed change: describe the integration that remains. The review proposes no text.

2. Lines of References that need a change in another pull request. The link of each line is alive, or the line holds no quotation.

   - A dead address with a live copy. `progressive-autonomy-with-model-evolution`: the address of the Latent Space article returns HTTP 404, and the live copy is at `https://latent.space/p/harness-eng`. `plan-then-execute-pattern`, lines 67 and 78: the address of the LangGraph tutorial leads to a page without the tutorial. The post of LangChain of 2023-05-10 can replace it. `llm-observability`, line 123: the link goes to a directory that holds only a note that the conventions moved. The document of the spans is in the repository `open-telemetry/semantic-conventions-genai` now, and it has the status Development (S214). `pii-tokenization`: the reference to Presidio uses the old address, which is alive and says that the page moved. The new address is `https://data-privacy-stack.github.io/presidio/`.
   - A link text that differs from the title of the page. `context-minimization-pattern` (the second reference) and `human-in-loop-approval-framework`: the text says Building Companies with Claude Code, and the title of the page is How three YC startups built their companies with Claude Code. `agent-sdk-for-programmatic-control`, line 94: the text is the title of an earlier version of the page, which is Run Claude Code programmatically now (S190). `inversion-of-control`: the link text What is an agent? is not the title of the page of Willison, and the link is alive. `rlaif-reinforcement-learning-from-ai-feedback`, line 108: the text names the paper of RLAIF without the words RLAIF vs. RLHF that start the title of the page (S276).
   - A line that states what the page does not hold.

     - `progressive-tool-discovery`, line 161: the page positions tool search as the answer for 20 or more tool sets. The page says 10 or more tools (S31).
     - `unified-tool-gateway`, line 120: 414 tools and 1,810 skills for ToolRouter. The page shows 430 tools.
     - `agent-first-tooling-and-logging`, line 83: the range 2024-2025 for MCP as a standard.
     - `context-window-auto-compaction`: the line on `agent-compaction-constants.ts` names an overflow attempt limit that the file of 2026-12-10 does not hold. Two lines link to `context-window-anxiety-management`, a pattern with the verdict `superseded` in the pilot.
     - `filesystem-based-agent-state`, line 195: `FileStore`. The package defines `LocalFileStore` only.
     - `dynamic-context-injection`, lines 78 and 80: line 78 says that the page covers slash commands, and the page shows mentions of MCP resources (S183). Line 80 attributes at-mentions to the transcript.
     - `layered-configuration-context`, line 76: the line attributes the `CLAUDE.md` system to the transcript, which holds spoken mentions only.
     - `ai-assisted-code-review-verification`, line 55: median. The paper says average (S189).
     - `llm-observability`, lines 122, 125, and 126: line 122 gives OpenAI as the author, and the page shows the names of the authors, with Bowen Baker first. Line 125 says `et al.` for one author. Line 126 mixes two papers: its address is the paper of one author, and its title and its name are those of arXiv 2507.11473.
     - `team-shared-agent-configuration`, lines 176 and 177: line 176 lists Claude Code among the agents that read `AGENTS.md`, and Claude Code reads it by fallback only (S29). Line 177 names a study of Alazawi and others (2021) that the review did not find.
     - `factory-over-assistant`, line 175: the line names JetBrains, and the announcement names VS Code and Cursor (S229).
     - `swarm-migration-pattern`: the fifth reference calls the post of Cursor a production use, and the post calls it another experiment (S39). The sixth and the seventh references call two pages practitioner reports; one is a guide and one is a research note of a vendor.
     - `sandboxed-tool-authorization`: the reference on MCP says that the authorization stays at the level of the application. The revision of 2026-07-28 defines it at the level of the transport (S83).
     - `code-over-api-pattern`, line 183: References has no link to the post of February 2026 of Cloudflare that the new line of Evidence names. The review did not open lines 185 to 189.
     - `parallel-tool-execution`, lines 73 and 69: line 73 says that MCP carries a read-only classification in tool schemas. The Tools page of 2026-07-28 names no read-only hint, and it tells clients to consider annotations untrusted (S242). Line 69 says that the two APIs support parallel calls with similar conditional patterns, and the two pages leave the execution order to the harness (S240).
     - `inversion-of-control`: the References name version 3 of arXiv 2508.03858, and the page is at version 4 of 2025-11-18.
     - `prompt-caching-via-exact-prefix-preservation`, line 177: the line dates the post of Codex 2026-09-11, and the page shows 2026-01-23 (S248).
     - `agent-powered-codebase-qa-onboarding`: the References give EMNLP 2024 as the venue of the paper of RepoAgent. The abstract page on arXiv shows no venue, and the README of the repository cites the paper as an entry of arXiv.
     - `dual-use-tool-design`, lines 173 and 174: line 173 gives the old title of arXiv 2505.00753 and says that it validates shared interfaces. The abstract and the full text report no test of one interface that humans and agents share. Line 174 says that the paper of arXiv 2506.09420 argues for tools for both humans and agents from the start, and the abstract does not say it. A search of the full text for from the start, shared interface, and same tools finds no match.
     - `rlaif-reinforcement-learning-from-ai-feedback`, line 110: the line says that the RLHF Book documents production adoption of AI-feedback and preference pipelines through 2025-2026. The home page describes a book on RLHF and post-training, and it does not use those words (S279).
     - `structured-output-specification`: the reference to Vercel names `generateObject`. Its page shows the `Output` object of version 7 now (S287). The primary source of Vercel of 2025-11-06 uses `generateObject` (S128).
   - A quotation in a pattern with the verdict `confirmed`, which permits no edit. `rich-feedback-loops`, line 67: the phrase give it errors, not bigger prompts is in quotation marks, and no page of the two episodes holds it. Proposed line, with the words of episode 1 in single quotes: `* [Raising An Agent - Episode 1 (March 2025)](https://ampcode.com/podcast/episode-1) - Thorsten Ball: 'it turns out if you give a model the same kind of feedback, it gets better at writing code'`. `progressive-autonomy-with-model-evolution`, lines 147 and 178: each quotation differs from the page by one or two words (S122). `inversion-of-control`, line 67: the line holds `It's a big bird, it can catch its own food.`, and the page holds `it's a big bird and can catch its own food`.
   - A quotation that differs by one letter. `dual-use-tool-design`, line 175: the quotation starts with a capital letter (Tools were built), and the page has a lowercase letter at that word (S122). The line drops words before everything is dual use, and it marks that with an ellipsis. The page holds the words, so the line does not change.

3. Lines of the body that a source contradicts in part, and that the rules did not permit.

   - `lethal-trifecta-threat-model` (`confirmed`). The note on terminology has no source. The resistance of the current models is better than that of the models of the primary source (S5), and the rules for `confirmed` permit no block.
   - `progressive-autonomy-with-model-evolution` (`confirmed`). The row of the table on step-by-step procedures gives no condition, and S1 gives one: prescribe no step unless its order or its completeness matters. The section on the real example names models of October 2025 and shows no date. Proposed change: add the date to the heading of the section.
   - `spectrum-of-control-blended-initiative` (`confirmed`). The pattern keeps the names Cursor and Background Agents. The page of the cloud agents says "Cloud Agents were formerly called Background Agents." (S218).
   - `durable-execution-step-checkpointing` (`confirmed`). Evidence, line 87, quotes Cloudflare with `a self-contained, individually retryable unit of work`. The page says that each step is a self-contained, individually retryable component of a Workflow (S233).
   - `inversion-of-control` (`confirmed`). Line 58 gives a target of more than 80% for an autonomy win-rate, and no page read holds it. Proposed change: give the source, or remove the number.
   - `continuous-autonomous-task-loop-pattern`. Line 65 of the Mermaid diagram says exponential backoff. The script waits until the reset time that the error message names (S162). The diagram and the example still show the two subagents of the original script.
   - `sandboxed-tool-authorization`. The pattern says that `exec` allows `apply_patch` in four places. The configuration page gives the rule for `write` and no rule for `exec` (S152). The functions of the code blocks are not in the files of the source.
   - `anchored-structured-context-compaction`. Line 93 names three rules: to preserve, to add, and to update. The review found no source for the three rules.
   - `context-window-auto-compaction`. Line 172 says that the Pi coding agent supplies the compaction core. The import paths of the file are all inside OpenClaw.
   - `progressive-tool-discovery`. The first signal (line 21) says 20 or more tools. The guidance of Anthropic says 10 or more tools (S31).
   - `unified-tool-gateway`. The Cons do not name the risk of tool poisoning in an aggregated catalog, which is the first risk of MCP on one page of 2026 (S170).
   - `agent-first-tooling-and-logging`. Line 28 can get one sentence on flat arguments: a test of Microsoft (S251) on the input of a CLI found that a JSON payload in place of arguments lowered the correctness of two models.
   - `workflow-evals-with-mocked-tools`. The anti-signal on a strict CI gate is too absolute. Proposed anti-signal: `Only a judge score must gate the release, since that score is not stable from run to run`.
   - `human-in-loop-approval-framework`. The field `based_on` says that the SDK of HumanLayer is deprecated. The page of the repository does not say so.
   - `agent-assisted-scaffolding`. Plan mode is the checkpoint that the pattern describes. The maintainer can consider a merge with `specification-driven-agent-development`, which is in the list `related`.
   - `dynamic-context-injection`. The lists can get the condition of a corpus that is too large to read (S185). The review found no page that documents the range `@file.ts:10-50` of line 31. Line 81 says that the repository map of Aider uses tree-sitter, which the review did not verify.
   - `layered-configuration-context`. Line 65 advises a measure of a retrieval hit-rate, and no page speaks of it. Proposed bullet for that line: Check the files with `/doctor prompt-audit` before you add a layer. Line 29 says that the agent merges the layers in an intelligent way, and no page says how Claude Code merges them. Line 24 and the diagram (line 42) show a path for the enterprise layer; the documentation gives one managed location for each system (S29).
   - `ai-assisted-code-review-verification`. The Pros line names multi-agent debate and self-critique loops. A second reviewer is often worse than a tuned primary reviewer (S67). Proposed line: `* **Pros:** Reduces time spent on routine review tasks; enables consistent enforcement of coding standards; can identify issues humans miss.` References can get S123, S4, or S67.
   - `rich-feedback-loops` (`confirmed`). An explicit instruction to verify causes over-verification on Claude Opus 5 (S4). Proposed addition after the sentence on Claude Sonnet 4.5: `With Claude Opus 5 and later, do not add an instruction that asks the model to verify its work: the model does that by itself, and the instruction costs tokens. Give the model the signal from the tools instead.`
   - `agent-sdk-for-programmatic-control` (`confirmed`). Line 78 and `anti_signals` give real-time streaming as a reason to avoid the pattern, and the SDK streams responses in real time (S198). The example (lines 59 to 61) sets no permission mode. A headless run starts in Manual mode, and a call that needs approval is denied in that mode (S190). Line 78 gives a limit of more than 100 calls per second with no source. Trade-offs can name Managed Agents, a hosted harness that runs the loop of the agent in a sandbox in the cloud (S191).
   - `code-over-api-pattern`. Lines 31, 53, and 66 give the figure of 150,000 tokens for rows of data, and the source gives it for definitions of tools. Lines 71 to 85 attribute two layers and one sentence to Cloudflare Code Mode, and the two pages of Cloudflare hold none of these words (S100). Line 48 gives a cause with no source. Line 133 says 100 or more items with no source. Trade-offs can get a bullet on the attack surface of the execution of code. The file does not define API and MCP at their first use.
   - `intelligent-bash-tool-execution` (`confirmed`). Lines 29 and 34 say that the tool detects when a command needs a pseudo-terminal. The tool has a parameter `pty` with the default false, and the caller sets it (S199). The module `node-pty` of the pattern is `@lydell/node-pty` in the snapshot (S206). Lines 36 and 165 disagree on the signals of macOS. Line 192 can mention the limit of 30 minutes for a command in the background (S207).
   - `background-agent-ci`. The pages of the documentation of Cursor use the name Grok Build in their text. If the new name is preferred: `Grok Build Cloud Agents (formerly Cursor Background Agents)`. The front matter holds `slug: background-agent-ci` (line 14) and `id: background-agent-with-ci-feedback` (line 15). Proposed change: examine which field the site uses.
   - `failover-aware-model-fallback`. The signal of line 10 says that blind retries waste calls on auth or billing errors. That holds for a retry on the same credential. The source never skips the primary model (S212), and the pattern adds no line for that exception. The two sources disagree on errors that the classifier does not know (S72, S212).
   - `shell-command-contextualization`. A banner on the page of Gemini CLI says that the CLI was replaced by Antigravity CLI on 2026-06-18 (S219). The maintainer decides if the pattern must name the successor.
   - `team-shared-agent-configuration`. Line 130 says that most platforms merge layered configurations. The review read no page of another harness.
   - `voice-agent-turn-taking-barge-in`. Line 99 describes a pre-synthesized hold message with words that no saved page holds. The documentation shows pre-synthesized audio for a message that the developer defines.
   - `agent-driven-research`. Line 44 says that SERP APIs impose a limit of 32 keywords. The source says that most SERP APIs accept a maximum of 32 keywords. Proposed text: `(most SERP APIs accept a maximum of 32 keywords)`. The Trade-offs give a cost of 5 to 10 times that of single-round retrieval, and the review found no source for it. The measured figure of Anthropic is about 15 times the tokens of a chat (S227). The fourth reference says three search levels, and the page lists four types of AI web search.
   - `factory-over-assistant`. Line 70 names the model GPT-5.2 and 10 agents. The page of episode 10 names GPT-5-to-Codec Medium and a task of 45 minutes. Proposed text: `With a model like GPT-5-to-Codec Medium that can run an async task of 45 minutes, watching it in a sidebar is wasteful.` Line 26 gives an interval of 30 to 60 minutes with no source. Line 163 is a blockquote with words that the page does not hold. Proposed text, with the words of the page in single quotes: `> 'For that 1%, they only need to do the last 20% of their work in the editor. And we think we can get that to 10% or 1%.'`
   - `swarm-migration-pattern`. Line 104 is a blockquote that drops words of the page and changes the first letter. The exact words of the passage are in the notes of the set OB. The tips on optimization give numbers with no source: a batch of about 10 files and 10 to 20 agents.
   - `parallel-tool-execution`. The Pros bullet on the alignment of the model keeps Claude Sonnet 4.5. A page of Anthropic of 2026 says that Claude Opus 4.5 largely removed that behavior (S13).
   - `agent-powered-codebase-qa-onboarding`. Line 42 says that the founders of Cursor describe Q&A and search as the main entry point. The captions of the video give one use case and not the word main. Proposed text: `the Cursor team describes Q&A and search as one use case when onboarding to an unfamiliar codebase`.
   - `prompt-caching-via-exact-prefix-preservation`. The revision of 2026-07-28 of MCP says also that a server returns the tools of `tools/list` in a deterministic order (S16). That supports the rule of the pattern on the order of the tools, and the body edit does not add it.
   - `dual-use-tool-design`. Line 53 prints a quotation with a capital letter at the start of the second sentence, and the page has a lowercase letter there (S122). Line 133 says that humans can trigger hooks manually. The hooks page describes execution that is automatic only, and a menu `/hooks` that is read-only. The examples of lines 126 and 127 (GitHub CLI `--json`, kubectl and AWS CLI `-o json`), the limit of 100 calls per second in line 169, and the quotation of Doug McIlroy in line 183 have no cited source. The test of Microsoft (S251) is on the input of a CLI, and the review found no measurement of 2026 on the output of a CLI.
   - `virtual-machine-operator-agent`. Line 24 says that the agent is trained or designed to operate the machine. No page read says that a model is trained for a VM. The page of the computer use tool says that Anthropic trained the model to resist prompt injections (S101). Line 36 lists Modal under microVMs, and the page of Modal speaks of sandboxes and containers. Bash sandboxing in Claude Code is off until the user runs `/sandbox` (S80).
   - `visual-ai-multimodal-integration`. The example (lines 44 to 53) makes one analysis call per image and a second call with the analyses. The vision page of Claude sends the image and the text in one request (S257). Line 174 names detail levels, a parameter of OpenAI (S258), and the text names no provider. The cascading approach of that line has no source.
   - `rlaif-reinforcement-learning-from-ai-feedback` (`scoped`). Line 18 gives a cost of $1 or more for one annotation. The paper estimates $0.06 for one AI label and $0.67 for one human label (S278). Proposed text: `(the RLAIF paper estimates that labeling by an LLM is over 10 times cheaper than human annotation)`. Line 29 says that most production systems use hybrid approaches, and line 84 advises a combination for critical applications. No page read says so, and the paper saw no gain from a combination in its setup. Line 93 says that AI feedback is more consistent than the feedback of human annotators, and no page of the set holds it.
   - `structured-output-specification` (`confirmed`). Lines 154 and 177 say that the output is guaranteed to match the schema. Anthropic writes that the output follows the schema in most cases, and it lists refusals and a limit of tokens (S285). OpenAI writes that the guarantee holds for an output that is not a refusal (S284). Proposed change: one bullet in `Handle validation failures` for refusals and `max_tokens`. Line 180 says built-in constraint enforcement. The grammar of Anthropic has no numerical constraint and no string constraint (S285). Line 163 says 3 attempts standard, and the number 3 is on no page. The code examples of lines 87 and 149 name `gpt-4`. Proposed change: name a current model in the two examples. The pattern does not list one cost: a change of the format invalidates the prompt cache of the thread (S285).
   - `delegated-user-auth-token-exchange` (`confirmed`). Step 4 of `How to use it` says that the server can decline to add an `act` claim. RFC 8693 says that the authorization server decides whether it issues a composite token. It says that an actor token that the policy does not accept gives the error `invalid_request` (S259). Proposed change: the word decide in place of decline. Step 3 says product, and the RFC says Cartesian product (S259).
   - `multi-tenant-agent-isolation` (`confirmed`). The second bullet of Evidence attributes a quotation to the paper of NSDI 2020. The paper does not hold the sentence, and the README of Firecracker holds it (S273). Proposed change: attribute the quotation to the README. The quotations of OWASP are in three sections of the PDF of December 2025, and the pattern groups them as advice of the document (S270). The Solution and step 6 use the word broker, and the page of the source does not use it (S265).

4. Decisions that cover more than one pattern.

   - Links to `context-window-anxiety-management`. The pilot gave that pattern the verdict `superseded`, and its fate is proposal 1 of the pilot. Lines in two patterns link to it: the Pros and one link in `context-minimization-pattern`, and two lines of References in `context-window-auto-compaction`.
   - The name of the products of Cursor. The banner of one page says "Cursor is now Grok Build" (S220). Five patterns keep the names Cursor or Background Agents: `spectrum-of-control-blended-initiative`, `background-agent-ci`, `shell-command-contextualization`, `agent-assisted-scaffolding`, and `agent-powered-codebase-qa-onboarding`.
   - The verdict of `code-over-api-pattern`. The verdict `changed` rests on a feature of the platforms that is not on by default: a request must add the code execution tool and the field `allowed_callers` (S98). The verdict `confirmed` is the alternative. Then the two corrections of Evidence become proposals.
   - A dead link without an archive copy. The rules permit a change of `## References` for a dead link with a live copy. For `rlaif-reinforcement-learning-from-ai-feedback`, the live page is the announcement that the link text names (S280), and no archive copy proves that the dead address held the same text. The maintainer can keep the new line or restore the old one.

Table 6. Points that stay open in the 48 patterns.

| Pattern | What stays open |
|---|---|
| `lethal-trifecta-threat-model` | The note on terminology has no source: two searches found no text of AI safety that uses the term in that sense. No dated source tests a model of the Claude 5.5 family. The benchmark is a product of a vendor of red teaming, and its page shows no date of the second run. |
| `pii-tokenization` | No source reports a measured result on a current frontier model. The sources of 2026 are guides of vendors. Four claims of the pattern have no source that the review opened. A risk has no source of 2026: an injected instruction that makes the agent send a token to a tool outside the workflow. |
| `sandboxed-tool-authorization` | The pattern says that `exec` allows `apply_patch` in four places, and the configuration page gives the rule for `write` only (S152). The functions of the code blocks are not in the files of the source. The documentation of the product is the only source for the `delegateToolsTo` grant. |
| `anchored-structured-context-compaction` | The replay is one evaluation by one project, with an OpenAI model as the judge. The held-out chains come from one session. Line 93 names three rules to preserve, to add, and to update, and no source holds them. |
| `context-minimization-pattern` | The scope by class of model rests on pages of vendors and on two abstracts. The review found no test of 2026 on a small or open model. The benefit for compliance is an inference: the two rules exist, and neither page speaks about the prompt of a model. The third reference describes the compaction of Codex and not this pattern. |
| `context-window-auto-compaction` | The summary describes the recovery of an overflow only. Line 172 says that the Pi coding agent supplies the compaction core, and the review could not confirm it. Two identifiers of the pattern are in no file of the source of 2026-12-10. The review found no official page of Cursor or of GitHub Copilot on their compaction. |
| `continuous-autonomous-task-loop-pattern` | The summary still says that subagents pick the next task. No source of 2026 compares the loop in a shell with `/goal` on a current model. The verdict rests on the description of the feature (S41) and on S1. The diagram and the example still show the two subagents of the original script. |
| `plan-then-execute-pattern` | The address of the LangGraph tutorial leads to a page without the tutorial, in the body and in References. The review did not confirm that a comment on Hacker News is a statement of Boris Cherny, so the body does not cite it. The new third anti-signal is a rule of thumb from S1 and from the interview (S122). No source of 2026 measures where the boundary is. |
| `progressive-autonomy-with-model-evolution` | The address of the Latent Space article in References returns HTTP 404. Lines 147 and 178 hold quotations that differ from the page by one or two words (S122). The section on the real example names models of October 2025 and shows no date. The video of Thorsten Ball was not opened. |
| `agent-first-tooling-and-logging` | The bullet of Thorsten Ball on unified logging (lines 26 and 79) has no citable source. The statement of Kenton Varda is from September 2025, and the review found no test of 2026 for it. The cap of 10,000 tokens is the default of a harness and not a limit of a model. |
| `progressive-tool-discovery` | The tweet of Thariq (line 164) was not opened. The number of line 31 and the threshold of line 164 are not checked. The accuracy numbers are from November 2025 and name Claude Opus 4 and Claude Opus 4.5. Line 161 of References says 20 or more tool sets, and the page says 10 or more tools (S31). |
| `unified-tool-gateway` | Line 120 of References states 414 tools and 1,810 skills for ToolRouter, and the page shows 430 tools. The Cons do not name the risk of tool poisoning in an aggregated catalog (S170). The support of four gateways for the revision of 2026-07-28 was not checked. |
| `debiased-llm-as-a-judge-evaluation` | No source that the review read measures the biases on the models of the end of 2026. The preprint of Koo and colleagues was 16 days old on the date of the review, and the review read it in part. The documentation of Anthropic advises a grader model with thinking on (S68), and the pattern does not have that advice. |
| `trajectory-and-state-invariant-evaluation` | The numbers of OSWorld describe the first version of 2024, and two later versions followed. The review found no number for a current model. The successor of tau-bench scores a run with a semantic judge, and its scores are not comparable with the old leaderboard. No source of 2026 scores trajectory assertions as a separate metric. |
| `workflow-evals-with-mocked-tools` | The anti-signal on a strict CI gate is too absolute for December 2026. The snippet of the workflow uses versions of two actions that the review did not check. No source of 2026 gives a requirement for the fidelity of a mock. The measured run of OpenRouter covers three cases and three runs on each model (S176). |
| `human-in-loop-approval-framework` | The data of S19 are of late 2025 and early 2026, and the page names no model for the telemetry. The evaluation with 1,053 paid testers is a report of a third party. The page of the primary source has another title than the text of its link in References. Two parts of the pattern were not tested by a page: a timeout denies the operation, and the framework keeps a record of who approved. |
| `spectrum-of-control-blended-initiative` | No source is a test on a model. The pattern keeps the names Cursor and Background Agents, and the page of the cloud agents gives the new name (S218). The two links of DOI did not open with the user agent of the review. The survey of 203 developers finds that autonomy varies more between developers than between activities, and the pattern does not name the developer. |
| `agent-assisted-scaffolding` | No source of 2026 measures the handoff of a scaffold only. The scope rests on the documentation of plan mode (S180), on the forecast of Amp (S181), and on the survey of Stack Overflow (S182). The captions of the video have no names of speakers. The figures of 46% and of 66% are of the survey of 2025. |
| `dynamic-context-injection` | References, line 80, attributes at-mentions to the transcript, and the page holds slash commands only. Line 78 says that the page of the common workflows covers slash commands, and the page shows mentions of MCP resources (S183). The review found no page that documents the range of a mention in line 31. The review did not verify that the repository map of Aider uses tree-sitter. |
| `filesystem-based-agent-state` | References, line 195, names `FileStore`, and the package defines `LocalFileStore` only. No page says that a small model reaches its context limit in one session. The review read the default branch of LangChain and did not unpack the released package. The lines on memory-mapped files and on MessagePack were not checked. |
| `layered-configuration-context` | References, line 76, attributes the `CLAUDE.md` system to the transcript, which holds spoken mentions only. No page says how Claude Code merges the layers (line 29) or speaks of a retrieval hit-rate for configuration files (line 65). The diagram and the Solution show a path for the enterprise layer that the documentation gives in one managed location (S29). |
| `skill-library-evolution` | The review found no measurement of 2026 on Claude Opus 5.5 or on GPT-5.6 with a skill library. S54 gives two numbers for one result of Claude Haiku 4.5: 100% in the summary and 98.3% in the conclusion. The results come from the blog of the authors of the tool. |
| `rich-feedback-loops` | Line 67 of References puts a phrase in quotation marks that no page of the two episodes holds. The half of the pattern on human feedback has no source of 2026 in either direction. The paragraph on the observed correlation has no source that the review can open. The sentence that names Claude Sonnet 4.5 as a modern model describes a model of 2025. |
| `ai-assisted-code-review-verification` | Line 55 of References says median, and the paper says average (S189). The Harvard study is a PDF that the review did not open, and the secondary sources disagree on its numbers. The References hold no result of 2026. The block cites one result of S123 and leaves out two others, because a block has five sentences at most. |
| `agent-sdk-for-programmatic-control` | The pattern says that the rename happened in September 2025, and no page shows the month. Line 78 gives a limit of more than 100 calls per second with no source. Line 78 and `anti_signals` give real-time streaming as a reason to avoid the pattern, and the SDK streams responses in real time (S198). The example sets no permission mode, and a headless run starts in Manual mode (S190). |
| `intelligent-bash-tool-execution` | The sketch (lines 44 to 150) is a model and not a copy of the source: five names of functions are in no file without tests. Lines 29 and 34 say that the tool detects when a command needs a pseudo-terminal, and the tool has a parameter with the default false (S199). Lines 36 and 165 disagree on the signals of macOS. The changelog shows no date for version 2.1.285 (S207). |
| `code-over-api-pattern` | The verdict `changed` rests on a feature that is not on by default. Lines 31, 53, and 66 give the figure of 150,000 tokens for rows of data, and the source gives it for definitions of tools. Lines 71 to 85 attribute two layers and one sentence to Cloudflare Code Mode, and the two pages of Cloudflare hold none of these words (S100). Lines 185 to 189 of References were not opened by the review. |
| `failover-aware-model-fallback` | The summary says that the source fails fast on auth and billing errors, and the source now advances the fallback after a change of credential (S212). The source never skips the primary model, and the pattern adds no line for that exception. The two sources disagree on errors that the classifier does not know (S72, S212). The configuration example names models of 2024 and 2025. |
| `llm-observability` | Line 126 of References mixes two papers. Line 125 says `et al.` for one author, and line 122 gives OpenAI as the author. The link of line 123 goes to a directory that holds only a note that the conventions moved; the document of the spans has the status Development (S214). The pages of Datadog did not open, so the review did not verify the code example (lines 77 to 86). |
| `background-agent-ci` | The pages of the documentation of Cursor use the name Grok Build, and no page explains the relation between the two names. The changelog lists a post on the general availability of GitHub Agentic Workflows (S217), which the review did not open. The review opened no page of OpenHands. The front matter holds a `slug` and an `id` that differ (lines 14 and 15). |
| `shell-command-contextualization` | The page of Gemini CLI shows a banner that says that the CLI was replaced by Antigravity CLI on 2026-06-18 (S219), and the page still documents the prefix. The page of the Cursor CLI says that Cursor is now Grok Build (S220). The review found no page of 2026 on the terminal of the IDE. No page says that the prefix originates from IPython, and no source contradicts it. |
| `team-shared-agent-configuration` | References, line 176, lists Claude Code among the agents that read `AGENTS.md`, and Claude Code reads it by fallback only (S29). Line 177 names a study of Alazawi and others (2021) that the review did not find. Line 130 says that most platforms merge layered configurations, and the review read no page of another harness. The page of S184 changed between the two copies. |
| `voice-agent-turn-taking-barge-in` | The words of line 99 on a pre-synthesized hold message are on no saved page, and the documentation shows pre-synthesized audio for a message that the developer defines. The instruction text of `WaitReassuranceLLMExtension` is not on the page of the documentation of Pipecat. The sentence on the text that reached the user is a quotation of the source code of LiveKit, which the review did not open. The license of the models of LiveKit was not checked, and the scope rests on documentation. |
| `agent-driven-research` | The line on the four subsystems has no source: the review read the abstract of the survey only. The Trade-offs give a cost of 5 to 10 times that of single-round retrieval with no source. The measured figure of Anthropic is about 15 times the tokens of a chat (S227). The page of the help center names Claude Opus 5.5 and shows no date (S224). |
| `factory-over-assistant` | Line 70 names the model GPT-5.2 and 10 agents, and the page of episode 10 names GPT-5-to-Codec Medium and 45 minutes. Line 26 gives an interval of 30 to 60 minutes with no source. Line 131 was not checked: two addresses of the documentation of GitHub returned 404. The blockquote of line 163 holds words that the page does not hold. |
| `swarm-migration-pattern` | The blockquote of line 104 drops words of the page and changes the first letter, and the rules permit no edit of that quotation in the body. The summary says 10 or more parallel subagents, and the sources of 2026 give other counts: 5 to 30 units for `/batch` (S7) and up to four agents at Asana (S228). The tips on optimization give numbers with no source. |
| `durable-execution-step-checkpointing` | The verdict rests on pages of vendors of engines, and no page says whether `gemini-3.1-flash-lite` is a frontier model. Evidence (line 87) quotes Cloudflare with words that its pages do not hold now; the page calls a step a self-contained, individually retryable component of a Workflow (S233). The page of the Sagas paper returned HTTP 403, and the page on long-running agents of the Agent SDK did not open. No page measures the savings from skipped calls. |
| `inversion-of-control` | References, line 67, holds a quotation that the page of the podcast does not hold word for word. Line 58 gives a target of more than 80% for an autonomy win-rate, and no page holds it. The References name version 3 of an arXiv paper that is at version 4, and the link text of the page of Willison is not the title of that page. The Evidence section calls the definition the common definition, and Anthropic writes that no agreed-upon definition exists (S19). |
| `parallel-tool-execution` | References, line 73, says that MCP carries a read-only classification in tool schemas. The Tools page of 2026-07-28 names no read-only hint, and it tells clients to consider annotations untrusted (S242). Line 69 says that the two APIs support parallel calls with similar conditional patterns, and the two pages leave the execution order to the harness (S240). The page of Anthropic shows no date, and the dated support for the value of parallel calls is an abstract. |
| `agent-powered-codebase-qa-onboarding` | The first triage said no 2026 evidence, and the sources of 2026 move the pattern to `scoped`. Line 42 says that the founders of Cursor describe Q&A and search as the main entry point, and the captions give one use case and not the word main. The venue EMNLP 2024 of one reference is not verified. No page describes a code graph in a shipped coding agent, and no page measures the cost or the gain of an index. |
| `prompt-caching-via-exact-prefix-preservation` | References, line 177, dates the post of Codex 2026-09-11, and the page shows 2026-01-23 (S248). The pages of the two vendors on prompt caching show no date. Line 60 names two models of Claude at a read rate of 0.025x, and the page lists two more (S250). One result on three providers was read as an abstract only, and it names no model. |
| `dual-use-tool-design` | The Core principle (line 53) prints a capital letter where the page has a lowercase letter (S122). Lines 173 and 174 of References give a support that the pages do not hold, and line 175 starts a quotation with a capital letter. Line 133 says that humans can trigger hooks manually, and the hooks page describes execution that is automatic only. The test of Microsoft (S251) is on the input of a CLI, and the review found no measurement of 2026 on the output of a CLI. The examples, the limit of 100 calls per second, and the quotation of Doug McIlroy have no cited source. The page at the address of the slash commands of Claude Code shows the skills page now, and the tag `slash-commands` stays. |
| `virtual-machine-operator-agent` | The source of the pattern is on the personal site of the maintainer, and the rules of the pass do not permit a script to open that site. The quotation of Amjad Masad comes from that page, and the post on X was not searched. Line 24 says that the agent is trained or designed to operate the machine, and no page read says so. Line 36 lists Modal under microVMs, and its page speaks of sandboxes and containers. Bash sandboxing in Claude Code is off until the user runs `/sandbox` (S80). The review did not determine whether the sandbox of Gemini CLI is on from the start (S289). The reference to ReAct is background from 2022. OSWorld 2.0 is available since 2026-06-26 (S118), and the review did not read its results. |
| `visual-ai-multimodal-integration` | The example (lines 44 to 53) makes one analysis call per image and a second call with the analyses, and the vision page of Claude sends the image and the text in one request (S257). Line 174 names detail levels, a parameter of OpenAI (S258), and the text names no provider. The guide of Google on vision returned only its title, so Google is covered by the post on Gemini 4 Hydrogen (S256) only. The pages of Claude and OpenAI on vision show no date. LLaVA is a model of 2023, and the review checked no result of 2026 on an open multimodal model. The summary describes work that a frontier model does without the pattern. |
| `rlaif-reinforcement-learning-from-ai-feedback` | The verdict rests on S274, a community article of one author that reviews public training reports. The post of Anthropic (S275) names no model, and it does not say that the rankings train a reward model. The cost of $1 or more for one annotation is on no page, and the paper gives other figures (S278). No page of 2026 covers a model that is trained for writing quality. The change of References rests on indirect evidence, because no archive copy of the dead address exists. |
| `structured-output-specification` | The pages of OpenAI, Anthropic, and the AI SDK show no date, and they name the newest models. The dated test of 2026 (S282) is a post of a vendor of a gateway, it used one schema, and all its tests ran in May 2026. The guide of Gemini could not be read, because the page renders with a script. Two claims of the Pros are too absolute: the guarantee of the schema, and the constraints in the grammar. The reference to Vercel names a function that its page does not show now (S287). |
| `delegated-user-auth-token-exchange` | The pages of RFC 8693 and of RFC 9700 show the month only, so the two standards have no full date. No source of 2026 binds a deployment of MCP to token exchange: the authorization page of the revision of 2026-07-28 (S83) has no occurrence of token exchange. The pattern says that no public data counts confused-deputy incidents in agents, and two web searches found no count. An individual Internet-Draft of May 2025 says that RFC 8693 does not natively support the consent of a user for an agent through the front channel, and no source of 2026 repeats the point (S262). The reference to the home page of MCP was not opened. |
| `multi-tenant-agent-isolation` | Two sources of 2026 are pages of vendors, and each is evidence for a mechanism and not a measurement (S264, S265). The page of Cloudflare (S267) says that each agent is a Durable Object, and no page read says that the platform enforces the boundary of a tenant on each plane. The provider cache is isolated between organizations (S247), so the unit of isolation is the organization. The pattern says that no public incident is attributed to a shared cache, and one web search found no incident. The page on Bash sandboxing (S80) changed on 2026-12-11. |

### Lessons of wave 2

1. The usage limit stops the sets that start together. Eight agents stopped in two groups of four. The first group stopped within 5 minutes, and the second within 12 minutes. Each stop cost about 8 to 10 hours. Fewer sets at one time, or starts at different hours, cost less time.
2. A page changes between two copies. The pages of the documentation of Claude Code show no date in their text, and their metadata holds a date of modification that moves. 12 quotes were not on the copy of the verifier, because a page changed between the two copies. 8 of the 12 are such date stamps. The proposals then use the copy of the verifier, and the block gives the new date.
3. A file of a repository as a source. 10 sources of the wave have a title that the page does not show: eight files of a snapshot of OpenClaw, a raw changelog of Claude Code, and the transcript of a video with a time on each line. A descriptive title stands in for a title, and the check of titles cannot confirm it.
4. Two identifiers, one address. 7 identifiers of the wave have the address of a source of another row. The numbering of the report merges them. A row must not hold the number two times.
5. The check of quotations and the form of a transcript. 5 results NONE of the check on the final text come from a form of the text: a transcript with a time or a snippet on each line, or an ellipsis. A check by hand settles each in one minute.
6. The state file of the wave. Two sets held the word done in the column `apply`, and their commit was in the note. A script that read the column found no commit. The date of one set was wrong in the same file, and the final check found it. The file holds the commit and the date of each set now.
7. The audit of all links. The lesson of the pilot did not reach the sets: no set ran `bun run audit:citations --all-links` in its apply step. The run on the final branch found 2 errors in a line that the set RA added 13 hours before. The audit of the month in CI fails on an error. The apply step calls the audit from wave 3 on.
8. One vendor. 39 of the 48 rows cite a page of Anthropic, and the best practices of Claude Code (S7) are in 11 rows. 25 of the 131 new sources are pages of Anthropic, 14 are papers on arXiv, 18 are pages or files on GitHub, and 6 are pages of the documentation of OpenClaw. A verdict that rests on the guide of one vendor names the model or the product.
9. The final text of a wave. Three commits after the sets changed the final text of 5 patterns. A builder that reads each file at the commit of its set reports the text before the correction. The builder reads the files at the last commit that changes a pattern now. The script `wavefinal.sh` runs the three checks of the apply step again on the diff of the whole wave.
10. The rate limit of requests. Three stops came in 7 minutes when 5 or 6 agents ran at one time. The sets that followed ran with 4 or 5 agents at one time and had no stop. Fewer agents at one time cost less time.

### Decisions on the proposals (2026-12-12)

The two sections above end with proposals for the maintainer: 7 after the pilot and 4 after wave 2. On 2026-12-12, the maintainer delegated the open points to the agent that wrote this report, with these words: *you decide on open questions, push all to main*. The agent examined each proposal again against the saved pages. It made one decision for each point, applied it, and put all the decisions in one pull request, #211. A check of the deployed site after that merge found errors in the record of one decision, the redirect. The pull request #212 completes that redirect, and the pull request #213 corrects the record. The same check found that the 31 older redirects matched one or two forms of each old address. The pull request #214 gives each of the 22 retired pages one redirect for each of the five forms of its address. The maintainer approved the push and the merges in that instruction. The maintainer did not examine each decision before the merge.

The delegation changes one rule of the review record for this step. Rule 6 says that the maintainer approves a change of status, a merge, or a retirement before the change. For the one retirement below, that approval is the instruction of 2026-12-12, and the agent is the author of the decision. So this section gives the reason of each decision. Each decision changes a few lines of one file, so the maintainer can undo one decision by hand. Tables 4 and 6 keep their rows. Each row describes a pattern at the end of its wave. A point that this section decides is closed.

The step changes 54 pattern files and removes 1. The catalogue has 199 patterns. 15 of the changed files change `summary`, `source`, or `based_on`: Table 8 lists them. Ten of them also change their body or References. The other 39 files change none of those three fields: 38 change their body or References, and one changes `anti_signals` only. Table 9 lists these 39 files with the ten of Table 8. The step adds 234 lines and removes 323 lines in `patterns/`. 91 of the removed lines are the retired file. `updated_at` is 2026-12-12 in the 54 files. `SCHEMA.md` says that this date changes with any content edit, and a new summary is a content edit. 62 patterns have a review record and 137 have none. The edits of 53 files are in 176 blocks in 68 files under `decisions/` of the work directory. Each block states its decision and its source. The agent changed the line of `self-rewriting-meta-prompt-loop` with a direct edit.

Table 7. Decisions on the structure of the catalogue and on the process.

| Decision | Change | Reason |
|---|---|---|
| `context-window-anxiety-management` | Retired. The file goes out of `patterns/`. The verdict of the pilot is `superseded`. | The pilot found no source after March 2026 that tests the early wrap-up on a current model. It found no source that describes the behavior on a small or open model, so the option to keep the pattern with a scope has no evidence. The review recommended the merge of the paragraph and then the retirement. |
| The paragraph `Show the real budget` moves | `context-window-auto-compaction` gets the paragraph after the step on lanes. It shows a budget of tokens and a budget of time. | The budget test of Anthropic supports the paragraph: when a budget is too small for the task, the agent stops before the work is done. The pattern of destination covers the reserve of context. |
| A permanent redirect | `vercel.json` and `REDIRECTS.md` get a permanent redirect from the old address to the new one. #211 adds it for the page and for the file that ends in `.md`. #212 adds the page with a trailing slash and the two files that end in `.json`, so each of the five forms of the address of a pattern has a redirect. Vercel answers with status 308. | A reader or an agent that holds an old link arrives at the pattern that replaced it. The two entries of #211 have the form of the 31 redirects of commit `2f61272` of 2026-11-26. The check of the deployed site after #211 found that the three other forms gave 404, and `REDIRECTS.md` gives the old address of a pattern with a trailing slash. |
| The links to the retired pattern | Six links change their target: three in `elapsed-time-signals`, one in `semantic-context-filtering`, one in `parallel-tool-execution`, and one in the guide of the context engineering playbook. Three links go out: one in `context-minimization-pattern`, one in the guide, and one in `context-window-auto-compaction`. | No link goes to a page that does not exist. The guide also changes one row of its table and speaks of one pattern on hold, and not of two. |
| The field `source` of two patterns | The pass changes no `source` in a review. This step changes one `source`, as a decision. `reflection` gets the paper of Self-Refine as its `source`. `tool-use-steering-via-prompting` keeps the page of the interview as its `source`, and its References state where the cited passages are. | The loop of `reflection` is the loop of Self-Refine. The other candidate for `source` is a summary on the site of this catalogue, and a `source` there refers to the catalogue itself. |
| A merge of two patterns | No merge. `initializer-maintainer-dual-agent` stays a pattern of its own. `agent-assisted-scaffolding` does not merge with `specification-driven-agent-development`. | The one-time setup is the part that is unique to the first pattern, and its title and its source name two agents. A merge of the other pair needs a review of the two texts side by side, and no wave made it. |
| The status of `episodic-memory-retrieval-injection` | `status` stays `production`. The verdict stays `contested`. | The two sides have a dated source of 2026. A change of `status` needs evidence on one side that outweighs the other, and the wave found none. |
| The verdict of `code-over-api-pattern` | The verdict stays `changed`. | The currency block of the pattern states that the feature of the platform is not on by default. The verdict tells the reader to read that block. Three sources of 2026 describe the change. |
| The entry of Reflexion | The entry stays in the References of `inference-time-scaling`. | The entry is background for the pattern. No wave found a source that contradicts it. |
| The name of the products of Cursor | Five patterns state the new name. Three had it at the end of wave 2: `agent-assisted-scaffolding`, `background-agent-ci`, and `shell-command-contextualization`. Two get it here: `spectrum-of-control-blended-initiative` and `agent-powered-codebase-qa-onboarding`. The names of the files and the slugs do not change. | The pages of Cursor show that Cursor is now Grok Build, and that Cloud Agents were formerly called Background Agents. The files keep their names: a background agent is a general term in `background-agent-ci`, which also covers GitHub and OpenHands, and a name of a file is the address of a page. |
| The front matter of `background-agent-ci` | No change. The file has a `slug` and an `id` that differ. | The site takes the address from `slug` and the node of the graph from `id`. The file has its two values since its first commit, and no link breaks. |
| The monthly audit of citations | `.github/workflows/citation-audit.yml` runs the audit with `--all-links` on the schedule. The check of titles does not change. | The audit of the addresses of `source` alone did not report a dead address in the body of a pattern. The audit of all links found it. The check of titles reports a mismatch only when no word of the cited title is in the real title, and a stricter check is a change of the script that this step does not make. |
| Two commit messages of wave 2 | No reword. Commit `22eb4f5` has a grammatical error, and commit `b255f77` does not name the pattern before a colon. | A reword changes the history of `main` and needs a force-push. The delegation does not cover that. The defect is in the message only, and this row is the record. |
| The review of a file outside the two waves | `self-rewriting-meta-prompt-loop` changes one line of References. The pattern gets no review record. | The section A finding outside the pilot names the line. The pattern belongs to a later wave. |

Table 8. Changes of the front matter: 15 patterns.

| Pattern | Decision | Reason |
|---|---|---|
| `context-window-auto-compaction` | `summary` starts with the compaction at a token threshold and ends with one retry after an overflow. | The old summary described the recovery of an overflow only. The body starts with the token trigger. The text is the proposed text of wave 2. |
| `continuous-autonomous-task-loop-pattern` | `summary` speaks of one loop that picks the next task and waits out the rate limits. It no longer names subagents, a fresh context, or a back off. | The body states that the agent that does the work picks the next task. The script of the source waits for the reset time of the rate limit. |
| `debiased-llm-as-a-judge-evaluation` | `summary` says that the pattern reduces the distortions. It no longer says that it removes them. | The sources of 2026 support a reduction. |
| `failover-aware-model-fallback` | `summary` states that the pattern changes the credential for auth and billing errors. | The source of 2026 advances the fallback after a change of the credential. The old summary said that the source fails fast. |
| `agent-driven-research` | `summary` states the loop of searches that build on each other. The parallel workers serve the independent directions. | Research in Claude of 2026 runs several searches that build on one another. The old summary made the parallel workers the whole method. |
| `swarm-migration-pattern` | `summary` gives no count of subagents. | The sources of 2026 give other counts: 5 to 30 units for `/batch`, and up to four agents at Asana. |
| `anchored-structured-context-compaction` | `summary` says that the sessions keep more facts, and keep exact details when the agent can look up the stored history. | The replay shows that facts are lost without a lookup of the stored history. |
| `visual-ai-multimodal-integration` | `summary` describes the integration that remains: pipelines for images and video frames, a loop on screenshots, and control of the cost of image tokens. | A current frontier model reads one image in the same request as the text. Vision is a default capability now. |
| `egress-lockdown-no-exfiltration-channel` | `summary` starts from the sandbox of the harness. It limits the promise to the paths that the control governs. | Each product documents paths that the control does not govern. OpenAI writes that its sandbox does not guarantee that exfiltration cannot happen. The text is the proposed text of the pilot. |
| `initializer-maintainer-dual-agent` | `summary` says that the coding agent builds the features in one continuous session or in several sessions. | The primary source ran the whole build as one continuous session. The text is the proposed text of the pilot. |
| `compounding-engineering-pattern` | `summary` names the destinations of 2026: rules with their reasons, skills, hooks, tests, and auto memory. | Anthropic moved the notes from `CLAUDE.md` to auto memory. The text is the proposed text of the pilot. |
| `tool-use-steering-via-prompting` | `summary` states the scope: the pattern keeps only the rules that give the model knowledge that it does not have. | The old summary did not state the scope. The text is the proposed addition of the pilot. |
| `intelligent-bash-tool-execution` | `summary` says that the tool uses a PTY when the caller asks for it. | The tool has the parameter `pty`, and the caller sets it. The old summary let a reader think that the tool detects the need. |
| `reflection` | `source` is the paper of Self-Refine, arXiv 2303.17651. `based_on` is Madaan et al. (2023). | The loop of the pattern is a critique of one draft and a revision. That is Self-Refine. Reflexion works across trials, and its entry stays in References. |
| `human-in-loop-approval-framework` | `based_on` names the author and the company only. It no longer says that the company changed its product and that its SDK is deprecated. | The page of the repository of the source states no status of the SDK. |

Table 9. Changes of the body, of References, and of the signals: 49 patterns.

| Pattern | Decision | Reason |
|---|---|---|
| `agent-driven-research` | Three lines. Most search APIs accept a maximum of 32 keywords. The cost is the measured figure of Anthropic: about 15 times the tokens of a chat. The source lists four types of AI web search. | The words and the numbers of the source pages. The estimate of 5 to 10 times had no source. |
| `agent-first-tooling-and-logging` | One sentence on flat arguments, with the result of a test of Microsoft. The range of years for MCP goes out of References. | The page of the test. The home page of the protocol shows no date for its start. |
| `agent-powered-codebase-qa-onboarding` | Q&A and search are one use case, and not the main entry point. One note says that Cursor is now Grok Build. | The captions of the video give one use case. The page of Cursor shows the banner. The venue EMNLP 2024 of the paper of RepoAgent stays: the ACL Anthology holds the paper. |
| `agent-sdk-for-programmatic-control` | One paragraph after the example. From version 2.1.302, a headless run starts in Manual mode, and a call that needs an approval is denied. The limit of 100 calls per second and real-time streaming go out of the reasons to avoid. Trade-offs names Managed Agents. One link text becomes the title of the page. One word of a Con changes, because the old word is on the list of words that the catalogue avoids. | The pages of the documentation. The SDK streams responses in real time, so that reason to avoid the pattern was false. |
| `ai-assisted-code-review-verification` | The Pros no longer name multi-agent debate and self-critique. References says average, and not median. | The guidance of Anthropic says that a second reviewer is often worse than a tuned primary reviewer. The paper says average. |
| `code-over-api-pattern` | The figures of 150,000 tokens and of 2,000 tokens are estimates of this catalogue. The Core insight cites the documentation of Anthropic for its cause, and it drops the detail that no page holds. The division of responsibilities is the view of this catalogue, and one bullet goes out. Trade-offs gets one bullet on the attack surface of the execution of code. References gets two lines: the post of Cloudflare of February 2026, and a paper of February 2026. The acronyms API and MCP are spelled out at their first use. | The source gives the figure of 150,000 tokens for the definitions of tools, and not for rows of data. The proposal of wave 2 found no page for the cause in the Core insight. The saved page of the documentation of Anthropic gives it in part: Claude is trained on large amounts of code. The pages of Cloudflare do not use the words persistent, ephemeral, or write once. |
| `compounding-engineering-pattern` | Trade-offs gets one block with the title `Where each lesson goes (December 2026)`. References gets two lines. | The originator and the vendors name different destinations for a lesson. The reader must know that the steps follow the vendors. |
| `context-minimization-pattern` | The benefit that rests on the retired pattern goes out. One link text becomes the title of its page. | The retirement (Table 7). The title of the page. |
| `context-window-auto-compaction` | The pattern gets the paragraph `Show the real budget`. `related` gets `elapsed-time-signals`. References gets the article of Anthropic on the budget of tokens and a line Related on the budget of time. One line of References names the reserve ratio cap only. The date of the compact endpoint of OpenAI is January 2026. | The retirement (Table 7). The file of the constants holds no attempt limit. The page that describes the endpoint is of 2026-01-23. |
| `continuous-autonomous-task-loop-pattern` | The diagram shows one agent that picks the task and commits. The block of the options has three lines of the script of the source in place of two lines that the script does not have. The body says that the source script uses a separate subagent for each of the two steps. | The script has no exponential back off. Its version of 2026-01-20 still uses two subagents, so the diagram shows the form that the body recommends, and the text says so. |
| `criticgpt-style-evaluation` | One link text becomes the title of the page. | The page shows the full title. |
| `curated-code-context-window` | One benefit moves from the Cons to the Pro on noise. The two Cons speak of an index only when the search helper uses one. One line of References no longer calls a page of 2025 the current statement. | The search helper works without an index. A page of 2025 is not the current statement. |
| `delegated-user-auth-token-exchange` | Step 3 says Cartesian product. Step 4 says decide, and not decline. | The words of RFC 8693. |
| `dual-use-tool-design` | The bullet on hooks says that the harness runs the hooks and that the menu `/hooks` is read-only. Two lines of References get the titles of their pages and the support that the abstracts give. The list of the examples gets one line for each CLI, with a link to its documentation: `--json <fields>` in the GitHub CLI, `-o json` in kubectl, and `--output json` in the AWS CLI. One line of References replaces a quotation that no page holds with the words of the foreword of 1978, and it names the three authors. | The page on hooks. The abstracts of the two papers. The old line gave the flag `-o json` to the AWS CLI, and the command reference of the AWS CLI lists `--output` with no short form. The old line said that the default stays friendly to humans: the page of kubectl says so for kubectl, and no page read says so for the AWS CLI. The old quotation of McIlroy is on no page. The foreword says that each program must do one thing well. Crossref confirms the DOI, and a transcription holds the words. |
| `durable-execution-step-checkpointing` | The quotation of Cloudflare says that each step is a self-contained, individually retryable component of a Workflow. | The page does not hold the old words. |
| `dynamic-context-injection` | Two lines of References. The page of the workflows covers mentions of MCP resources. Boris Cherny speaks of custom commands. | The saved pages. The transcript does not use the word mention. |
| `elapsed-time-signals` | Three links go to `context-window-auto-compaction`: one in `related`, one in the Problem, and one in Trade-offs. | The retirement (Table 7). The pattern is outside waves 1 and 2 and has no review record. Only its links changed. |
| `factory-over-assistant` | The key insight names no model and no count of agents. The feature has its new name, Cursor Cloud Agents. The blockquote has the words of the page. References names VS Code and Cursor, and not JetBrains. One word of a Con changes, because the old word is on the list of words that the catalogue avoids. | The pages of the episodes and of the announcement. |
| `failover-aware-model-fallback` | One signal says that a retry on the same credential wastes calls. The list of the reasons gets two lines: the exception for the primary model, and the disagreement of the two sources on unclassified errors. | The documentation of OpenClaw never skips the primary candidates. The post of OpenAI says that unclassified errors must not start a fallback. |
| `filesystem-based-agent-state` | References names `LocalFileStore`. | The package defines that class only. |
| `hook-based-safety-guard-rails` | The reference stays. The line states what the repository holds: the four hooks of the pattern among 16 hooks, with the MIT license. It names the paid kit and does not promote it. | The repository holds the hooks that the pattern describes. The policy on promotional content applies to the text of the reference, and the new text does not promote the kit. |
| `human-in-loop-approval-framework` | One link text in References becomes the title of the page. The change of `based_on` is in Table 8. | The page shows the full title. |
| `intelligent-bash-tool-execution` | Thirteen lines. The tool has the parameters `pty` and `elevated`, and the caller sets them. The claims on macOS go out. The package is `@lydell/node-pty`. Step 5 states what the code does on an abort. References states the limit of time for a command in the background. | The page of the tool, the source files, and the changelog. No page states how the tool handles macOS. |
| `inversion-of-control` | The target of 80 percent goes out. The quotation of the podcast and one link text take the words of their pages. The paper MI9 is at version 4. Two lines state a weaker support. | No page holds the number. Willison writes that the definition is widely accepted, and Anthropic writes that no agreed-upon definition exists. The two papers propose controls, and they do not show that the control layers are essential. |
| `layered-configuration-context` | The layer of the organization sits at a managed location for each system. The diagram shows the path of Linux. The advice on a hit-rate becomes the command `/doctor prompt-audit`. References names the spoken form, Claude MD. | The page on memory of the documentation. The transcript uses that form. |
| `lethal-trifecta-threat-model` | The note on terminology goes out. | Three searches found no source of the AI safety literature for that use of the term. |
| `llm-observability` | Four lines of References. The paper of Korbak has its title, its identifier, and its date. One line loses et al. One line names Bowen Baker and others. The address of the conventions of OpenTelemetry is the new repository. | The pages of arXiv. The old address leads to a note that says that the conventions moved. |
| `multi-tenant-agent-isolation` | The quotation on Firecracker goes to the README of the project. The paper holds the report on the workloads. | The abstract and the full text of the paper do not hold the quotation. |
| `parallel-tool-execution` | The link to the retired pattern goes to the clause on compaction. One Pro gives a date for Claude Sonnet 4.5. Two lines of References state what the two APIs and the Tools page of MCP say. | The retirement (Table 7). The two pages leave the order of execution to the harness. The Tools page of 2026-07-28 names no read-only hint. |
| `pii-tokenization` | The address of Presidio in References is the new address. | The project moved to a new organization. |
| `plan-then-execute-pattern` | The link to the tutorial of LangGraph becomes the post of LangChain of 2023-05-10, in the body and in References. | The address of the tutorial leads to a page that does not hold the tutorial. |
| `progressive-autonomy-with-model-evolution` | Three quotations take the words of the page. The heading of the real example gets its date, October 2025. One row of the table gets the condition of the source. The address of Latent Space is the live copy. One word of a bullet changes, because the old word is on the list of words that the catalogue avoids. | The saved pages. The old address returns HTTP 404. The guide of Anthropic says: prescribe no step unless the order or the completeness matters. |
| `progressive-tool-discovery` | The first signal says 10 or more tools. References says the same. One link text becomes the title of the page. | The guidance of Anthropic says 10 or more tools. |
| `prompt-caching-via-exact-prefix-preservation` | The checklist gets one sentence: the revision of MCP of 2026-07-28 asks servers to return the tools in a deterministic order. The date of the post of Codex is 2026-01-23. | The specification. The page of the post. |
| `rich-feedback-loops` | Two sentences after the text on Claude Sonnet 4.5. With Claude Opus 5 and later, an instruction to verify wastes tokens, so give the agent a way to verify its work. References names episode 1 with the words of the page, and the link to episode 3 goes out. The same line spells out for example. | The guide on Claude Opus 5. No page of the two episodes holds the old phrase, and the proposed line of the pilot cites episode 1 only. |
| `rlaif-reinforcement-learning-from-ai-feedback` | The cost of one annotation becomes the estimate of the paper. The sentence on hybrid approaches in most production systems goes out. The bullet on consistency gives the figures of the paper. References gets the title of the paper and the words of the home page of the RLHF Book. | The paper. No page holds the old claims. |
| `sandboxed-tool-authorization` | One line of References: the specification of MCP of 2026-07-28 defines the authorization at the transport level. | The specification. The four places on `exec` and the code blocks do not change: no page contradicts them in a direct way. |
| `semantic-context-filtering` | One link goes to `context-window-auto-compaction`. | The retirement (Table 7). The pattern is outside waves 1 and 2 and has no review record. Only its link changed. |
| `self-rewriting-meta-prompt-loop` | One line of References gives the title and the identifier of the paper of Self-Refine. | The finding outside the pilot: the old line named another identifier and another title. The pattern is outside waves 1 and 2 and has no review record. |
| `shell-command-contextualization` | The currency block quotes the banner of the page of Gemini CLI: the CLI was replaced by Antigravity CLI on 2026-06-18. | The banner is on the saved page. The block names no product of Cursor, so it gets no note on the new name. |
| `spectrum-of-control-blended-initiative` | One line states the new name of the feature: Cloud Agents were formerly called Background Agents. | The page of the cloud agents. |
| `structured-output-specification` | Two lines of the Solution and two Pros say in most cases. The two examples name a current model. The list on validation failures gets one bullet. The Pro on validation states the limits of the grammar. The Cons get one bullet on the prompt cache. | The pages of Anthropic and OpenAI. The guarantee does not hold when the model refuses or when the output stops at the limit of tokens. |
| `swarm-migration-pattern` | The blockquote has the exact words of the page. Three lines of References get the titles of their pages and say what the pages are. | The saved pages. The post of Cursor calls the migration another experiment, and not a production use. |
| `team-shared-agent-configuration` | One reference names the mapping study of Rahman and others (2018) in place of a study that no search finds. One line states the condition under which Claude Code reads `AGENTS.md`. | The study of 2018 exists on arXiv. The page on memory gives the condition. |
| `tool-use-steering-via-prompting` | References and Evidence say that the page of the interview does not hold the passages now, and that the secondary summary holds them. | The count of the passages is 0 on the page of the interview. |
| `unified-tool-gateway` | The Cons get one bullet on tool poisoning. The line of ToolRouter states the figure of its home page: 430 tools. | The page of Microsoft on the security of MCP. The home page of ToolRouter shows no count of skills. |
| `virtual-machine-operator-agent` | The agent is designed to operate the machine, and it is not trained for it. Modal moves from the microVMs to the containers. One reference gets the full title of the paper. | The page of the tool for computers. The page of Modal speaks of sandboxes and containers. |
| `visual-ai-multimodal-integration` | The bullet on costs uses the words of the pages of Claude and OpenAI. | The saved pages. The clause on the cascade stays: no saved page holds it. |
| `workflow-evals-with-mocked-tools` | Only `anti_signals` changes. One anti-signal: the release gate rests on a judge score alone. | A judge score is not stable from run to run. A broken hard invariant stays a release blocker, so the anti-signal names the judge score only. |

Table 10. Points that the agent saw and left without a change.

| Pattern | Point and reason |
|---|---|
| `llm-observability` | The name Imprint stays. No source contradicts it. |
| `agent-sdk-for-programmatic-control` | The date of September 2025 for the new name of the SDK stays. No page shows the month, and no page contradicts it. |
| `layered-configuration-context` | The sentence on the agent that merges the layers stays. No page says how Claude Code merges them, and no page contradicts the sentence. |
| `rlaif-reinforcement-learning-from-ai-feedback` | The line of CriticGPT stays. The live page is the announcement that the link text names, and the commit of wave 2 gives June 2024. No archive copy of the old address exists. |
| `rlaif-reinforcement-learning-from-ai-feedback` | The step that advises a combination of RLAIF and RLHF for critical applications stays. It is advice of the pattern. The paper saw no gain from a combination in its setup, and that setup is not a critical application. |
| `dual-use-tool-design` | The limit of roughly 100 calls per second stays. It is advice of the pattern, and no source contradicts it. The sentence that no CLI of a vendor documents a flag `--for-agent` stays: one search on 2026-12-12 found no page that documents that flag. |
| `dual-use-tool-design` | The Core principle and line 175 keep a capital letter at the start of a quotation. The page holds the words, and the catalog writes the first letter of a quotation in a capital. |
| `structured-output-specification` | The number of 3 attempts stays: it is advice of the pattern. The reference to Vercel names `generateObject`, and the primary source of Vercel of 2025-11-06 uses that function. The example schema stays, and the Pro on validation now states the limits of the grammar. |
| `code-over-api-pattern` | The word ephemeral stays in three places. Three items of a list stay: rate limiting, webhooks, and connection pooling. The pages of Cloudflare do not hold them, and no source contradicts them. The two lists are the view of this catalogue now. |
| `code-over-api-pattern` | The threshold of 100 or more items in the list of the best uses stays. It is advice of the pattern. The pages give numbers of tools and no number of items, and no source contradicts it. |
| `ai-assisted-code-review-verification` | References gets no new source for the change of the Pros. The Pros make no new claim, and the rules permit a new reference only for a dead link or for a quotation that a page does not hold. |
| `criticgpt-style-evaluation` | The title and the tag `gpt-4` stay. They name the instance of 2024 that the pattern describes, the Solution states that instance, and the title is the name of a page. |
| `compounding-engineering-pattern` | The Solution and the diagram keep the four destinations of the originator. The new block in Trade-offs says where each lesson goes, and that the steps follow the vendors. |
| `multi-tenant-agent-isolation` | The word broker stays. The page of the source names a vault and a proxy, and the word is a term of this catalogue for the plane that holds the credentials. |
| `intelligent-bash-tool-execution` | The bullet of the Problem on the signals SIGTERM and SIGKILL stays. It states a need, and not a fact about the source. The sketch of the code stays, because it is an illustration. |
| `swarm-migration-pattern` | The numbers in the tips on optimization stay. They are advice of the pattern, and no source contradicts them. |
| `factory-over-assistant` | The interval of 30 to 60 minutes stays. No source holds it, and no source contradicts it. |
| `visual-ai-multimodal-integration` | The example that makes one call for each image stays. It is an illustration of the pattern. |
| `sandboxed-tool-authorization` | The four places on `exec` and `apply_patch` and the code blocks stay. The configuration page gives the rule for `write` and gives no rule for `exec`. |
| `dynamic-context-injection` | The two lists stay. The range `@file.ts:10-50` and the line on tree-sitter in Aider stay: no saved page documents the first, and no wave verified the second. |
| `team-shared-agent-configuration` | Line 130 says that most platforms merge layered configurations. It stays, because the review read no page of another harness. |
| `voice-agent-turn-taking-barge-in` | Line 99 describes a pre-synthesized hold message with words that no saved page holds. The line stays, because no source contradicts it. |
| Nine changed patterns | The link text of the interview with Boris Cherny is not the title of its page, which starts with the word Transcript. The link text names the episode, the link is alive, and the rule of the pass permits a change of References only for a dead link or for a quotation that the page does not hold. |

**Corrections to the proposals.** Five texts of the step differ from the proposals of the waves or from the first form of an edits file.

1. The venue of RepoAgent. The proposal of wave 2 says that the venue EMNLP 2024 is not verified. The agent first planned to remove it. A search found the page of the ACL Anthology, and it names the venue, the volume, the month, and the pages. The venue stays.
2. The anti-signal of `workflow-evals-with-mocked-tools`. The proposed text has two readings when a reader takes it alone: it can say that only a judge score can gate a release. The applied text names the judge score alone, and it keeps a hard invariant as a release blocker.
3. The descriptor of the article of Latent Space in `progressive-autonomy-with-model-evolution` was a paraphrase in the first form. It is the words of the page now.
4. The descriptor of the post of Cursor in `swarm-migration-pattern` said a research post in the first form. The page calls its migrations experiments, and the descriptor says so.
5. The cause in the Core insight of `code-over-api-pattern`. The proposal of wave 2 says that no page gives the cause. The saved page of the documentation of Anthropic gives it in part: Claude is trained on large amounts of code. The line cites that page, and the old detail goes out.

One agent stopped on the rate limit of the model API after four edits files. The coordinating agent wrote the four other files of that group with the same steps.

**Corrections after the merge of #211.** A check of the deployed site on 2026-12-12 found three errors in the row of the redirect in Table 7. The row said that the redirect answers with status 301, and the site answers 308. The row said that an old link arrives at the pattern that replaced the retired one, and the redirect matched two of the five forms of the address of a pattern. The row named #163 and #171 as precedents for the redirect. Those two pull requests removed patterns and replaced dead sources, and neither changed `vercel.json`: commit `2f61272` of 2026-11-26 holds the 31 redirects of November 2026. The pull request #212 adds the three other forms to `vercel.json`, and this section has the corrected row. The proposal of the pilot gave the two pull requests as precedents for a retirement and for a replacement, and the agent wrote them as precedents for the redirect.

**The older redirects.** The same check found a second defect, outside the decisions of this section. The 31 entries of November 2026 matched the page without a trailing slash for the 21 retired pages, and the file that ends in `.md` for 10 of them. Each other form gave 404. The maintainer asked for a fix on 2026-12-12. The pull request #214 gives each of the 22 retired pages one redirect for each of the five forms of its address, so `vercel.json` has 110 entries. `REDIRECTS.md` now states the rule. Its section of November 2026 said that the status is 301, and the site answers 308.

**How the agent checked the decisions.**

1. Quotations. The added lines of the 54 files hold 38 texts in double quotes with 12 characters or more. 33 are on a saved page as written. 5 are not, and each has a reason. One names a paragraph of this catalogue. One is an example of a sentence. One is the title of a paper with a final period. Two are quotations of an interview: the page holds them with typographic apostrophes, and one has an omission.
2. Numbers. Each number in the added lines is on a saved page, except identifiers: seven identifiers of arXiv, one DOI, the number of RFC 8693, and the number of a post in its address. The volume, the pages, and the year of the foreword of 1978 are on the saved answer of Crossref. The agent saved the pages that it opened for the decisions under `decisions/dl` of the work directory, and the check of quotations reads them. Three numbers are on the saved page of the set of the pattern and not on the saved pages of the pilot: 77 percent in `rlaif-reinforcement-learning-from-ai-feedback`, and 3,500 and 74 percent in `swarm-migration-pattern`.
3. Form of the files. The audit of the final form gives 0 problems for the 51 files that have a review record, with the five dates that wave 2 accepted by hand. The 3 other files are outside waves 1 and 2.
4. The data pipeline ends with exit 0, and its output is in the pull request. The generated files of the retired pattern are gone.
5. `bun run validate:patterns` ends with exit 0. `bun run validate:patterns:content` ends with exit 0 and two warnings: 137 of 199 patterns have no review record, and `context-window-auto-compaction` has 228 lines, because it received the paragraph.
6. `bun run test` passes 170 tests and fails none. The full build on a copy of the checkout ends with exit 0 and indexes 213 pages.
7. The audit of all links reports 0 errors, 16 warnings, and 13 info notes. Wave 2 ended with 18 warnings. The audit of this step does not report the dead address of Latent Space, which is corrected here. Four dead links remain, each in a pattern outside waves 1 and 2. The run is on the final text. It includes the new DOI and the three pages of the documentation of the CLIs.
8. The deployed site. On 2026-12-12, the agent sent one request to each form of the old address of the retired pattern. After #211, the page and the file that ends in `.md` gave 308, and the three other forms gave 404. After the production deployment of #212, at 03:06 UTC, the five forms gave 308 to the address of the destination, and each of the five destinations gave 200. The address of the preview deployment asks for a login, so the measurement of the three new entries came after the merge and not before it. The agent sent the same requests to the 21 old pages of the redirects of November 2026: the path with a trailing slash and the path with `.json` gave 404 for the 21.
9. The older redirects. After the production deployment of #214, from 13:07 to 13:10 UTC on 2026-12-12, the agent sent one request to each of the 110 entries of `vercel.json`. Each source gave 308 to its destination. 60 of the entries go to 10 pages of this site, and 50 go to 10 files on GitHub. The agent sent one request to each destination that is on this site, and the 40 addresses gave 200. The agent sent one request to each of the 10 files on GitHub, and each gave 200. A path with no page and no redirect gave 404, so the 308 answers come from the entries and not from a rule of the site.

**What stays open after the decisions.**

- The line of `context-window-auto-compaction` that says that the Pi coding agent supplies the compaction core. The import paths of the file are all inside OpenClaw, and no source confirms the line.
- The four places on `exec` in `sandboxed-tool-authorization`, the three rules of line 93 in `anchored-structured-context-compaction`, and the two points of `dynamic-context-injection` in Table 10.
- The dead links and the moved repositories in patterns outside waves 1 and 2. The audit of the month in CI reports them from now on.
- The default output format of the AWS CLI. No page read states it, so the example in `dual-use-tool-design` says nothing on it.
- `context-window-auto-compaction` is longer than the target of the validator. A trim can come with a later review.
- Waves 3 and 4: 137 patterns have no review record.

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

All links were opened on 2026-12-10 and 2026-12-11. The list holds the 289 sources that this report cites.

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
- S148: ENT-IPI Bench: Enterprise Indirect Prompt Injection Benchmark. https://alice.io/research-blog-full/ent-ipi-bench
- S149: Prompt injection. https://docs.openclaw.ai/gateway/security/prompt-injection
- S150: Sandbox vs tool policy vs elevated. https://docs.openclaw.ai/gateway/sandbox-vs-tool-policy-vs-elevated
- S151: Sub-agent tool policy. https://docs.openclaw.ai/tools/subagents/tool-policy
- S152: Configuration — tool policy. https://docs.openclaw.ai/gateway/config-tools/tool-policy
- S153: Design Patterns for Securing LLM Agents against Prompt Injections. https://arxiv.org/html/2506.08837
- S154: PII Redaction for MCP: Stop Leaking SaaS Data to LLMs. https://truto.one/blog/how-to-implement-pii-redaction-when-passing-saas-data-to-llms-via-mcp
- S155: Developers: Stop 80% of PII Before Any LLM Call. https://mlflow.org/articles/pii-redaction-llm
- S156: Code execution with MCP: Building more efficient agents. https://www.anthropic.com/engineering/code-execution-with-mcp
- S157: Designing AI agents to resist prompt injection. https://openai.com/index/designing-agents-to-resist-prompt-injection
- S158: Design Patterns for Securing LLM Agents against Prompt Injections. https://arxiv.org/html/2506.08837v3
- S159: fix(compaction): keep goals, decisions and your messages across compactions. https://github.com/openclaw/openclaw/commit/c8f846db87bea6926e97d940eb772b07e619e6da
- S160: overflow-context-recovery.ts. https://raw.githubusercontent.com/openclaw/openclaw/main/src/agents/embedded-agent-runner/run/overflow-context-recovery.ts
- S161: CLI reference. https://code.claude.com/docs/en/cli-reference
- S162: Autonomous AI Task Processor - Claude Code automation loop script. https://api.github.com/gists/a97ef0a1919328bcbc6a224a5d2cfc78
- S163: Choose a permission mode - Claude Code Docs. https://code.claude.com/docs/en/permission-modes
- S164: Defend against indirect prompt injection attacks | Microsoft Learn. https://learn.microsoft.com/en-us/security/zero-trust/sfi/defend-indirect-prompt-injection
- S165: Unhobbling agent harnesses. https://claude.dev/blog/unhobbling-agent-harnesses.md
- S166: [2612.02442] Freehand: The Bitter Lesson Comes to Agent Harnesses. https://arxiv.org/abs/2612.02442
- S167: Scale to many tools with tool search. https://code.claude.com/docs/en/agent-sdk/tool-search
- S168: What is a MCP Gateway? The Missing Piece for Enterprise AI Infrastructure. https://konghq.com/blog/learning-center/what-is-a-mcp-gateway
- S169: The 2026-07-28 Specification. https://blog.modelcontextprotocol.io/posts/2026-07-28
- S170: The state of MCP security in 2026 | Microsoft Community Hub. https://techcommunity.microsoft.com/blog/microsoft-security-blog/the-state-of-mcp-security-in-2026/4531327
- S171: How AgentCore Gateway supports the MCP 2026-07-28 spec. https://aws.amazon.com/blogs/machine-learning/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec
- S172: Monitoring. https://code.claude.com/docs/en/monitoring-usage
- S173: Writing effective tools for AI agents. https://www.anthropic.com/engineering/writing-tools-for-agents
- S174: Self-Preference Bias in Rubric-Based Evaluation of Large Language Models. https://arxiv.org/abs/2604.06996
- S175: Quantifying and Mitigating Self-Preference Bias of LLM Judges. https://arxiv.org/abs/2604.22891
- S176: AI Agent Regression Testing After a Prompt or Model Change. https://openrouter.ai/blog/tutorials/ai-agent-regression-testing-after-a-prompt-or-model-change
- S177: How to test AI agents. https://www.honeyhive.ai/learn/testing-ai-agents
- S178: Building an internal agent: Evals to validate workflows. https://lethain.com/agents-evals/
- S179: Elicitation. https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation
- S180: Agents Window plan mode. https://cursor.com/docs/agent/plan-mode
- S181: Agents in Orbs. https://ampcode.com/news/agents-in-orbs
- S182: AI 2026. https://survey.stackoverflow.co/2026/ai
- S183: Common workflows - Claude Code Docs. https://code.claude.com/docs/en/common-workflows
- S184: Extend Claude with skills. https://code.claude.com/docs/en/skills
- S185: [2607.17598] Is Progressive Disclosure All You Need for Long-Context Agents?. https://arxiv.org/abs/2607.17598
- S186: [2608.14380] AgentRewind: Recoverable Execution for Long-Horizon LLM Agents. https://arxiv.org/abs/2608.14380
- S187: Agent instruction bloat | Technology Radar | Thoughtworks. https://www.thoughtworks.com/radar/techniques/agent-instruction-bloat
- S188: How Warp builds self-improving agents on Claude. https://claude.com/resources/articles/how-warp-builds-self-improving-agents-on-claude
- S189: Automated Code Review In Practice. https://arxiv.org/abs/2412.18531
- S190: Run Claude Code programmatically. https://code.claude.com/docs/en/headless
- S191: Agent SDK overview. https://platform.claude.com/docs/en/api/agent-sdk/overview
- S192: Configure permissions. https://platform.claude.com/docs/en/agent-sdk/permissions
- S193: Migrate to Claude Agent SDK. https://platform.claude.com/docs/en/agent-sdk/migration-guide
- S194: Claude Agent SDK for Python. https://github.com/anthropics/claude-agent-sdk-python
- S195: anthropics/claude-agent-sdk-typescript. https://github.com/anthropics/claude-agent-sdk-typescript
- S196: openai/openai-agents-python. https://github.com/openai/openai-agents-python
- S197: google/adk-python. https://github.com/google/adk-python
- S198: Stream responses in real-time. https://platform.claude.com/docs/en/agent-sdk/streaming-output
- S199: Exec tool. https://docs.openclaw.ai/tools/exec
- S200: OpenClaw, file `src/agents/bash-tools.exec-run.ts`, snapshot of the branch `main`. https://github.com/openclaw/openclaw/blob/main/src/agents/bash-tools.exec-run.ts
- S201: OpenClaw, file `src/agents/bash-tools.exec-host-spawn.ts`, snapshot of the branch `main`. https://github.com/openclaw/openclaw/blob/main/src/agents/bash-tools.exec-host-spawn.ts
- S202: OpenClaw, file `src/agents/bash-tools.exec-host-node-failure.ts`, snapshot of the branch `main`. https://github.com/openclaw/openclaw/blob/main/src/agents/bash-tools.exec-host-node-failure.ts
- S203: OpenClaw, file `src/agents/bash-tools.exec-host-node-phases.ts`, snapshot of the branch `main`. https://github.com/openclaw/openclaw/blob/main/src/agents/bash-tools.exec-host-node-phases.ts
- S204: OpenClaw, file `src/infra/exec-approvals-core.ts`, snapshot of the branch `main`. https://github.com/openclaw/openclaw/blob/main/src/infra/exec-approvals-core.ts
- S205: OpenClaw, file `src/agents/bash-process-registry.ts`, snapshot of the branch `main`. https://github.com/openclaw/openclaw/blob/main/src/agents/bash-process-registry.ts
- S206: OpenClaw, file `package.json`, snapshot of the branch `main`. https://github.com/openclaw/openclaw/blob/main/package.json
- S207: CHANGELOG.md of Claude Code, raw file. https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- S208: Code mode: make your agents 2x faster and 2x cheaper on long tasks. https://pydantic.dev/articles/why-code-mode-is-the-future
- S209: Code Mode. https://docs.getbifrost.ai/mcp/code-mode
- S210: Build a Code Mode MCP server. https://developers.cloudflare.com/agents/model-context-protocol/guides/build-codemode-mcp-server
- S211: The Bitter Lesson of Tool Calling. https://arxiv.org/abs/2608.06370
- S212: Model failover. https://docs.openclaw.ai/concepts/model-failover
- S213: Router - Load Balancing. https://docs.litellm.ai/docs/routing
- S214: semantic-conventions-genai/docs/gen-ai/gen-ai-spans.md at main · open-telemetry/semantic-conventions-genai. https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md
- S215: Automations. https://cursor.com/docs/automations
- S216: Automations & Webhooks. https://ampcode.com/docs/orbs/automations
- S217: GitHub Agentic Workflows is now in public preview - GitHub Changelog. https://github.blog/changelog/2026-06-11-github-agentic-workflows-is-now-in-public-preview
- S218: Cloud Agents. https://cursor.com/docs/background-agent
- S219: CLI commands. https://geminicli.com/docs/reference/commands
- S220: Cursor CLI — Run Agents in Terminal, GitHub Actions and Automations & Scripts. https://cursor.com/cli
- S221: Settings files and precedence. https://code.claude.com/docs/en/settings
- S222: Turns overview. https://docs.livekit.io/agents/build/turns/
- S223: Interruptions. https://docs.pipecat.ai/pipecat/fundamentals/interruptions
- S224: Use research on Claude. https://support.claude.com/en/articles/11088861-use-research-on-claude
- S225: [2510.24701] Tongyi DeepResearch Technical Report. https://arxiv.org/abs/2510.24701
- S226: Towards a science of scaling agent systems: When and why agent systems work. https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work
- S227: How we built our multi-agent research system. https://www.anthropic.com/research/multi-agent-research-system
- S228: Asana completed a years-long code migration in 2 weeks with Codex. https://openai.com/index/asana
- S229: The Coding Agent Is Dead. https://ampcode.com/news/the-coding-agent-is-dead
- S230: Durable Task for AI Agents - Azure | Microsoft Learn. https://learn.microsoft.com/en-us/azure/durable-task/sdks/durable-task-for-ai-agents
- S231: Overview · Cloudflare Workflows docs. https://developers.cloudflare.com/workflows/
- S232: Build Long-running AI agents that pause, resume, and never lose context with ADK - Google Developers Blog. https://developers.googleblog.com/build-long-running-ai-agents-that-pause-resume-and-never-lose-context-with-adk
- S233: Rules of Workflows · Cloudflare Workflows docs. https://developers.cloudflare.com/workflows/build/rules-of-workflows/
- S234: Temporal Workflow | Temporal Documentation. https://docs.temporal.io/workflows
- S235: Sleeping and retrying · Cloudflare Workflows docs. https://developers.cloudflare.com/workflows/build/sleeping-and-retrying/
- S236: GitHub - dbos-inc/dbos-transact-py: Database-Backed Durable Python Workflows. https://github.com/dbos-inc/dbos-transact-py
- S237: Implementing Stripe-like Idempotency Keys in Postgres — brandur.org. https://brandur.org/idempotency-keys
- S238: Continue-As-New | Temporal Documentation. https://docs.temporal.io/workflow-execution/continue-as-new
- S239: A Practical Guide to Building AI Agents | OpenAI. https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents
- S240: Parallel tool use - Claude Platform Docs. https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use
- S241: [2602.07359] W&D:Scaling Parallel Tool Calling for Efficient Deep Research Agents. https://arxiv.org/abs/2602.07359
- S242: Tools - Model Context Protocol. https://modelcontextprotocol.io/specification/2026-07-28/server/tools
- S243: Create custom subagents - Claude Code Docs. https://code.claude.com/docs/en/sub-agents
- S244: Set up Claude Code in a monorepo or large codebase - Claude Code Docs. https://code.claude.com/docs/en/large-codebases
- S245: Codebase Indexing. https://roocodeinc.github.io/Roo-Code/features/codebase-indexing
- S246: How Cursor is building the future of AI coding with Claude. https://www.youtube.com/watch?v=BGgsoIgbT_Y
- S247: How Claude Code uses prompt caching. https://code.claude.com/docs/en/prompt-caching
- S248: Unrolling the Codex agent loop | OpenAI. https://openai.com/index/unrolling-the-codex-agent-loop/
- S249: Prompt caching | OpenAI API. https://developers.openai.com/api/docs/guides/prompt-caching
- S250: Prompt caching - Claude Platform Docs. https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- S251: Don’t rewrite your CLI for agents - Microsoft for Developers. https://developer.microsoft.com/blog/dont-rewrite-your-cli-for-agents
- S252: Designing a CLI for AI agents - Arcjet Blog. https://arcjet.com/blog/designing-a-cli-for-ai-agents
- S253: Choosing an agent environment - Claude Platform Docs. https://platform.claude.com/docs/en/managed-agents/choosing-an-environment
- S254: Code execution tool - Claude Platform Docs. https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool
- S255: Claude Managed Agents overview - Claude Platform Docs. https://platform.claude.com/docs/en/managed-agents/overview
- S256: Introducing Gemini 4 Hydrogen for Agentic Workflows. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen
- S257: Vision - Claude Platform Docs. https://platform.claude.com/docs/en/build-with-claude/vision
- S258: Images and vision - OpenAI API. https://developers.openai.com/api/docs/guides/images-vision
- S259: RFC 8693 - OAuth 2.0 Token Exchange. https://datatracker.ietf.org/doc/html/rfc8693
- S260: RFC 9700 - Best Current Practice for OAuth 2.0 Security. https://datatracker.ietf.org/doc/html/rfc9700
- S261: Token Exchange - OAuth 2.0. https://oauth.net/2/token-exchange/
- S262: OAuth 2.0 Extension: On-Behalf-Of User Authorization for AI Agents. https://www.ietf.org/archive/id/draft-oauth-ai-agents-on-behalf-of-user-01.html
- S263: Explaining OAuth Delegation, 'On Behalf Of', and Agent Identity for AI Agents. https://blog.christianposta.com/explaining-on-behalf-of-for-ai-agents
- S264: Multi-Tenant AI Agents: Why Data Isolation Starts at the Database. https://www.cockroachlabs.com/blog/multi-tenant-ai-agents-why-data-isolation-starts-at-the-database
- S265: Multi-tenant AI agent isolation for SaaS platforms. https://blaxel.ai/blog/multi-tenant-isolation-ai-agents
- S266: What are Durable Objects?. https://developers.cloudflare.com/durable-objects/what-are-durable-objects/
- S267: Build Agents on Cloudflare. https://developers.cloudflare.com/agents/
- S268: Cloudflare Durable Objects. https://developers.cloudflare.com/durable-objects/
- S269: Agentic AI – Threats and Mitigations. https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/
- S270: Agentic AI - Threats and Mitigations. https://genai.owasp.org/download/45674/?tmstv=1739819891
- S271: Firecracker: Lightweight Virtualization for Serverless Applications. https://www.usenix.org/conference/nsdi20/presentation/agache
- S272: Firecracker: Lightweight Virtualization for Serverless Applications. https://www.usenix.org/system/files/nsdi20-paper-agache.pdf
- S273: firecracker-microvm/firecracker: Secure and fast microVMs for serverless computing.. https://github.com/firecracker-microvm/firecracker
- S274: How frontier models train on outcomes in 2026. https://huggingface.co/blog/sergiopaniego/agentic-rl-2026
- S275: Claude's new constitution. https://www.anthropic.com/news/claude-new-constitution
- S276: RLAIF vs. RLHF: Scaling Reinforcement Learning from Human Feedback with AI Feedback. https://arxiv.org/abs/2309.00267
- S277: Constitutional AI: Harmlessness from AI Feedback. https://arxiv.org/abs/2212.08073
- S278: RLAIF vs. RLHF: Scaling Reinforcement Learning from Human Feedback with AI Feedback. https://arxiv.org/html/2309.00267v3
- S279: RLHF Book: Reinforcement Learning from Human Feedback and LLM Post-Training. https://rlhfbook.com/
- S280: Finding GPT‑4’s mistakes with GPT‑4. https://openai.com/index/finding-gpt4s-mistakes-with-gpt-4/
- S281: Direct Preference Optimization: Your Language Model is Secretly a Reward Model. https://arxiv.org/abs/2305.18290
- S282: Structured Outputs Across LLM Providers: 244 Models Tested. https://www.requesty.ai/blog/structured-outputs-across-llm-providers-the-compatibility-mess
- S283: IFStruct: Measuring structured-output compliance. https://www.liquid.ai/blog/ifstruct-v1.0
- S284: Structured model outputs. https://developers.openai.com/api/docs/guides/structured-outputs
- S285: Structured outputs. https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- S286: Structured Outputs. https://docs.vllm.ai/en/stable/features/structured_outputs
- S287: Output. https://sdk.vercel.ai/docs/reference/ai-sdk-core/generate-object
- S288: Generating Structured Data. https://sdk.vercel.ai/docs/ai-sdk-core/generating-structured-data
- S289: Sandboxing in Gemini CLI. https://geminicli.com/docs/cli/sandbox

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
