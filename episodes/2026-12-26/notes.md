# Notes 2026-12-26

## News
None (weekend)

## Deep dive: The validator is the gate. How to build AI code review you can let decide, and why the reviewer must not share the author's blind spots

- Why this topic, why now:
  - Three primary sources landed within ten weeks of each other. On 15 October 2026 Anthropic described how the Claude Code team decides which PRs merge without a human. On 23 December 2026 Greptile released v6 and an open benchmark, Validation Bench v0.1. On 24 December 2026 Latent Space interviewed Greptile's CEO about letting a reviewer auto-merge. Together they show a shift: the review agent is stopping being a helper and becoming the gate that decides what merges.
  - For Lucas this is priority 1 in practice. If an agent writes the code (or the replication script), something other than him has to decide whether it is correct. The design questions are general: how independent must the checker be, what precision does it need when an agent acts on every comment, how do you stop the fix-review loop from running forever, and which changes may pass with no human at all.
  - Not covered before: the 2026-12-14 deep dive (nanolize) was about keeping tests away from the coding agent, and 2026-12-21 was about finding logic bugs with informal proofs. Today is about the review gate itself: how to measure it, make it independent, tier it by risk and make it converge.

- Outline:
  1. **From reviewer to gate: what "valid" means.** Daksh Gupta (Greptile) says a code change is valid if three things hold: it does not break the user contract (expected behaviour), it does not raise the future chance of a contract violation (performance, scalability, maintainability), and it fulfils the author's stated intent. Anything else counts as a bug. In his view security bugs are mostly logic bugs with security consequences. The mechanism: once a reviewer decides whether code merges, it is effectively an eval, and evals have to be independent of the thing they grade. This is also why both Greptile and Anthropic make the reviewer read the PR's stated intent, not just the diff.
  2. **Precision matters more when the reader is an agent.** A human ignores a nitpick. An agent "resolves" every comment, so false positives turn into overly defensive code. Gupta calls the result slop and says Greptile cares about precision "nearly as much" as recall. Anthropic's design applies the same logic. Several agents hunt for bugs in parallel, a separate group votes on each finding, and a finding is posted only if enough of them agree. Style, diagnostic and cleanup findings are dropped. The mechanism is generate-then-verify: high-recall search followed by a consensus filter. This links to point 4, because the filter only works if the voters don't share the same errors.
  3. **Measuring a reviewer honestly: Validation Bench v0.1.** It takes real merged PRs and builds the answer key from several sources: later fixes and reverts, frontier models and commercial reviewers. A different-family judge pair scores comments that match no known bug. Three design lessons apply to any eval Lucas builds:
     - (a) Almost all severe ground truth came from what happened after merge. 169 of the 227 P0/P1 bugs came from later fixes and reverts, against 43 found by frontier models and 15 by commercial reviewers.
     - (b) An answer key built from human review comments penalises correct extra findings.
     - (c) When reviewers help build the answer key, they are graded partly on their own homework.
  4. **Self-bias and correlated errors: why independence is a measurable property, not a slogan.** Validation Bench split recall into bugs found by that reviewer (or its model family) while the dataset was built, and all other bugs. Every reviewer except Greptile scored higher on its own bugs, Qodo by a factor of about three. The research literature explains the mechanism:
     - LLMs tend to be wrong in the same way, and more so the more accurate they get (Kim et al., ICML 2025).
     - Ten LLM judges with a mean error correlation of 0.21 carry the evidence of about 3.5 independent judges.
     - Three frontier judges from different providers had an error correlation of 0.56 and failed together at 7.7 times the rate independence would predict. So "use a different vendor" is not enough.
     - Mixing frontier and open-weight judges raised the effective number of judges the most.
     - On the self side: models catch errors in user-supplied text far more reliably than the same errors in their own output (Self-Correction Bench). This is the case for a fresh context, and ideally a different model.
  5. **Risk tiers and approvals: deciding where the human goes.** Anthropic's Claude Code team:
     - A classifier sets the risk tier based on the change, not the author, and a second classifier checks whether a person is needed regardless of tier.
     - Low-risk changes (docs, flagged additive changes) need no human approval once automated review and security checks are green. Medium needs one person, high needs two.
     - CI workflow files and owner-listed sensitive paths always need a person.
     - An agent's approval never counts as a person's. Approval is bound to one commit, and new commits need re-approval.
     - The merge queue re-runs checks, and feature flags plus release channels limit the damage.
     - The mechanism: autonomy is granted per change based on blast radius, and reversibility (flags, rollback) is part of the gate. This matches Gupta's line that his answer to "would you auto-merge it" depends a lot on whether the diff touches billing.
  6. **Convergence and keeping the gate calibrated.** A reviewer in a fix loop can run forever: one Claude Code PR went through more than 50 overnight rounds. Git blame showed about 59% of what the reviewer kept flagging predated the PR. Anthropic's fixes:
     - cap the loop at three rounds, then ask the author to reconsider the approach
     - re-review only the diff after the first few passes
     - flag the bug class rather than single lines
     - never repeat a finding

     Results: passing after one review-and-fix round went from 65% to 78%, five or more rounds from 8.9% to 1.5%, mean reviews to pass from 2.08 to 1.32. Calibration: past bug-causing PRs, confirmed by experts, become an eval set scored daily. Prompt, tool or model changes are kept only if the score improves. The reviewer also runs on known-clean PRs to count false alarms. Greptile similarly tracks reverts as signal that "something went wrong here".

- Facts and examples with sources:
  - **Anthropic, "How the Claude Code team does code review"** (published 15 October 2026; Addy Osmani, Morgan Westlee Lunt, Qing Wang) [primary] (https://claude.dev/blog/solving-code-review-at-anthropic/)
    - Claude writes about 90% of Claude Code's own code. [primary]
    - From June to September, merged PRs to Claude Code more than doubled while the share reverted fell by more than 40%. [primary]
    - Anthropic's monorepo went from about 2,500 changes a day in May to more than 30,000 a day in September. [primary]
    - Goal: most PRs merge with at most one human in the loop, with no rise in reverts or incidents. Tracked: human approvals per PR (median and 95th percentile), human comments, and time waiting on a person. Revert and incident rates are the guardrail. [primary]
    - Before the PR, Claude runs tests, build and linter, and a subagent reviews the diff in a fresh context. Repos are set to Quick, Standard or Deep. Findings are tagged Important, Nit or Pre-existing, and each must be fixed or resolved with a reason. A separate security review runs, and open findings from either review block the merge. [primary]
    - Risk tiers: Low (docs, copy, internal-only, additive behind a flag) needs no human approval once automated review and security checks are green. Medium needs one person, High needs two. A classifier sets the tier from the change, not the author. Only trusted authors get the lighter paths. CI workflow files always need a person. An agent's approval never counts as a person's. The person who prompted an agent-written PR is a required reviewer. Approvals cover one specific commit. [primary]
    - Convergence: one review-and-fix round 65% → 78%; five or more rounds 8.9% → 1.5%; mean reviews to pass 2.08 → 1.32. One PR ran more than 50 rounds overnight. About 59% of repeated flags were pre-existing code. Fix: a three-round cap, diff-only re-review, flag the bug class, no repeat findings. [primary]
    - Past bug-causing PRs form an eval set scored daily. Reviewer changes are kept only if the score improves. The reviewer is also run on known-clean PRs to measure false alarms. [primary]
    - The post says there are no circuit breakers yet that tighten approval when revert or incident numbers rise. [primary]
    - Where the post says humans stay essential: deciding what to build, risky code (billing, auto-updater, CI workflows), architecture others will copy, reading evidence, and owning outcomes. [primary]
  - **Anthropic, Code Review for Claude Code** (introduced 9 March 2026, now generally available for Team and Enterprise) [primary] (https://claude.com/blog/code-review)
    - A team of agents searches in parallel, verifies findings and ranks them by severity. Each review takes about 20 minutes on average and is billed by tokens, generally $15–25 per review. [primary]
    - Internally, PRs with substantive review comments rose from 16% to 54%. PRs over 1,000 lines: 84% get findings, averaging 7.5 issues. PRs under 50 lines: 31%, averaging 0.5. Fewer than 1% of findings are marked incorrect by engineers. [primary]
    - The product page says it does not approve PRs and approval remains a human decision. The engineering post above lets automated review clear low-risk changes with no human approval, but an agent can never fill a human approval slot. The Decoder's summary that "Claude approves pull requests" at Anthropic is a simplification of this. [primary] (https://claude.com/blog/code-review), [secondary] (https://the-decoder.com/how-claude-codes-creator-boris-cherny-changed-the-way-he-works-with-his-own-tool/)
  - **Greptile v6** (blog dated 23 December 2026; live for a subset of customers, rolling out "over the coming weeks") [primary] (https://www.greptile.com/blog/greptile-v6)
    - Tiers Base, Plus, Apex. Base costs $1 per review. [primary]
    - On Validation Bench, Apex catches 83.3% of critical and severe bugs at 81.5% precision. Base catches 69.8%. Codex with Astra 6.3 at highest reasoning effort catches 69.6% at an average of $2.68 per review. These are vendor claims on the vendor's own benchmark. [primary]
    - Note that precision definitions differ. Greptile's 81.5% is judged precision on a bug-selected benchmark, while Anthropic's "fewer than 1% marked incorrect" is engineers' feedback in production. They are not comparable. [primary] (both URLs above)
  - **Validation Bench v0.1** [primary] (https://validationbench.com ; repo https://github.com/greptileai/validation-bench)
    - 168 PRs from 36 of 67 candidate open-source repositories, merged July to October 2026. Nearly 200,000 merged PRs were considered. The PRs contain 1,046 verified bugs: 3 P0, 224 P1, 819 P2. Median PR: 5 files, 179 lines. 33 PRs change more than 1,000 lines. [primary]
    - Bug sources: later fixes and reverts gave 174 bugs (169 of them P0/P1), frontier models 424 (43 P0/P1), and commercial reviewers including CodeRabbit, Qodo and Cursor 448 (15 P0/P1). [primary]
    - Severity is rated independently by Opus, Astra and Gemini against a shared rubric, blind to the discoverer. For bugs found by commercial reviewers, at least two of three named models must agree the bug is real. [primary]
    - Recall counts P0/P1 only. Claude Sonnet 5.5 judges whether a comment matches a ground-truth bug. Precision: a comment earns credit if it matches a known bug of any severity, or if two judges from different families (Claude Code with Opus 5.5 and Codex with GPT-6.2 Sol) both confirm a real P0–P2 bug. [primary]
    - Up to three attempts per PR, and a bug counts as caught if any attempt catches it. During review the reviewer can reach only its model's API, not GitHub. [primary]
    - Self-bias table (recall on bugs attributed to that reviewer or its model family vs. the rest):
      - Claude Code with Opus 5.5 xhigh: 88.2% vs 71.3%
      - Claude Code with Fable 5.2 xhigh: 84.3% vs 78.3%
      - Codex with Astra 6.3 xhigh: 72.7% vs 69.3%
      - Qodo: 74.1% vs 25.1%
      - CodeRabbit: 33.3% vs 11.1%
      - Greptile Base: 35.9% vs 71.8%
      - Greptile Plus: 59.0% vs 77.3%
      - Greptile Apex: 76.9% vs 83.6%

      The authors note the two sets may differ in difficulty, so the gap is not a direct estimate of inflation. [primary]
    - Critique of other benchmarks in the launch post:
      - In GitHub's ReviewBench, 98 of 181 high-severity bugs (54.1%) are attributed to Copilot Code Review.
      - SWE-PRBench uses human comments as the answer key, so one valid extra comment can drop precision from 100% to 66.7%.
      - In Qodo's benchmark, 271 of 580 synthetic issues (46.7%) are tied to repo-specific rules.
      - Greptile's own 2025 benchmark had 50 PRs, so one bug moved recall by about two points. [primary]
    - Stated limitations:
      - Recall ignores P2 bugs.
      - Comment worthiness and engineering taste are not measured.
      - PRs were selected because they contain bugs, so false alarms on clean PRs cannot be measured.
      - Claude Sonnet 5.6 and Opus 5.6 have an October 2026 training cutoff, so they are reported separately.
      - Vendor-hosted services could still surface GitHub content.
      - Greptile built the benchmark and is scored on it.

      Code is Apache-2.0 and data is CC BY 4.0. The harness uses Harbor, with three trials per task. [primary]
    - On exclusions, Greptile's v6 blog says it excluded "every bug that only Greptile found", and the README says four such findings were excluded. [primary]
  - **Vendor benchmark context** (DeepSource, 26 February 2026, which has its own stake): every vendor benchmarks itself. On the same five repos, Greptile reported 82% recall for itself, while Augment's evaluation scored Greptile at 45%. DeepSource's recommendations: real ground truth, published versioned datasets, blind judges, independent runs, at least 100 entries. [primary for what the article says] (https://deepsource.com/blog/ai-code-review-benchmarks)
  - **Greptile CEO interview** (Latent Space, 24 December 2026) [primary for his statements] (https://www.youtube.com/watch?v=-qR0XiuQCDo ; https://latent.space/p/greptile/)
    - Greptile says it handles about 2% of all pull requests on GitHub every day. About a quarter of its customers run more than one code reviewer, a share he says used to be higher.
    - Agents "indiscriminately" resolve every finding, so low precision produces overly defensive code. Precision is weighted nearly as much as recall.
    - Customers wired the reviewer into their coding agents (flag → fix → re-check) before Greptile shipped that as Grep Loop, and gave the bot merge permission before Greptile offered it.
    - Greptile tracks reverts as signal for its codebase knowledge base, and exposes that knowledge base to coding agents over MCP.
    - In 2025 Greptile replaced a "flowchart" pipeline (a DAG of restricted inference steps) with agents. Gupta: "every insight is a depreciating asset."
  - **Kim, Garg, Peng, Garg, "Correlated Errors in Large Language Models"** (ICML 2025) [primary] (https://arxiv.org/html/2506.07962v1)
    - 349 models on the HuggingFace leaderboard and 71 on HELM, each on MMLU questions, plus 20 LLMs on 1,800 resume–job pairs.
    - When two models are both wrong, they pick the same wrong answer 42.3% of the time (HuggingFace) and 60% (HELM), against random baselines of about 12.7% and 1/3.
    - Same company, same architecture and higher accuracy all predict more error agreement.
    - LLM judges inflate the accuracy of models that share their errors, especially within the same provider or family. The authors recommend calibrating each model–judge pair against ground truth. [primary]
  - **Hossain, Yousefi, Lim, "Agreement Overstates Evidence: Error Dependence in LLM Judge Consensus"** (arXiv 2609.22512, 18 September 2026) [primary] (https://arxiv.org/pdf/2609.22512)
    - Main bank: five open-weight models × two prompt styles = 10 judges. Mean error correlation is 0.206, so even 10-of-10 agreement is worth about 3.51 independent judges.
    - A test that treats every judge vote as independent declares a significant difference where a per-item test does not in up to 28% of resampled panels. For one panel the figures are z = 2.03 vs 1.52.
    - Frontier bank of GPT-5.6-sol, Claude Opus 5 and Grok 4.5:
      - 91–93% accuracy, error correlation 0.56, and the same error together at 7.7× the rate independence predicts
      - cross-provider frontier correlation (0.42) is close to within-Gemini correlation (0.40)
      - frontier vs. open-weight pairs: 0.07
    - Mixing six frontier and five open-weight judges raises the effective judge count from 1.88 to 3.83 on RewardBench. But the three-frontier bank still had the highest majority accuracy there (0.933 vs 0.915 for the mixed bank).
    - Two GRPO judges differing only in seed correlate at 0.36–0.39.
    - A hidden subgroup of judges that fail together can lower measured correlation while majority decisions get worse.
    - Recommendation: estimate judge accuracy and shared errors on a small trusted set before choosing how to aggregate.
    - Caveat for applying this to code: the paper measures preference judging, not code review. [primary]
  - **Tsui, "Self-Correction Bench"** (arXiv 2507.02778) [primary] (https://arxiv.org/html/2507.02778v2)
    - Tested on 14 open-source non-reasoning models. The average self-correction blind spot is 64.5%: models fix an error when the user supplies it but miss the same error in their own output.
    - Appending "Wait" reduced the blind spot by 89.3% on average.
    - Reasoning models show a small or even negative blind spot. [primary]

- Practical takeaway Lucas could apply this week:
  1. **Make the reviewer actually independent and measure it.** Run the review in a fresh context (a subagent or separate session). Where possible use a different model family from the author, or add an open-weight model as a second voter, because frontier-only panels share errors. Then test it: take 10–20 of your own past commits that were later fixed or reverted (git log is your free answer key, as in Validation Bench) and see what your reviewer catches.
  2. **Track precision, not just recall, because your agent will act on every comment.** Log each finding as fixed, disputed, intentional or irrelevant, as Anthropic does. Also run the reviewer on a few known-clean changes to count false alarms.
  3. **Add convergence rules to any review-fix loop** (Claude Code hook or CI): at most three rounds, then escalate to you; diff-only re-review after the first pass; flag pre-existing issues separately and don't make them blocking.
  4. **Write a risk-tier rule by path, not by author.** For example: docs, notebooks and new feature-flagged code can merge once checks are green. Anything touching data-cleaning code that feeds reported numbers, credentials, CI workflows or `.claude/settings` needs you. An agent's approval never replaces yours, and approval is tied to the commit hash.
  5. If he wants a benchmark: the Validation Bench harness is open (Apache-2.0, Harbor plus containers), and you can add your own reviewer if you whitelist its API host.

- Mia hooks:
  - "I wired a reviewer into my coding agent's loop and woke up to forty commits. Each round it 'fixed' something the previous round introduced. Half the flags were code that was there before the PR." Ask whether a three-round cap plus diff-only re-review would have stopped it, and what you lose by capping.
  - "Is 'use a different vendor as the reviewer' enough?" The frontier cross-provider error correlation of 0.56 says no. But mixing in open-weight judges added independence and still didn't beat the frontier trio on majority accuracy. So what do you actually optimise: independence or accuracy?
  - "For research code the bug that matters doesn't crash: it silently changes a coefficient. What is the 'user contract' for a replication script, and which paths would you put in the always-needs-a-human tier?" Good bridge to the 2026-12-21 logic-bug episode.

## Episode
- Title: The validator is the gate: AI code review you can let merge
- Summary: As agents write most of the code, the reviewer becomes the gate that decides what merges, so it has to be measured, independent and limited by risk tier. We look at how Anthropic tiers approvals and tames review loops, what Greptile's open Validation Bench shows about reviewers grading their own bugs, and why LLM judges from different labs still share blind spots, then turn it into a review setup Lucas can build this week.
