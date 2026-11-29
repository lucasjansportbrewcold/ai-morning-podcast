# Notes 2026-11-29

## News
None (weekend)

## Deep dive: Can a language model write like an economist? Kansoy's one-GPU adversarial writer, and why meaning checks are part of the cost

Main source: Fatih Kansoy (University of Oxford), "Can a Language Model Write Like an Economist?", November 2026 version, full text read (https://fatih.ai/ai_economist.pdf). Replication package: https://github.com/kansoy/ai-economist

- Why this topic, why now:
  - It is Sunday, so AI for research gets the slot. This paper sits right in Lucas's profession: AI-assisted writing in economics, how LLM judges are used for evaluation, and how to check that AI output keeps the meaning. It surfaced on Marginal Revolution on 28 November (https://marginalrevolution.com/marginalrevolution/2026/11/can-a-language-model-write-like-an-economist.html) [secondary].
  - It ties together topics Lucas cares about: LLM-as-judge pitfalls (order bias, length bias, self-recognition), a cheap RL recipe (GRPO with three LoRA adapters on one A100), and a pre-registered content-fidelity audit.
  - The method fits the scale of a single researcher: one rented GPU and $131.10 in API costs. The code and anonymised verdicts are public under MIT.
  - No past deep dive covered it. 2026-10-06 dealt with validating an LLM judge for a reported number, and 2026-11-27 with silicon samples. This one is about writing, authorship attribution and meaning preservation.

- Outline (each point builds on the previous one):
  1. **Prompting does not hide the machine.** Claude Opus 5.5 was given a writing guide, a cliché list and three published example paragraphs. GPT-6.1 Sol, judging blind, still picked the economists' own paragraph in 119 of 120 showings. In a separate trial GPT-6.1 Sol preferred the machine paragraph on quality 64 of 80 times, yet attributed none of them to the authors. So "better written" and "passes as the author" are different axes. The mechanism: GPT-6.1 Sol named three tell-tale shifts. Models replace technical words with plain ones, spell out implicit logical connections, and make sentence lengths more uniform. Example: Megginson and Netter's "renationalized" became "came back into state hands", even though the instruction said to keep technical terms.
  2. **Turn the problem into paired data (paraphrase inversion).** Take real pre-2023 economist paragraphs, have a frontier model paraphrase them while keeping every fact, then train a model to map the paraphrase back to the original. The model learns the style shift from examples instead of from written rules. Automated screens remove pairs where the paraphrase changed numbers or citations, or stayed too close to the original. Testing uses paragraphs from after the model's pre-training cut-off, plus an older cohort screened for verbatim recall, which limits memorisation.
  3. **Stage 1, supervised fine-tuning, gets about halfway.** A 4-bit Gemma 4 31B with LoRA adapters raises outside attribution on 2026 papers from single digits (raw draft) to about 40%.
  4. **Stage 2, adversarial GRPO against a co-trained judge, closes the rest.** A judge adapter on the same base model learns to tell author text from writer revisions. The writer gets the judge's log-odds as reward, with three corrections: a length adjustment, a -10 penalty for changed numbers or out-of-range length, and a KL anchor to the Stage 1 writer. Balancing rules keep the judge and the writer evenly matched, and the run stops when the judge can no longer keep up. The writer is effectively trained to remove whatever cues the judge uses: lexical habits, length, entropy.
  5. **What broke in the pilots is the engineering lesson.** An untrained online judge made things worse. When the writer sampled at a different temperature than the judge was trained on, the judge flipped below chance: it had learned "low entropy = machine". Adversarial training only worked once the judge was already competent and the temperatures matched.
  6. **Passing as the author costs meaning.** Blind content annotators flag more major content changes for the trained writers than for guided Opus. Run 1 fails the pre-specified fidelity rule, and a check of 30 flagged cases found 14 substantive ones, including a reversed sign. The paper's conclusion: meaning verification is a built-in cost of the workflow, not an afterthought.

- Facts and examples with sources:
  - Headline baseline: in a blind comparison of 60 pre-2023 paragraphs against Claude Opus 5.5's guided revisions, each shown in both orders, GPT-6.1 Sol picked the economists' own text in 119 of 120 showings. Opus had a writing guide, a list of clichés to avoid, and three published paragraphs to emulate [primary] (https://fatih.ai/ai_economist.pdf)
  - In a preliminary trial with 40 paragraphs drafted from notes, GPT-6.1 Sol preferred the guided model's prose on perceived quality in 64 of 80 showings, while attributing none to the authors [primary] (https://fatih.ai/ai_economist.pdf)
  - Guided Opus revisions lowered the share of words with three or more syllables from 26.2% (raw GPT drafts) to 24.6%. The authors' originals had 23.7%. GPT-6.1 Sol still chose the original in 119 of 120 showings [primary] (https://fatih.ai/ai_economist.pdf)
  - The three shifts GPT-6.1 Sol named as the gap between guided revisions and published text were: non-technical words in place of technical ones, spelled-out implicit logical connections, and more uniform sentence lengths. Opus replaced "renationalized" (Megginson and Netter 2001) with "came back into state hands" despite an instruction to keep technical terms [primary] (https://fatih.ai/ai_economist.pdf)
  - Corpus: 2,120 economics and finance papers dated 1995-2022, mostly pre-copy-editing working papers: 754 from nber.org and at least 1,128 from other working-paper archives (arXiv, MPRA, EconStor, IZA, central banks, NBER mirrors). Journals are grouped into five families: finance, economic history, surveys, other leading economics, top five. The pre-2023 cut-off is meant to avoid text already influenced by AI [primary] (https://fatih.ai/ai_economist.pdf)
  - Pair construction: filters kept 7,866 candidate paragraphs from 1,900 papers. Claude Haiku 5.5 cleaned these to 6,118 paragraphs of complete prose. GPT-6.1 Sol and Claude Sonnet 5.5 each paraphrased about half. Automated checks excluded 492 cases that changed a number or citation and 201 that stayed too close to the original (similarity above 0.8). That left 5,425 pairs from 1,742 papers, split by paper into 5,267 training pairs (1,692 papers) and 158 validation pairs (50 papers). Each prompt also includes the journal, the section and the last 60 words of the preceding paragraph [primary] (https://fatih.ai/ai_economist.pdf)
  - Test sets: 137 introduction paragraphs from 59 NBER working papers dated January to November 2026, all after Gemma 4's January 2025 pre-training cut-off, plus 54 older records (53 distinct paragraphs, 1999-2022). Total: 191 records, 190 distinct paragraphs, 112 papers. GPT-6.1 Sol wrote all 191 test drafts. The author notes he did not check whether earlier versions of the 2026 papers circulated before 2025 [primary] (https://fatih.ai/ai_economist.pdf)
  - Verbatim recall screen for the older cohort: GPT-6.1 Sol, Claude Opus 5.5 and plain Gemma 4 31B were asked to continue each paragraph from its title and first half. A candidate was excluded if any model matched 10 or more consecutive words or reproduced at least 15% of the distinct 8-grams. The screen flagged 0 of 136 candidates for GPT-6.1 Sol, 4 of 136 for Claude Opus 5.5 and 0 of 136 for Gemma [primary] (https://fatih.ai/ai_economist.pdf)
  - Setup: one NVIDIA A100 (80 GB) on Google Colab, peak memory 53.9 GB in run 2. Instruction-tuned Gemma 4 31B in 4-bit NF4 with three LoRA adapters (rank 16, alpha 32) on a shared base: an active writer, a frozen Stage 1 KL anchor, and an internal judge [primary] (https://fatih.ai/ai_economist.pdf)
  - Training time: Stage 1 SFT took 4 h 39 min (two passes, 660 updates). Judge pre-training took 132 min (308 updates on 1,225 clean pairs). Stage 2 run 1 took 72 steps in 7.1 h and run 2 took 69 steps in 6.5 h. API spending for the whole study was $131.10, with Colab GPU rental on top [primary] (https://fatih.ai/ai_economist.pdf)
  - Stage 2 mechanics: per step, 8 unseen drafts (4 from the corpus pool, 4 from Brookings Papers on Economic Activity) with 4 revisions each at temperature 0.7. The judge's probability is averaged over both presentation orders to remove order bias. Reward is the clipped log-odds, with a -10 penalty for a changed number, a word count outside 0.7-1.4x the draft, or no stopping token. The reward is length-adjusted with a decayed within-group slope on log length. Updates use GRPO without a value model, a KL weight of 0.02, and advantages clipped at ±3 [primary] (https://fatih.ai/ai_economist.pdf)
  - Judge-writer balancing: judge updates are skipped while its running accuracy is at least 0.90 (at most 20 skips in a row). The writer pauses when judge accuracy falls below 0.60 and resumes at 0.65. The run stops after 15 consecutive paused steps. Both main runs ended this way: the last writer update was at step 57 in run 1 and step 54 in run 2 [primary] (https://fatih.ai/ai_economist.pdf)
  - What the judge first keyed on: a "longer paragraph is the author" rule already scored 0.713 on 204 held-out pairs, and a single-word naive Bayes classifier scored 0.824. Corpus economists preferred words like "note", "fact", "indeed" and "whereas". The supervised writer preferred verbs like "examine", "identify" and "assess". The pre-trained judge adapter reached 0.990 on held-out pairs [primary] (https://fatih.ai/ai_economist.pdf)
  - Main results on 2026 papers (share of showings in which the judge took the machine text for the authors'):

    | Version | GPT-6.1 Sol judge | Claude Opus 5.5 judge |
    |---|---|---|
    | Raw GPT draft | 6.9% | 8.4% |
    | Guided Opus | 21.2% | 7.7% |
    | Stage 1 supervised writer | 40.1% | 40.5% |
    | Stage 2 adversarial writer, run 1 | 70.8% (CI 63.3-77.7) | 55.8% (CI 47.7-64.3) |
    | Stage 2 adversarial writer, run 2 | 68.2% (CI 60.3-75.9) | 54.4% (CI 46.3-62.5) |

    The Opus intervals include 50%, i.e. chance [primary] (https://fatih.ai/ai_economist.pdf)
  - Self-recognition: guided Opus passed as the author 21.2% of the time under the GPT judge but only 7.7% under Opus itself. The paper calls this pattern consistent with self-recognition (Panickssery, Bowman and Feng 2024) [primary] (https://fatih.ai/ai_economist.pdf)
  - Pooled over all 191 records and both judges, adversarial training added 21.1 points in run 1 (32.5% to 53.5%, CI 15.4-26.6) and 20.8 points in run 2 (30.4% to 51.2%, CI 15.6-26.0). Most of the gain was already there by step 50 (51.2% and 43.7%). On the 93 non-pilot records the gains were 20.2 and 21.5 points. Mean word count rose only 1.4% and 0.9% [primary] (https://fatih.ai/ai_economist.pdf)
  - Older (1999-2022) cohort: no version passes 50%. The final adversarial writers range from 25.0% to 31.5%. Neither judge credited a raw draft to the authors (0.0%), and guided Opus scored 1.9% and 0.9% [primary] (https://fatih.ai/ai_economist.pdf)
  - Pilot failures:
    - Pilot 1 used an untrained online judge at temperature 1.0. Its accuracy peaked at 0.65 and ended at 0.53, and outside attribution fell by 12.7 points under GPT and 10.8 under Opus.
    - In pilot 2, the writer sampled at temperature 1.0 while the judge had been trained on 0.7 samples. The judge's accuracy collapsed from 0.63 to 0.34 within five steps. A diagnostic run without training scored 0.29-0.46 at T=1.0 versus 0.92-1.00 at T=0.7. The author's reading: the judge had associated lower-entropy prose with machine edits.
    - The matched-temperature restart gained 12.0 points on the 98 pilot records.
    - The author says the pilots did not separate the effect of judge pre-training from the matched temperature [primary] (https://fatih.ai/ai_economist.pdf)
  - Content fidelity (two blind annotators, GPT-6.1 Sol and Claude Opus 5.5):
    - The annotators differ enormously in strictness. GPT flags major changes in 20.9% of the authors' own paragraphs (measured against the draft), Opus in 0.5%. Cohen's kappa between them is only 0.04-0.37, while raw agreement is 76.4-92.1%.
    - Supervised writer, run 1: 28.3% major flags (GPT) and 6.8% (Opus), versus 8.4% and 0.5% for guided Opus.
    - Run 1 adversarial training added +4.2 points of major flags under GPT (CI -3.4 to 12.3). The upper bound exceeds the pre-specified 10-point ceiling, so run 1 fails the fidelity rule. Run 2 shows 0.0 and -2.1 points.
    - Counting every major flag in run 1 as a failure shrinks the gain from 21.1 to 14.1 points (GPT flags) and 19.1 points (Opus flags), both still clearly positive [primary] (https://fatih.ai/ai_economist.pdf)
  - When Opus re-read 30 random flagged revisions, all 30 had real wording differences, and 14 were classified as substantive in a post hoc judgement. In one, "are followed by" became "precipitates". Another reversed the sign of a relation [primary] (https://fatih.ai/ai_economist.pdf)
  - Human reading test: 23 web visitors gave 95 responses on 24 paragraphs; 21 said they hold or are studying for a master's or doctorate. They identified the authors' paragraph 61.8% of the time (21 of 34) against raw drafts, but only 41.0% (25 of 61) against trained writers, a difference of 20.8 points (CI 6.9-35.1). The author calls the sample small and self-selected and does not claim to distinguish the two trained writers [primary] (https://fatih.ai/ai_economist.pdf)
  - Limits the paper itself states:
    - All test drafts came from GPT-6.1 Sol, so part of the gain may be undoing GPT's rewriting habits. Drafts from a third model family would test this.
    - The task revises a machine paraphrase of a finished paragraph under instructions to preserve content. It is not drafting from notes.
    - The design cannot separate absorbing tacit conventions from matching surface distributions.
    - The outside judges ran at low reasoning effort, and a third judge family would help.
    - Both runs stopped because the 31B judge could not recover, and a larger judge is a natural next step [primary] (https://fatih.ai/ai_economist.pdf)
  - Release status: the original corpus paragraphs cannot be shared because they come from other researchers' papers. The prompts, the training, judging and content-check code, and the anonymised verdicts are public. The repo's `run_all.py` reproduces the tables and figures without a GPU and checks the headline numbers. Retraining needs one 80 GB GPU plus OpenAI and Anthropic API keys. Licence: MIT [primary] (https://github.com/kansoy/ai-economist)
  - Disclosure: the paper says language models were used under the author's direction to draft and edit its own text and to check its numbers and citations [primary] (https://fatih.ai/ai_economist.pdf)
  - The method builds on Bou et al. (2026), "Reinforced Adversarial Learning": a co-trained LLM judge scores outputs against reference answers, so reference samples are the only reward. With capable enough judges it matches RLVR on verifiable tasks. Human scientists and an LLM ensemble found its scientific abstracts harder to tell apart from real ones than frontier baselines [primary] (https://arxiv.org/abs/2610.38851). Kansoy says the original used a 32B writer and a 235B judge on a cluster, which he scaled down to one 4-bit 31B base on one GPU [primary] (https://fatih.ai/ai_economist.pdf)
  - Context, economics journals: in a 28 September 2026 post, Paul Goldsmith-Pinkham lists AI disclosure rules:
    - Journal of Econometrics: a statement before the references.
    - AEA: a brief description at submission.
    - Journal of Labor Economics: an acknowledgment footnote for LLM writing or substantial rewriting.
    - Of the top 50 RePEc journals, 34 had only publisher-level policies and 4 had no public requirement he could find.
    - He puts AI writing at roughly 25-50% of working papers as of summer 2026, based on an earlier post of his [primary] (https://paulgp.substack.com/p/ai-in-journals-conferences-and-submissions)
  - Context, policy effect: He and Bu analysed 5,114 journals and more than 5.2 million papers. About 70% of journals have AI policies, mostly disclosure rules, and AI writing rose with no significant difference between journals with and without a policy. Of 75k papers published since 2023, only 76 (about 0.1%) explicitly disclosed AI use [primary] (https://arxiv.org/abs/2512.06705)
  - Dutch context: NWO's updated generative-AI guideline bans "hidden prompts" in grant applications (covert instructions aimed at AI reviewers, for example white text on white). Tests showed that chatbots rated papers with such prompts more favourably. Reviewers may not use generative AI and must certify this, but NWO says "it cannot be ruled out that an external reviewer may still use an AI tool". NWO uses no AI-detection software, which it considers unreliable (Erasmus Magazine, 20 March 2026) [secondary] (https://www.erasmusmagazine.nl/en/?p=196845)

- Skeptic angle / open questions:
  - The objective is "fool an authorship judge", which is not the same as "write better economics". The paper shows quality and attribution come apart (64 of 80 quality wins, 0 attributions). Optimising attribution can also reward meaning drift, as run 1's fidelity failure shows.
  - The judges disagree a lot: GPT judges see bigger gains than Opus does, Opus's intervals include chance, and the content annotators' kappa is as low as 0.04. Any result that depends on one LLM judge family is fragile. This is the same lesson as the 2026-10-06 episode on judge validation, now with numbers.
  - With all drafts from GPT-6.1 Sol, GPT may simply be best at spotting its own residue. The gain may partly be "un-GPT-ing", not "becoming an economist".
  - Read it as dual-use: the same recipe makes AI-written text harder to detect, which goes with NWO's refusal to rely on detectors and with the near-zero disclosure rate in He and Bu. The practical answer is process controls (disclosure, meaning checks), not detection.
  - To watch: drafting from notes instead of revising a paraphrase, a third judge family, a larger internal judge, and non-English writing such as Dutch policy prose.

- Practical takeaway Lucas could apply this week:
  1. **Add a meaning-preservation gate to any AI-editing workflow, e.g. a Claude skill plus a hook.**
     - The cheapest check is deterministic, exactly as in the paper: compare the multiset of numbers and the set of citations between input and output, and reject any edit that changes them.
     - Add a length band (0.7-1.4x).
     - Then run a claim-level diff for added or dropped claims, changed hedges, wrong entities and sign flips, with two annotators from different model families. Treat disagreement as "human looks". Don't average it away.
  2. **Run a naive-Bayes style audit on his own writing.** Take his pre-2023 paragraphs and AI-edited versions and train a single-word classifier. The top-weighted words are his personal "examine/identify/assess" list. Put them into an editing prompt as words to keep or avoid.
  3. **If he uses an LLM judge for any A/B writing comparison:** show both orders, correct for length, and use a judge from a different family than the writer (the paper's 21.2% vs 7.7% gap is the self-recognition warning).
  4. **Clone the repo and run `python3 run_all.py`** (no GPU needed) to see how the paper-clustered bootstrap and the pre-specified pass/fail rules are coded. It is a reusable template for evaluating his own AI tools with rules fixed in advance.

- Mia hooks:
  - "I gave Claude my whole style guide and it still wrote 'came back into state hands'. Why do written rules lose to 5,000 examples, and is that a skill-design lesson too? Show, don't list?"
  - "The judge collapsed to below chance just because the writer sampled at 1.0 instead of 0.7. That's a judge learning entropy instead of style. Have you ever had an eval quietly measuring temperature, or length, instead of the thing you care about?"
  - "If the best way to pass as an economist also flips the sign of a relation one time in a dozen, who's the user here? Would you rather have a writer that sounds like you, or one that's provably faithful but sounds like a model?"

## Episode
- Title: Writing like an economist: one GPU, a co-trained judge, a meaning check
- Summary: An Oxford economist fine-tuned an open 31B Gemma model on one rented GPU so its revisions pass as economists' own prose far more often than a frontier model with a style guide, using adversarial GRPO against a judge trained alongside it. The catch is that the better it sounds like the author, the more often it changes what the author meant. That makes a meaning check the key part of any AI-editing workflow.
