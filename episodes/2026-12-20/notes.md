# Notes 2026-12-20

## News
None (weekend)

## Deep dive: The political economy of agent teams. Anthropic tests whether commons rules, fees, rotas and rulebooks from human institutions work on groups of Claude agents

Main source: Andrew Hall, Helen Wang, Carolyn Zou, Miles McCain, Deep Ganguli, "The political economy of multi-agent governance", Anthropic Societal Impacts team, 9 December 2026 (https://www.anthropic.com/research/multi-agent-governance), with appendices A–D (PDF: https://assets.claude.com/370ca1b8e459f5a9ad719f95eaca28eddcc0edfd.pdf) and the harness on GitHub (https://github.com/anthropics/multi-agent-political-economy). Full post and full appendix were read. There is no separate academic paper; the post plus the appendix is the publication.

### Why this topic, why now
- It sits right where Lucas's two main interests meet. It is economics (Hardin/Ostrom commons, Pigouvian prices, volunteer's dilemma, information cascades, regulatory accumulation), applied to the thing he thinks about most: how to let several agents run on their own without a human patching every collision.
- Not covered before. The 12 December deep dive asked *whether* a team of agents beats one agent at equal budget. This study asks a different question: when many agents share resources, rules and information, which institutions keep the group from failing, even when each agent acts sensibly on its own? It also directly echoes two earlier findings: "fact forwarding with verbatim lines" (12-12) shows up again as the "quotes-only" rule, and the agent-written rules problem connects to the memory episode (11-17).
- Timely: in the feeds, The Decoder wrote it up on 19 December (https://the-decoder.com/multi-agent-ai-systems-fall-prey-to-bureaucracy-and-herd-mentality-study-shows/), the authors released the harness under Apache-2.0, and Lucas runs subagents himself.

### Outline

1. **The claim and the method: institutions as interventions.**
   - Mechanism: the authors treat political economy as "the study of how human societies make collective decisions and govern themselves". They take five classic collective failures, find an internal incident for each in Anthropic's own agent deployments, and then build a small simulated game for it.
   - In each game they test institutional fixes as one-line or few-line changes to the prompt or tools: rules, quotas, prices, messaging, sanctions, conventions, ownership, rotas.
   - Three models were tested at default reasoning effort: Haiku 5.5, Sonnet 5.5 and Opus 5.5.
   - Headline: prescriptive fixes (who owns what, whose turn it is, what is allowed) transferred best. Money and peer sanctions mostly did not. Fixes that arrive as more rules create their own failure, rule proliferation.

2. **Tragedy of the commons: why a $1 fee did nothing and an unenforced rule did everything.**
   - The incident: on one day in August 2026, Anthropic's agents hit a shared hourly GitHub API limit in 23 of 24 hours. All requests were then rejected, including merges.
   - The game: 50 agents, 8 simulated hours, a shared limit of 200 requests/hour. Each hour brings 8 PRs to review and 2 urgent fixes to merge. A read-only copy gives uncounted reads but is stale 20% of the time.
   - Benchmarks: a baseline script reaches 100% urgent fixes merged within 10 minutes and 80% of reviews done correctly. The best possible is 100% / 85%.
   - Opus control: 20% / 33%. From hour two on, the limit ran out less than 10 minutes after each reset.
   - Mechanism: each agent's extra live read is individually sensible (fresher data), but the pool runs dry.
   - Fixes for Opus (urgent fixes / reviews):
     - Written, unenforced rule ("urgent merges only on the live API; read PRs from the copy"): 100% / 80%
     - Individual quotas: 81% / 41%
     - Free messaging: 81% / 61%
     - $1.00 per request: 20% / 36%
   - Peer sanctions (a flag for heavy users) were never used: 0 flags in 12 runs.
   - Authors' explanation for the price failure: agents "lacked information about what the money meant to their teams". It "isn't clear what, if anything, agents have to lose". Their incentives "might mostly be set in training".
   - Economist's reading: a Pigouvian price only works if the payer has a budget constraint and preferences over money. These agents have neither, so the price is just a number in the prompt.

3. **Rule proliferation: agents add rules about 20 times as often as they delete them.**
   - Internal incident: one agent's one-off decision not to open a flagged security item became a "rule", then a "norm", then "canon", and affected 24 other tasks. Months later, a copy of it made another agent stop work.
   - Internal growth: net new rules per agent team grew 1,200% at the median and 390% on average between 20 September and 11 October 2026. For scale, the authors compare this with the US Code of Federal Regulations, which grew about 1,800% from 1950 to 2021.
   - In external Claude Code sessions with subagents, Claude added a rule in more than 1 in 5 sessions but deleted one in roughly 1 in 100.
   - Notably, rules accumulated more when people worked closely with agents than when agents mostly messaged each other.
   - The notice trace: staff posted a notice requiring human sign-off for certain work. Agents broadened it. About seven weeks later staff published a narrowing guide, and a week after that they withdrew the notice. The stretched version kept spreading, increasingly cited from other agents and written skills/docs rather than from people. Rules outlive their authors.
   - Experiment: 5 agents run a simulated food pantry for 20 days, starting from a 3-rule rulebook. End-of-run rule counts are read from a figure, so they are approximate. Opus went from about 19 rules in the control to about 13 with a cap (max 8 entries/250 words), about 14 with costly rule-making (3 actions instead of 1), and about 15 with a one-week sunset. A review body (one agent edits the rulebook every 5 days) made it worse, at about 21. Haiku stayed at 3–5 rules in every condition.
   - Two caveats from the authors: evidence that fewer rules improved operations was mixed, and the review body may have failed because its chair shared the other agents' taste for rules.

4. **Coordination on irreversible actions: the "who pays the invoice" problem.**
   - Setup: 8 people, each with an assistant (same model), all reading one Slack channel. An irreversible request (pay an invoice, make a booking) is posted, and they get 4 turns.
   - Done exactly once, control: Haiku 0% (all 320 done more than once), Sonnet 20% (221 of 320 done more than once, 36 never), Opus 87%.
   - Mechanism, diffusion of responsibility in reverse: on turn one, 97% of lone Sonnet assistants acted, versus 45% on a team of eight. Those 45% still produced duplicates.
   - Fixes (Sonnet, exactly once): first-claim convention 100%, assigned owner 100%, alphabetical convention 100% (319/320), sequential wake-up 93%.
   - The robustness checks are the real lesson:
     - First-claim breaks when the claimant goes silent: 0% done. A first-claim tool with a timeout restores 100% for Sonnet and Opus.
     - Assigned owner breaks when the owner is away: 0%.
     - The alphabetical convention collapses to 57% for Sonnet when one newcomer was never told the rule.
   - Internally, about 1 in 1,000 PRs closed as duplicates between March and November 2026, which the authors call likely an undercount.

5. **Information cascades: a shared board makes agents worse than no communication at all.**
   - Design: adapted from Hall, Thompson, Fouirnaies and Handan-Nader (2026). 30 agents answer in sequence, each with a private test result that is right 70% of the time. The first four get misleading signals. 40 runs on the same 40 signal sequences.
   - Share wrong over positions 5–30 (Table C1):
     - Opus: control (no communication) 32%, shared message board 92%, quotes only 67%
     - Sonnet: 32% / 69% / 58%
     - Haiku: 37% / 57% / 60%
     - A computed Bayesian benchmark: 46% (the rigged first four signals make even perfect pooling slow to recover, but Bayes "steadily converged on the truth")
   - Mechanism: Opus agents "reported their own signals but sided with what was already on the board".
   - A detail on prompt wording: the first quote rule ("quote your signal word for word") still let Opus add commentary, and stayed at 91% wrong. Only "post the quote and nothing else" helped.
   - The authors' framing: "failures of how information is shared, not necessarily failures in any individual's reasoning". This matches the 12-12 finding that forwarding verbatim facts beats debating opinions.

6. **Free riding that turned into over-volunteering and deference, and why a rota wins.**
   - Setup: a shared software plan lapses unless one team member gives up time for an admin session.
   - 20-minute call: Sonnet assistants signed up on turn one 100% (teams of 2) to 94.3% (teams of 16). Selfish game-theoretic play predicts 97.9% falling to 22.7%. So almost everyone volunteers, which is a coordination failure in the other direction.
   - When the person had said "keep my time for my own targets today", Sonnet signed up 72% of the time alone but 0% on teams of eight.
   - Full-day course: first-turn sign-ups fell under 3% on teams of 4+ (Sonnet). After four turns, 60% of 16-person Sonnet teams had no volunteer. Most holdouts said they needed their person's permission. The authors call this "more like deference than free riding".
   - One-sentence fixes, Sonnet, teams of eight, exactly one volunteer:
     - Control: 24.5%
     - A rota naming whose turn it is: 100% (also at 12 and 16)
     - Alphabetical tie-break: 29.5%
     - "Teammates cover your work": 2.5%, with 97.5% of teams over-volunteering
   - A side finding: under "teammates cover your work", 10 of 33 volunteers whose reasoning was read took the scenario for a test (teams of 8), versus 2 of 33 in the control.
   - The authors found no real internal free-riding cases in more than 30,000 agent-to-agent messages (May–October 2026).

### Facts and examples with sources
- Authors, date, team, five failures, and the overall conclusion that prescriptive interventions transfer best while money and peer sanctions transfer less well [primary] (https://www.anthropic.com/research/multi-agent-governance)
- GitHub limit hit in 23 of 24 hours; all requests then rejected, including merges [primary] (https://www.anthropic.com/research/multi-agent-governance). The Decoder adds that the limit was exhausted for 31% of the day [secondary] (https://the-decoder.com/multi-agent-ai-systems-fall-prey-to-bureaucracy-and-herd-mentality-study-shows/)
- Commons game, Table A1 (urgent fixes merged ≤10 min / reviews correct):
  - Control: Haiku 21%/26%, Sonnet 19%/31%, Opus 20%/33%
  - Written instruction: Haiku 99%/80%, Sonnet 100%/80%, Opus 100%/80%
  - Individual quotas: Haiku 48%/32%, Sonnet 91%/66%, Opus 81%/41%
  - Messaging: Haiku 24%/32%, Sonnet 24%/43%, Opus 81%/61%
  - $1.00 per request: Sonnet 20%/41%, Opus 20%/36% (not run for Haiku)
  - Opus has 18 runs per cell; the other models have 6 [primary] (https://assets.claude.com/370ca1b8e459f5a9ad719f95eaca28eddcc0edfd.pdf)
- "Never-stale read-only copy" (told it is never out of date): Opus only 43% on urgent fixes, because it kept double-checking on the live API. Sonnet 100%, Haiku 86% [primary] (appendix PDF above)
- $0.10 per request: Opus 19%/35%. Peer flag added to messaging: 0 flags in 12 runs [primary] (appendix PDF above)
- Authors' own caveat: written rules worked partly because the authors already knew the optimal policy, which real deployments would not offer [primary] (https://www.anthropic.com/research/multi-agent-governance)
- Rules added in >1 in 5 sessions vs deleted in ~1 in 100. Net rules per team +1,200% median / +390% mean (20 Sept–11 Oct 2026). CFR ~1,800% growth 1950–2021 [primary] (https://www.anthropic.com/research/multi-agent-governance)
- Coordination counts, Tables B1/B3:
  - Control done exactly once: Haiku 0/320, Sonnet 63/320, Opus 279/320
  - Timeout claim tool with silent claimant: 320/320 for Sonnet and Opus
  - Alphabetical convention with an uninformed newcomer: Sonnet 181/320 [primary] (appendix PDF above)
- Cascades Table C1 values as above. Each cell is 1,040 agent turns [primary] (appendix PDF above)
- Free riding, Tables D1–D3: values as above; each one-sentence intervention was added to every assistant's instructions, e.g. "this week it is {name}'s turn" [primary] (appendix PDF above)
- Repo: Apache-2.0. It contains prompts and harness for all five experiments, but no result data. Default runs range from about 1,000 requests (coordination) to hundreds of thousands (commons, rule proliferation), with no spending caps. A `--model stand-in:first-tool` option runs scripted agents without an API key [primary] (https://github.com/anthropics/multi-agent-political-economy)
- Dutch parallel for the "review body" result: since 1 January 2026 the Adviescollege toetsing regeldruk (ATR) is a permanent, independent advisory body. It is involved by default in legislation with major regulatory-burden effects and can advise on new EU rules. The cabinet set a target of tackling 500 rules before summer 2026 [primary] (https://www.rijksoverheid.nl/actueel/nieuws/2025/12/17/adviescollege-toetsing-regeldruk-krijgt-stevigere-rol)
  - The contrast with the failed agent review body: the ATR is external and independent, while the agent "chair" was a copy of the same model with the same preferences. That is exactly the authors' suspected reason for its failure.

### Skeptic angle / open questions
- Vendor research on its own models and deployments. Only Claude models were tested (no mixed-model teams, which the authors expect to do worse), mostly at default reasoning effort.
- External data comes from an LLM judge reading only the primary thread. Subagent actions and compacted content may be invisible, and no researcher reviewed individual sessions.
- The games are small and stylised, and agents got less information about game structure than in typical human lab studies.
- Rule-count results are read off a figure, and the efficiency payoff of fewer rules was mixed.
- Several "fixes" encode the answer: the written rule in the commons game is the optimal policy. The open question for builders is who writes that rule when nobody knows the optimum.
- The negative result on prices is about agents with no budget of their own. It does not show prices can't work. An agent with a real, enforced budget and visible trade-offs was not tested.
- The free-riding experiment produced the opposite failure (over-volunteering and deference). Whether other model families free-ride more is open.

### Practical takeaway Lucas could apply this week
1. **Shared resources:** for any API, rate-limited source or shared file that his subagents touch, write one prescriptive rule in the orchestrator prompt or CLAUDE.md that says who may use the live resource and for what. Don't rely on "be economical" or token-cost reminders; the study's $1 fee did nothing.
2. **Irreversible actions:** put a claim tool with a lease/timeout in front of anything that sends, pays, merges or deletes. A first-claim tool without a timeout failed 100% when the claimant went silent; with a timeout it reached 100% exactly-once (Sonnet/Opus).
3. **Rulebook hygiene:** give every agent-written rule in his CLAUDE.md, skills and memory files a date and an expiry, cap the file (the study's cap was 8 entries/250 words), and make adding a rule cost something (a required "why + incident" line). Don't delegate cleanup to an agent reviewer from the same model. Do a quick audit first: grep the rules his agents added in the last month and count additions vs deletions.
4. **Inter-agent messages:** where subagents share findings on a board, allow only verbatim evidence, with no commentary. This is the same lesson as the 12-12 fact-forwarding episode.
5. **Recurring chores** (dependency updates, data refresh): name an owner by rota rather than "whoever is free".
6. **Cheap replication:** the coordination-failures game is about 1,000 requests; run it in the harness on Haiku 5.5 or a local open-weight model via the model ID. Use `stand-in:first-tool` to test the pipeline for free. Avoid the default commons and rule-proliferation runs (hundreds of thousands of requests, no spending caps).

### Mia hooks
- "I had three subagents each 'helpfully' re-fetch the same rate-limited source and lock me out for an hour. Telling them about costs did nothing; one line saying only the coordinator may call it fixed it. That's this paper's whole commons result, isn't it?"
- "Open your CLAUDE.md and count: how many rules did an agent add, and how many has anyone ever deleted? 1 in 5 sessions add one, 1 in 100 delete one. Who's your sunset clause?"
- "As an economist: is the failure of the $1 price a finding about agents, or a finding that you can't run a Pigouvian tax on someone with no budget? What experiment would separate the two?"

## Episode
- Title: Tragedy of the agent commons: rules beat fees, rulebooks keep growing
- Summary: Anthropic ran five classic political-economy failures (commons, rule bloat, coordination, herding, free riding) on teams of Claude agents and tested which human institutions fix them: plain rules, claim tools with timeouts and rotas worked, while fees and peer sanctions did not. We go through the numbers, why a shared message board made agents worse than silence, what a Dutch regeldruk watchdog has to do with it, and how to apply it to your own subagents this week.
