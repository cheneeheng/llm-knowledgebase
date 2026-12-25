# Appendix C — December 2026 Update

*This appendix records what changed between the September 2026 update ([Appendix A](appendix-a-september-2026-update.md)) and December 25, 2026. Every claim cites a source opened on December 25, 2026 (C.9). Claims that rest only on a secondary source (a news site, an aggregator, or Wikipedia) are marked **secondary**, and claims that could not be confirmed are marked **unverified**. The quarter brought no new protocol revision. The changes are in governance (a fixed MCP release cycle, A2A and Agent Skills under one foundation), in a wave of MCP server vulnerabilities, in evidence that simple memory holds up better than expected, and in another model generation.*

## C.1 MCP: no new revision, a fixed release cycle, staged extensions (Chapters 3.4, 8.5; Appendix A.1)

- **2026-07-28 is still the latest specification.** No newer revision was found. The release that had been targeted for December 2026 moved to **March 30, 2027** under SEP-3398 (accepted October 14, 2026) [1][2]. Appendix A.1's guidance (build stateless, use explicit handles) stands unchanged.
- **Releases now follow a six-month schedule.** Specification releases generally land on the last Tuesday of March and September, so the next versions are expected to be `2027-03-30` and `2027-09-28`. Each cycle has named release managers, planning starts eight months before release, a soft freeze falls 2.5 months before and a hard freeze one month before, and Tier 1 SDK betas arrive 1.5 months before [1]. **What you do with it:** schedule MCP upgrade work twice a year, and test against the SDK betas in the six weeks before each release.
- **Extensions have three stages.** SEP-3392 defines Experimental, Beta, and Stable stages (dated October 29, 2026 by a Microsoft security guide, **secondary**) [3]. The official overview states that extensions are disabled by default at every stage and need explicit opt-in, and that an extension becomes Stable only with a new core protocol revision [4]. Current status [4]:
  - Stable: OAuth Client Credentials, Enterprise-Managed Authorization, MCP Apps.
  - Beta: Tasks (marked as headed for the core), Skills over MCP, Server Cards, Events. The Events extension was added on November 19, 2026 (**secondary**) [3].
  - Experimental: interceptors, variants, tool annotations, file uploads, filesystems.
- **Tasks is listed as Beta, not Stable.** Appendix A.1 called Tasks "an official extension". That remains true, but do not read it as Stable: under the staged model it is Beta until a core revision promotes it [4].
- **File transfer is coming as an extension.** The `io.modelcontextprotocol/files` extension for uploads and downloads works with revision 2026-07-28 and later. On November 10 the maintainers called it experimental, with no reference implementation yet, and expected to finalize it by the end of the year [5]. The extensions overview still lists it as experimental [4].
- **Draft changes to track.** The draft restores an optional `_meta` field on several request and result types that was dropped by mistake in 2026-07-28, and it moves the Client ID Metadata Document reference from IETF draft `-00` to `-03` as a requirement [6]. Neither is in a released revision yet.
- **More Tier 1 SDKs.** The Ruby SDK (October 30) and the Swift SDK (December 17) reached Tier 1, each with full 2026-07-28 support and a 100% conformance pass rate. These join the four Tier 1 SDKs named in Appendix A.1 [7].

## C.2 A2A: foundation move, no new stable version (Chapter 8.5; Appendix A.2)

- **A2A is joining the Agentic AI Foundation (AAIF)**, the foundation that already hosts MCP, as a hosted project. The AAIF announced this on August 17, 2026. The same post dates A2A v1.0 to March 2026 and repeats the figure of more than 150 backing organizations [8]. Chapter 8.5's portability hedge, MCP for tools and A2A for agents, now sits with one foundation.
- **The latest stable A2A release is v1.0.1** (May 26, 2026). The project's release page shows nothing newer [9].
- **A v1.1 release candidate is unverified.** One news site reports a v1.1.0 release candidate tagged on October 29, 2026 that adds two-way streaming while a task runs (`SendLiveMessage`) and client-written artifacts [10]. The official release page did not show it [9]. Do not plan against it until it appears there.
- **An open-source gateway for agent traffic joined the same foundation.** Envoy AI Gateway was renamed Agent Router and joined the AAIF on September 9, 2026. It is Apache 2.0 licensed, runs Envoy as its data plane, and offers one router for MCP tools with MCP authorization [11]. This is one open-source option for the gateway that Appendix A.6 decision 2 calls for. The announcement does not mention A2A traffic.

## C.3 Agent Skills: neutral governance and much wider adoption (Appendix A.3)

- **Agent Skills became an AAIF hosted project on October 22, 2026**, with governance by a multi-company Technical Steering Committee [12]. The project adopted a governance document on November 4, 2026, which promises tagged specification releases with a changelog [13]. Appendix A.3 first said the foundation already stewarded the format in September. It now carries the October 22 date [12].
- **Adoption figures grew.** The AAIF post reports more than 70 agent platforms supporting the format, over 1 million published skills, and nearly 280 million installations, with the last two figures attributed to the skills.sh registry [12]. Appendix A.3 gave roughly 40 products for mid-2026.
- **No versioned specification release yet.** Neither the site nor the repository showed a version number or changelog on December 25, 2026 [13][14]. Pin third-party skills by commit, as Appendix A.3 advises, until tagged releases exist.
- **Skills can be served through MCP.** The Skills over MCP extension (`io.modelcontextprotocol/skills`, SEP-2640) exposes a skill package as MCP resources under a `skill://` scheme, with an optional catalog at `skill://index.json` holding each skill's name, description, and location. The client loads the catalog and fetches full content on demand [15]. It is a Beta MCP extension [4]. The working group's own early experiments found that models often ignored available skills [15], so measure whether your agent actually loads a skill before relying on this path.

## C.4 Security: MCP servers were the weak point this quarter (Chapters 3.4, 3.5, 10, 12; Appendix A.4)

Appendix A.4's incidents were about agents misbehaving. This quarter's disclosures are about the servers agents connect to.

- **The reference git server (confirmed, primary source).** Release v2.7.0 of the official `modelcontextprotocol/servers` repository (December 5) fixed 32 security advisories: 5 critical, 11 high, 9 medium, 7 low. The critical ones let a repository's own settings make `mcp-server-git` run a program, for example through `gpg.program` during a merge, or through repository-defined filters. The fixed package is `mcp-server-git` 2026.12.5, and earlier versions remain affected [16]. **Lesson:** a tool that operates on untrusted content (here, a cloned repository) inherits that content's ability to execute code. Chapter 3.5's blast-radius rule applies to the tool server as well as to the model.
- **Other disclosures (secondary sources only; the vendor advisories were not opened):**
  - `mcp-memory-service`: four critical flaws (CVSS 9.4) let unauthenticated callers read, alter, or delete stored agent memories when the service is reachable beyond localhost. The reported root cause is that authentication was wired into each transport separately instead of being enforced in one place. Version 13.0.0 is reported to fix all of them [17]. A writable memory store is a path to steering later sessions, which is Chapter 5's memory-poisoning risk.
  - AWS Serverless MCP Server (CVE-2026-155803): agent-supplied values were inserted into a generated CloudFormation template without escaping, so injected content could create IAM roles with the developer's local AWS permissions when the server ran with `--allow-write`. Reported fixed in 0.2.5 on December 21 [18].
  - AWS API MCP Server (CVE-2026-115413): versions 1.3.0 through 1.5.x over streamable HTTP with OAuth accepted tokens issued for other applications, because the audience check was missing. The reported fix is 1.6.0 plus setting the expected audience [19]. This is the failure that Appendix A.1's authorization hardening is meant to prevent.
  - `gemini-mcp-tool` (CVE-2026-142216): a `model` parameter passed raw command-line flags through, so an injected agent could send `--yolo`, switch off approvals, and run host commands. No fixed release was reported [20].

**Additions to Appendix A.4's guardrails:**
1. **Patch MCP servers like any exposed service.** Track advisories for every server you run, including the reference ones, and pin versions.
2. **Bind local MCP servers to localhost and enforce authentication centrally**, not per transport. Validate the token audience.
3. **Never let tool arguments reach a command line or a template unescaped.** Treat every argument as attacker-controlled, because prompt injection makes it so.
4. **Run write-capable tools with the least cloud permission that works**, never with a developer's full local credentials.

## C.5 Benchmarks: Terminal-Bench 4.x, and the scaffold gap again (Chapters 1, 9.4; Appendix A.4)

- **Terminal-Bench 3.0 is no longer the current version.** Version 4.0 (August 28, 2026) removed 8 saturated tasks and fixed 19, leaving 66 of 3.0's 74, set a flat eight-hour agent timeout, and made the benchmark continuous with semantic versioning [21][22]. Version 4.1 (November 9, 2026) kept the same tasks and hardened the verifiers against reward hacking. It notes that 44 tasks run agent-authored code during verification. Regrading changed about 1.16% of 11,550 trials, and all 35 agents stayed within their original 95% confidence intervals [23]. Appendix A.4 first named 3.0 as the current yardstick and now records the move to 4.0. Read 4.1 as the current version.
- **Top scores roughly doubled since 3.0's launch.** On an independent leaderboard that runs every model in the same minimal harness (one bash tool, average of three runs), the December 22 standings were GPT-6.3 Astra 71.72%, Claude Opus 5.6 67.17%, Claude Fable 5.2 66.16%, GPT-6.2 Astra 65.66%, and Gemini 4 Carbon and the open-weight Kimi K3.1 Pro tied at 64.14% [24]. Scores are not comparable across benchmark versions [24].
- **The same model scores differently in a different harness.** Anthropic's own launch page reports Opus 5.6 at 73.0% on Terminal-Bench 4.1 [25], against 67.17% in the independent minimal harness [24]. The launch page does not name its harness. This is Chapter 1's scaffold effect in current numbers: compare models only inside one harness, and prefer the harness you will ship.
- **Cost per task now varies more than score.** The same leaderboard reports per-task cost: Opus 5.6 at USD 2.56, GPT-6.3 Astra at USD 5.53, and Fable 5.2 at USD 14.56, for scores within six points of each other [24]. Add cost per resolved task to your trajectory evals (Chapter 9) beside pass rate.

## C.6 Memory: simple retrieval is a strong baseline, and use matters more than recall (Chapter 5)

Three papers from October and November 2026 support Chapter 5's advice to earn memory complexity by measurement, and add a new failure to test for.

- **Plain RAG beats most agentic memory systems on recall benchmarks.** A plain retrieval baseline with no extraction, summarization, or memory mutation ranked first in six of seven benchmark and model settings across LoCoMo, LongMemEval, MEME, and MemoryAgentBench, ahead of the strongest agentic memory system by 0.13 to 5.53 points [26]. A second paper's deliberately minimal memory (chained notes, hybrid BM25 plus cosine retrieval, one model call per write or query) matched the prior best on LongMemEval-S and BEAM and beat the best memory baseline on EverMemBench by 5.7 to 6.3 points. On probes that require applying a remembered rule or pattern, no architecture won everywhere [27].
- **Memory that is delivered is often not used.** Across 8,000 SWE-bench Verified episodes with three memory systems, resolve rates stayed within 0.4 percentage points of a no-memory baseline [28]. Task success alone cannot tell you whether memory helped.
- **Rules survive compaction but get followed less.** A benchmark of rule compliance after context compaction found that compaction rarely deletes the rule, yet compacted runs that still hold the rule violate it more than twice as often as runs with the full history [29]. This sharpens Chapter 5's "preserve invariants" advice: keeping the rule in the summary is not enough.

**What you do with it:** start long-term memory as hybrid retrieval over raw notes (Chapter 7's baseline) and add extraction or graph memory only when an eval shows a gap. Evaluate memory at the point of use (did the agent act on what it retrieved), not only by final answer. After compaction, restate operating rules prominently, for example by re-injecting them from the system prompt, and test rule compliance after compaction as its own eval.

## C.7 Models and routing (Chapters 8, 10.5; Appendix A.5)

- **Anthropic.** Claude Fable 5.2 (November 9) costs USD 8 per million input tokens and USD 40 per million output tokens, generates output up to 30% faster than Fable 5.1, and is positioned to act as an advisor or orchestrator, while the launch page recommends the Opus tier as the daily driver for most coding and knowledge work [30]. Claude Opus 5.6 and Sonnet 5.6 (December 21) are priced the same as their 5.5 predecessors, expose five effort levels (Low to Max), and operate a computer with mouse and keyboard [25].
- **OpenAI (secondary: Wikipedia).** GPT-6 Astra reached general release on September 4, GPT-6.2 Astra and Sol followed in mid-November (the article's sources give November 17 and 18), and GPT-6.3 Astra on December 11 [31].
- **Google (secondary).** Gemini 4 Carbon became generally available on November 10 with a 1,048,576-token context window and three thinking levels [32]. A news report describes Gemini Helium as a mid-tier model built for subagents that produces more than 40% fewer output tokens than its sibling at similar quality [33].
- **Open weights (secondary).** DeepSeek-V4.1-Flash-1214 (December 14) added computer use [33].

**Routing consequence.** Appendix A.5's tier × effort rule holds, with two additions. First, vendors now sell models aimed at specific roles in a multi-agent system: an expensive orchestrator or advisor tier above the daily-driver tier, and cheap, terse subagent models [30][33]. Chapter 6's orchestrator-worker pattern therefore maps onto a price list: put the top tier only where planning quality pays for itself. Second, the top tier is not the top scorer on agentic work per dollar (C.5), so route by measured cost per resolved task.

## C.8 Decisions

1. **Stay on MCP 2026-07-28** and plan upgrades around the March and September release dates, starting with `2027-03-30`.
2. **Enable MCP extensions deliberately.** Stable ones are safe to build on. Treat Beta ones (Tasks, Skills over MCP, Server Cards, Events) as subject to change.
3. **Patch and pin every MCP server**, upgrade `mcp-server-git` to 2026.12.5 or later, and apply the four guardrails in C.4.
4. **Keep A2A at v1.0.x** until a v1.1 release appears on the official release page.
5. **Pin third-party skills by commit** until the specification ships tagged releases.
6. **Read Terminal-Bench 4.1, not 3.0**, compare models inside one harness, and track cost per resolved task.
7. **Start memory as plain hybrid retrieval**, evaluate it at the point of use, and test rule compliance after compaction.
8. **Route orchestrator, worker, and subagent roles to different tiers**, validated on your own trajectory evals.

## C.9 Sources

All opened on December 25, 2026.

1. Model Context Protocol blog, *A More Predictable Release Cycle for MCP* (November 11, 2026) — https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/
2. SEP-3398, *Release cycle updates* — https://modelcontextprotocol.io/seps/3398-release-cycle-updates
3. Microsoft, *MCP Azure Security Guide: What's new* (reviewed November 26, 2026; secondary) — https://microsoft.github.io/mcp-azure-security-guide/whats-new/
4. Model Context Protocol, *Extensions overview* — https://modelcontextprotocol.io/extensions/overview
5. Model Context Protocol blog, *Exploring File Uploads and Downloads in MCP* (November 10, 2026) — https://blog.modelcontextprotocol.io/posts/exploring-file-uploads-and-downloads-in-mcp/
6. Model Context Protocol, draft specification changelog — https://modelcontextprotocol.io/specification/draft/changelog
7. Model Context Protocol blog index (Ruby SDK Tier 1, October 30; Swift SDK Tier 1, December 17; post summaries only) — https://blog.modelcontextprotocol.io/
8. Agentic AI Foundation, *A2A joins AAIF's open agentic stack* (August 17, 2026) — https://aaif.io/blog/a2a-joins-aaif
9. A2A project releases — https://github.com/a2aproject/A2A/releases
10. PPC Land, A2A coverage (November 12, 2026; secondary) — https://ppc.land/agent2agent-protocol-a2a/
11. Agentic AI Foundation, *Envoy AI Gateway becomes Agent Router and joins AAIF* (September 9, 2026) — https://aaif.io/blog/agent-router-joins-aaif
12. Agentic AI Foundation, *Agent Skills: Sharing Team Expertise Across AI Agents* (October 22, 2026) — https://aaif.io/blog/agent-skills-sharing-team-expertise-across-ai-agents
13. Agent Skills governance document (adopted November 4, 2026) — https://github.com/agentskills/agentskills/blob/main/GOVERNANCE.md
14. Agent Skills site — https://agentskills.io/
15. Agentic AI Foundation, *Skills Over MCP* (June 18, 2026) — https://aaif.io/blog/skills-over-mcp
16. `modelcontextprotocol/servers` release v2.7.0 (December 5, 2026) — https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0
17. i10x, *Four critical mcp-memory-service flaws expose AI memory without login* (December 23, 2026; secondary) — https://i10x.ai/news/mcp-memory-service-four-critical-flaws-expose-ai-memory
18. i10x, *AWS Serverless MCP Server flaw lets agent content create IAM roles* (December 23, 2026; secondary) — https://i10x.ai/news/aws-serverless-mcp-server-cve-2026-155803-template-injection-iam-roles
19. Cloud Security Alliance Labs, *Frontier Ready Daily* (December 6, 2026; automated digest, secondary) — https://labs.cloudsecurityalliance.org/research/frontier-ready-daily-20261206/
20. *Agent Security Index #1: 15 Agent and MCP Incidents From 1-10 Dec 2026* (secondary) — https://dev.to/kielltampubolon/agent-security-index-1-15-agent-and-mcp-incidents-from-1-10-dec-2026-scored-528a
21. Terminal-Bench 4.0 announcement (August 28, 2026) — https://www.tbench.ai/news/terminal-bench-4-0
22. Snorkel AI, Terminal-Bench 4.0 leaderboard (task counts) — https://snorkel.ai/leaderboard/terminal-bench-4-0/
23. Terminal-Bench 4.1 announcement (November 9, 2026) — https://www.tbench.ai/news/terminal-bench-4-1
24. Vals AI, Terminal-Bench 4.1 leaderboard (updated December 22, 2026) — https://www.vals.ai/benchmarks/terminal-bench-4-1
25. Anthropic, *Introducing Claude Opus 5.6 and Claude Sonnet 5.6* (December 21, 2026) — https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
26. Bao et al., *Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought* (October 22, 2026) — https://arxiv.org/abs/2610.30755
27. Liu et al., *RAG in a Trenchcoat: When Minimal Memory Is Enough for Agentic Systems, and When It Isn't* (NeurIPS 2026; November 17, 2026) — https://arxiv.org/abs/2611.22179
28. Xu, Li, and Xu, *Delivered, Not Used: Evaluating Agent Memory at Its Point of Use* (November 1, 2026) — https://arxiv.org/abs/2611.01718
29. Zha et al., *Do Agents Still Follow the Rules? Benchmarking Rule Compliance under Agent Context Compaction* (November 2, 2026) — https://arxiv.org/abs/2611.03223
30. Anthropic, *Introducing Claude Fable 5.2 and Claude Mythos 5.2* (November 9, 2026) — https://www.anthropic.com/claude-fable-and-mythos-5-2
31. Wikipedia, *GPT-6*, *GPT-6.2*, *GPT-6.3* (secondary) — https://en.wikipedia.org/wiki/GPT-6, https://en.wikipedia.org/wiki/GPT-6.2, https://en.wikipedia.org/wiki/GPT-6.3
32. The Model Press, *Gemini 4 Carbon release* (November 11, 2026; secondary) — https://themodelpress.com/news/2026/11/gemini-4-carbon-release
33. PYMNTS, *Cheaper AI Agents Put Pressure on Premium Models to Prove Their Worth* (December 23, 2026; secondary) — https://www.pymnts.com/news/artificial-intelligence/2026/cheaper-ai-agents-put-pressure-premium-models-prove-their-worth/
