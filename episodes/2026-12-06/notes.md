# Notes 2026-12-06

## News
None (weekend)

## Deep dive: What would Jeeves do? An RCT on how AI advice changes what households do with their inflation expectations

Main source: Yuriy Gorodnichenko and Philipp Heil, "What Would Jeeves Do? Inflation Expectations, AI Advice, and Household Spending", NBER Working Paper 36084, November 2026 (also CEPR DP22212). Full text read from the author's copy, dated 22 November 2026.
- NBER page: https://www.nber.org/papers/w36084
- Full text PDF: https://philippheil.github.io/WhatWouldJeevesDo_GH.pdf

### Why this topic, why now
- It is new this week (it arrived in the NBER feed), and it sits right where Lucas works: an economics RCT on household expectations in which an LLM is both the treatment and the measuring instrument. The LLM gives the advice, and LLMs code more than 86,000 sentences of transcripts.
- It changes the question from "does AI make people more productive" to "does the AI's default advice change macro transmission". The authors argue that the design choices of AI providers (system prompts, safety guidelines, default framings) "may come to shape the aggregate response of spending to inflation news" [primary] (https://philippheil.github.io/WhatWouldJeevesDo_GH.pdf).
- There is a Dutch hook from the same fortnight. On 23 November 2026 the AFM published an occasional paper on generative AI and consumers' financial choices. It reports that about one in seven Dutch people used GenAI for help with money matters in the past year, and it warns that models tend to agree with users [primary] (https://www.afm.nl/nl-nl/sector/actueel/2026/nov/pb-gen-ai-keuzes-consumenten).
- It is not in the past deep-dive list. The closest earlier topics were silicon samples (27 Nov) and "better forecasts, thinner prices" (18 Nov). This paper studies AI as an advisor to real people, not as a simulated respondent.

### Outline (each point builds on the previous one)

1. **The puzzle: beliefs move, actions barely do.** In standard models, decisions respond strongly to expected inflation. Measured pass-through is much weaker. Firms raise prices by about 25 basis points per 1 percentage point of higher expected inflation, far below one-for-one, and forward guidance has much smaller effects than full-information rational expectations predict [primary] (https://philippheil.github.io/WhatWouldJeevesDo_GH.pdf). The authors' hypothesis: households do not know *what to do* with a belief. Knowing inflation will be higher does not tell you whether to buy the car now, pay down the mortgage or move savings. So guidance, not information, may be the missing link.
   - Mechanism to explain: the paper needs two independent sources of random variation, one that moves beliefs (an information treatment) and one that moves guidance (an AI conversation). That is why it uses a 2×2 design.

2. **The design: a 2×2 RCT with an open-ended chatbot as the treatment.**
   - About 4,000 US residents were recruited on Prolific. The main survey ran on 7 July 2026. After pre-registered exclusions (bot and typing-speed filter, speeders and others), 3,870 respondents remain. Median completion time was 23.9 minutes [primary] (https://philippheil.github.io/WhatWouldJeevesDo_GH.pdf).
   - Arms: T1 control (N=727); T2 information only, "the CPI increased by 4.2 percent over the last 12 months" (N=730); T3 AI conversation only, up to 5 minutes (N=1,207); T4 information then AI (N=1,206). The AI arms are oversampled to get more transcripts [primary] (same URL).
   - The chatbot ran on GPT-5.4 Mini through the OpenAI API at low temperature, with a custom system prompt. It received the respondent's age, gender, education, income, employment and non-durable spending. Its instructions were to frame guidance neutrally, present both sides, give no investment advice, and close with a "Your next step" block. The input box was pre-filled with "I would like to understand what higher inflation implies for my household spending", and about 60% sent it unchanged. Pasting was disabled so respondents could not use an outside AI. The top 20% by engagement and topical fit, scored by an LLM, got a $1 bonus [primary] (same URL).
   - Follow-up about a month later (6–31 August 2026): 3,074 respondents (79.4%), with attrition not different across arms. The follow-up measures realized spending [primary] (same URL).
   - Pre-registered at the AEA RCT Registry, AEARCTR-0019094 [primary] (https://www.nber.org/papers/w36084).
   - Mechanism: the chatbot is not scripted, so the *direction* of advice is not assigned by the researchers. Point 4 explains how the authors argue it is quasi-random anyway.

3. **What people ask, and what the AI says.**
   - Before treatment, 57% consult AI assistants about the macroeconomy at least monthly and 21% weekly or more. That is comparable to TV, radio and print, and more often than government statistics or financial advisors. Trust is highest for "understanding a general concept" (69% trust it quite a lot or fully) and lowest for investment decisions (19%) [primary] (https://philippheil.github.io/WhatWouldJeevesDo_GH.pdf).
   - In the chat, people ask about their own wallet, not the macroeconomy: 79% ask about their own financial decisions, against 28% about the inflation outlook and 18% about how inflation works [primary] (same URL).
   - The advice is cautious. 89% of respondents are told to budget or prioritise essentials, 61% to cut back, 39% to delay a purchase, and 22% to buy ahead of price increases. Advice to spend more for other reasons reaches only 4%. Net advice score: mean −2.2, median −2. 72% of conversations contain more spend-less than spend-more advice, against 2% the other way [primary] (same URL).
   - The advice gets more cautious as the conversation continues. The first reply nets 0.74 more spend-less actions; by the end the net is 2.2. Sharing personal context (income, spending) tilts the advice further toward cutting: about 2.5 net spend-less recommendations against about 1.75 for those who share none [primary] (same URL).
   - Respondents rate the chat 6.8 out of 10 for helpfulness, and 80% say they learned something [primary] (same URL).

4. **The headline result: same belief shift, opposite behaviour.**
   - First stage: the CPI statistic moves expectations strongly (average effect +0.72 pp for T2). The chat alone barely moves the mean (−0.07 pp, not significant); its slope coefficient is about half that of the information arm [primary] (https://philippheil.github.io/WhatWouldJeevesDo_GH.pdf).
   - Estimator: 2SLS that instruments the posterior forecast with the treatment arms and their interactions with the prior. The pooled first-stage F is about 90. Pooled pass-through: 1 pp higher expected inflation raises planned durable spending by 0.191 log points and lowers the risky share of a hypothetical $10,000 windfall by 3.8 percentage points [primary] (same URL).
   - By arm, in log points of planned durable spending per 1 pp of expected inflation: T1+T2 (no AI) 0.212; T1+T4 (information plus AI) −0.023, with the difference significant (p=0.038). Within T4, respondents whose advice score is −2 or lower show −0.194; the rest show +0.388 (difference p=0.001) [primary] (same URL).
   - Why this is not just "the AI moved beliefs less": 2SLS scales each spending response by how much beliefs moved, so differences in first-stage strength are netted out. A robustness check uses only the information treatment as the instrument, with an AI-conversation dummy in both stages, and still gives −0.163 against +0.299, with the difference significant [primary] (same URL).
   - Realized spending a month later (noisier): among those with strong cut-back advice, higher expected inflation does not raise realized spending; among the rest it does, and the difference is significant [primary] (same URL).
   - Is the advice direction quasi-random? A Shapley decomposition shows the demographics passed to the chatbot explain about 2% of the variance in the whole-conversation advice score, and the respondent's own requests explain about 32%. Two-thirds is unexplained. The advice does not differ between T3 and T4 or by prior inflation expectation [primary] (same URL).

5. **Ruling out the usual suspects, and "follow, don't learn".**
   - The treatments barely move narratives about the causes of inflation; the main exception is a small drop in "government mismanagement" in T3. They do not improve comprehension; T4 actually *lowers* the financial-literacy score by 0.106 on a 0–3 scale. They do not move the self-reported inaction threshold (median 4 pp, mean 6 pp). They move cognitive uncertainty only modestly [primary] (https://philippheil.github.io/WhatWouldJeevesDo_GH.pdf).
   - In a hypothetical ±2 pp inflation shock asked after treatment, AI-treated respondents do *not* cut more than others. The authors read this as "respondents follow AI advice but do not necessarily learn from it" [primary] (same URL).
   - Their conclusion is a distinct friction: "households may know what will happen without knowing what to do about it." The pass-through from beliefs to action is not a fixed parameter but depends on the advice received [primary] (same URL).
   - Policy implication in the authors' words: belt-tightening advice from AI "can create a headwind for policymakers who seek to stimulate spending by raising inflation expectations" [primary] (same URL).

6. **The model is the policy: system prompts and model choice move the advice more than anything else.**
   - Prefilled question sent 100 times per condition without a respondent profile. GPT-5.4 Mini *without* the authors' system prompt advises reducing spending in 87% of answers; *with* it, 46%. That is a 41 percentage point swing from the prompt alone [primary] (https://philippheil.github.io/WhatWouldJeevesDo_GH.pdf).
   - Six models under a common prompt: gpt-6-luna advises reducing spending in 75% of answers, GPT-5.4 Mini 48%, Claude Opus 5.5 20%, gpt-6.1-sol 9%, Claude Haiku 5.5 and Sonnet 5.5 6%. The three Claude models more often advise *increasing* spending (28–47% of answers). gpt-6.1-sol gives no directional advice in 85% of answers. The authors note the split "does not follow provider lines" [primary] (same URL).
   - The survey's chatbot is therefore in the middle of the range, so the headline effect is specific to one model and one prompt [primary] (same URL).

### The measurement layer (directly reusable for Lucas)
- The authors built the transcript coding with an LLM pipeline. A research assistant read a random subset and drafted a codebook; the authors reviewed it; then every sentence got a function code, and every recommendation got one or two of 16 actions plus a spending domain. In total that is 86,742 sentences from 2,435 conversations, coded by gpt-6.1-sol at low reasoning effort, with replies that violated the codebook re-coded up to three times [primary] (https://philippheil.github.io/WhatWouldJeevesDo_GH.pdf).
- Validation layers: 88% agreement with human coding on message topics; 86% sentence-level agreement on function; an independent second model (gpt-6-luna) agrees on the net advice direction in 91.3% of conversations, with an advice-score correlation of 0.89; and 20 re-runs with gpt-6-luna give mean scores between −2.15 and −2.11, against −2.23 for Sol [primary] (same URL).
- The averaged 20-run score puts 89% of respondents on the same side of the −2 cutoff, and the main table barely changes when re-estimated with it. In other words, the authors check that their *regression result* is robust to LLM coding noise, not just that the codes agree [primary] (same URL).
- Bot defence for online panels: a typing-speed filter (text arriving faster than 10 characters per second) flagged 0.7% of the raw sample, and pasting was disabled in the chat [primary] (same URL).

### Dutch angle
- AFM press release, 23 November 2026: about one in seven Dutch people used GenAI for help with financial matters in the past year. Whether the effect is good or bad depends on model quality, the user, and their interaction. GenAI "tends to agree with the user", which can reinforce wrong beliefs and reduce attention to alternatives. AFM advises explicitly asking for alternatives, counterarguments and risks, and consulting a professional for big decisions [primary] (https://www.afm.nl/nl-nl/sector/actueel/2026/nov/pb-gen-ai-keuzes-consumenten).
- Underlying occasional paper, "Generatieve AI en de financiële keuzes van consumenten" (https://www.afm.nl/~/profmedia/files/publicaties/2026/occasional-paper-generatieve-ai-keuzes-consumenten.pdf).
- Reported details from the AFM Consumentenmonitor 2026 (March 2026, 1,042 adults): 14% had used GenAI for financial matters and 19% were considering it; 23% among 18–34-year-olds against 5% among those over 65; about three in ten users asked for advice on a decision; 66% said it helped them decide, which the researchers note does not mean the decision was better; 4% let GenAI carry out a transaction [secondary] (https://www.banken.nl/nieuws/27647/een-op-de-zeven-nederlanders-vraagt-generatieve-ai-om-hulp-bij-geldzaken).
- The same report cites AI provider Saturn, which found financial questions answered incompletely or incorrectly in 57% of cases on average when judged against professional-advice standards [secondary] (same banken.nl URL).
- Contrast to note: the AFM worries about chatbots *agreeing* with users, while Gorodnichenko–Heil find a consistent *direction* (cut back) that depends on the model and prompt more than on the user's stated plans. Stated plans explain only about 6% of the advice-score variance [primary] (https://philippheil.github.io/WhatWouldJeevesDo_GH.pdf).

### Skeptic angle / open questions
- External validity of the sample: Prolific US respondents in July 2026, with headline inflation at 4.2% and a Gulf war disrupting oil shipments through Hormuz. The authors themselves call this an unusually uncertain environment and say it may make households more sensitive to inflation [primary] (https://philippheil.github.io/WhatWouldJeevesDo_GH.pdf).
- The 0.19 log-point durable pass-through is large. The authors explain it mostly through the extensive margin (whether to plan a purchase at all), since the outcome is log(1 + spending) [primary] (same URL).
- The headline comparison uses planned spending. Realized spending covers only July and loses about 21% of respondents to attrition, so it is less precise [primary] (same URL).
- One model, one prompt, a five-minute chat. Section 5 shows that other models would give very different advice, so the *sign* of the aggregate effect depends on which assistant households use.
- Experimenter demand: respondents may report plans that match advice they just heard. The month-later realized spending is the authors' answer to this, and it is noisy.
- The T1-versus-T3 comparison has a weak first stage (F about 3 to 15), so AI-only estimates should not be leaned on [primary] (same URL).
- The literacy result cuts against "AI as tutor": T4 lowers literacy scores. That fits the "follow, don't learn" reading but is a single short survey item set.
- What to watch: replication in the euro area (ECB Consumer Expectations Survey style), and whether central banks start publishing "what this means for you" guidance, since that is the authors' policy implication.

### Practical takeaway Lucas could apply this week
1. **Build an "advice-direction probe" for Dutch money questions.** Take five realistic prompts, for example "Wat betekent hogere inflatie voor mijn huishouden?" and "Moet ik mijn hypotheekrente nu vastzetten?". Send each 100 times to three or four models, with and without a system prompt. Code each answer as spend-less, spend-more or no direction with a small codebook, using a second model family as the coder. The paper's 41-point prompt effect and the 6% to 75% spread across models suggest the differences will be large. This is a one-afternoon script, and it doubles as a research note and as a possible service for Dutch fintechs and advisors who need to show the AFM that their assistant does not steer users.
2. **Copy the paper's validation stack for your own text-as-data work.** The stack: a human-drafted codebook, sentence-level codes, a human subset for agreement, a second model family as an independent coder, 20 re-runs to measure run-to-run variance, and then re-estimating the *final regression* with averaged codes. The last step is the one most people skip.
3. **For your own agents: measure the direction of advice, not just correctness.** If an agent ever makes recommendations (budgets, prioritisation, which data to drop), log a directional label per recommendation and check it against the system prompt as you change it. The prompt is a policy lever.

### Mia hooks
- "I ran the Jeeves question through my own setup: Claude told me to buy the washing machine now, the other model told me to cut back. Same question. Which one is 'neutral advice', and who decides that?" This builds on the paper's finding that Claude models more often advise spending more.
- "They coded 86,000 sentences with an LLM and then re-ran the coder 20 times. I've never re-estimated my regression with averaged codes. Is that now table stakes for a referee?"
- A sharp question for Lucas: "If the pass-through of inflation expectations depends on which chatbot people use, should DNB care about default system prompts the way it cares about bank lending standards?"

## Episode
- Title: Ask Jeeves about inflation: how AI advice flips household spending
- Summary: An NBER RCT with 3,870 Americans finds that a short chat with an AI assistant turns the usual "expect higher inflation, buy the car now" response into belt-tightening, without changing what people understand or believe about inflation. The authors argue that system prompts and model choice could shape how inflation expectations pass into spending; the episode covers their LLM-coded transcript pipeline, the AFM's new Dutch findings, and an advice-direction probe Lucas can build this week.
