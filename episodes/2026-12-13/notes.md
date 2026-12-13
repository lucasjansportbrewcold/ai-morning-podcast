# Notes 2026-12-13

## News
None (weekend)

## Deep dive: Shared roots, national divides. An agent-built map of who supplies the AI labs' training data, and what it says about systemic risk
Main source: Haolang Zhao, Yunbo Long and Alexandra Brintrup (University of Cambridge; Brintrup also at The Alan Turing Institute), "Shared roots, national divides: Mapping the commercial data supply network for large language models", arXiv:2612.15301v1, submitted 9 December 2026. Full text read (73 pages). PDF: https://arxiv.org/pdf/2612.15301v1 · HTML: https://arxiv.org/html/2612.15301v1

- Why this topic, why now:
  - It is economics of AI in the most literal sense: market structure, supplier concentration and the systemic risk that follows. The method comes straight from production-network economics (Acemoglu et al. 2012 is the backbone of the key metric), so it is on Lucas's home turf.
  - It is also a worked example of AI as a research tool. The whole dataset was built by a deep-research agent, extracted by one model family, checked by another, and calibrated against two human experts with a stratified design. That is a validation template Lucas can copy for his own text-as-data work.
  - It came out this week (The Decoder covered it on 12 December) and is not in the deep-dive history. Related past episodes looked at the AI buildout's capital stack (2026-11-22) and agent data pipelines, but never at data and labour supply as a network.

- Outline:
  1. **The blind spot: there is no registry for AI data supply.**
     - Economists map production networks from VAT records, credit-bureau data or regulatory filings. Diem et al. (2022) used Hungary's complete VAT records and found that for about 0.035% of firms, a single default would put about 23% of national output at risk. Nothing comparable exists for who sells data and annotation labour to LLM developers.
     - The authors' scoping review (341 works out of 2,231 unique records) found 90 empirical studies of data supply. 40 name firms, 11 study inter-firm relations, and none quantifies a firm-level network.
     - Mechanism: transparency indices score developers lowest on training data and data labour, and the interview and ethnography literature anonymises firms. So the relations cannot be pieced together into a network.
  2. **Building the network with an agent: two-sided retrieval, extraction, entity resolution.**
     - The search starts from 149 seeds (71 developers, 78 data/annotation companies), with two fixed prompts. Developer-side runs trace upstream (pre-training data, labelled/generated data, in-house). Supplier-side runs trace clients downstream and subcontractors upstream.
     - Why two sides: a single buyer's records never show a supplier's full client list. Shared suppliers only become visible when you search from the supplier end.
     - The agent is VeriTrace. It keeps a "cognitive graph" of resolved and unresolved concepts, turns the unresolved ones into checkable expectations, and lets the gap between expectation and evidence pick the next search.
     - Evidence is stored as verbatim quotes with URLs, and the reports may only cite stored evidence.
     - Then DeepSeek-V4-Pro extracts typed relations. Teams, models and datasets are attributed to their parent companies ("Scale AI annotates for GPT-4" becomes Scale AI → OpenAI). LLM in-context clustering merges name variants, and only priced edges are kept (market, equity-linked, in-house); open and grant-funded supply is dropped.
  3. **Validating without ground truth: a cross-family judge plus a stratified expert check.**
     - A Qwen judge from a different model family re-fetches the original cited pages, not the report's paraphrase, and checks every claim.
     - Two PhD experts then blind-review 50 units from each of four strata (supported or not, existence or field) and reweight to population shares.
     - Mechanism: proportional sampling would give almost no "rejected" cases, so you could not tell whether the judge is too strict or too lax. Stratifying lets you estimate both error directions separately.
     - Result: the experts rarely overturned a "supported" verdict but often accepted what the judge rejected. So the judge is conservative, and the support rates are lower bounds.
     - Recall is explicitly not reported, because no complete inventory exists.
  4. **Network structure: five roles, a heavy tail, and two return flows.**
     - The 1,386 nodes are classified by what they buy and supply into five roles: upstream suppliers, vendors of data work, model developers, downstream recipients, and model users who feed data back.
     - The network is heavy-tailed but formally not scale-free (lognormal and truncated power law beat the pure power law). That is why the authors refuse to import standard "scale-free hubs" conclusions and test everything against null models instead.
     - Two return flows run against the main direction. Developers supply models back to annotation vendors, for pre-annotation and synthetic data. Corporate users such as Allianz feed data back to developers.
  5. **Shared suppliers among competitors: more overlap than chance, and what a shock does.**
     - A developer index combines purchasing breadth with downstream model reach.
     - A supplier overlap score, adapted from Acemoglu et al.'s (2012) second-order interconnectedness term, weights each pair of developers sharing a supplier by how important both are.
     - Two null models keep partner counts fixed and ask whether popularity alone explains the sharing. It doesn't.
     - Then two shock types. A disruption (bankruptcy, acquisition, sanctions, strike) is partly buffered by multi-sourcing. Contamination (poisoning or drifting annotation practice) is not buffered at all and travels downstream through model reuse.
     - The core insight is Toyota-2011 in reverse. There, shared dependence hid in tier 3. Here it is already visible in tier 1.
  6. **National divides and what regulators can do.**
     - Community detection without any geographic input recovers national blocks: the largest is US-centred, the second Chinese, and the third Korean.
     - US developers buy from independent firms with labour spread across many countries. Chinese developers keep more in-house or equity-linked, with domestic labour and star-shaped communities around a single developer (Baidu).
     - Cross-border ties are few and asymmetric. The US sends model access to China; China sends data and annotation to the US. That is the "weaponised interdependence" set-up (Farrell and Newman 2019).
     - Policy idea: a G-SIB-style list of "systemically important data suppliers" using the overlap score, plus supply-chain due-diligence-style tracing through subcontracting tiers.

- Facts and examples with sources:
  - **Scale of the agent run:**
    - Retrieval ran in June 2026: 149 runs (120 in English, 29 in Chinese), each capped at 20 rounds. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Planning and report writing used qwen3.5-plus; page reading used qwen3.5-flash, via Alibaba Cloud DashScope; Serper returned 10 results per query. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - The agent issued 11,823 searches, received 115,399 results including duplicates, read 13,761 pages in depth, stored 34,736 evidence records with source quotations, and produced 149 cited reports. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **Pipeline numbers:**
    - 5,918 raw extracted relations were reduced to 1,386 nodes and 1,950 typed commercial supply edges. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Hand-checking all 415 multi-member entity clusters found 3 wrong merges, a merge precision of 99.3%. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Entity deduplication used deepseek-v4-flash at temperature 0 over 14,670 calls. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Parent assignments were supported in 83.5% of cases (1,186 of 1,420). In a blind human check of 100 assertions, none of the 75 passed assertions was overturned, and the human endorsed 22 of the 25 rejections the verifier had made because it demanded verbatim name matches. So 83.5% is a lower bound. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **Quality evaluation:**
    - Existence support rate 0.900; field grounding rate 0.794; field contradiction rate 0.059; existence contradiction rate 0.001 (means of three judge runs). [primary] (https://arxiv.org/pdf/2612.15301v1)
    - 92.4% of the 1,950 edges have at least one underlying relation supported by its cited sources. Under-sourced edges were kept, because dropping them would preferentially delete poorly documented relations. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Expert calibration on 200 units, 50 per stratum. Agreement between the two experts (Gwet's AC1) was 0.923 on existence and 0.742 on fields. Mean agreement between Qwen's own runs was 0.932 and 0.887, so the judge agreed with itself more than the experts agreed with each other. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Only one edge was removed after review, because its sources explicitly denied a commercial agreement: The Atlantic supplying data to Cohere. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **Evidence base:**
    - 7,085 distinct pages across 2,308 hostnames. The top 10 hostnames account for only 17.2% of citations. Company websites supply 38.5% of citations and news 24.3%. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - The most cited hostnames are linkedin.com (1,492 citations), arxiv.org (1,255) and huggingface.co (983). [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **Structure:**
    - Role counts: 538 upstream suppliers, 80 vendors of data work, 61 model developers, 673 downstream recipients, and 34 model users that supply data or labour back. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Model developers have 384 direct relations with upstream suppliers, 215 of them for data. Example: the Associated Press licensed part of its text archive to OpenAI. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - 1,229 nodes (89%) sit in one weakly connected component.
      - Among buyers with at least five direct suppliers, the median is 8 direct suppliers, rising to 46 when you trace two tiers.
      - Microsoft has the most direct suppliers (39) and reaches 181 within two hops.
      [primary] (https://arxiv.org/pdf/2612.15301v1)
    - 469 relations (24.1%) involve at least one unnamed counterparty. They are kept as anonymous nodes. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - The top 5% of nodes by degree hold 43.1% of total degree. In the distribution tests, the power law beats the exponential (R = 32.26, p = 0.026), but the lognormal (R = −9.48, p = 0.005) and truncated power law (R = −16.26, p < 0.001) both beat the power law. Heavy-tailed, not scale-free. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **Who matters:**
    - Developer index: OpenAI 1.00, Anthropic 0.81, Meta 0.78, Google 0.70, NVIDIA 0.41, Microsoft and Alibaba 0.28 each, Baidu 0.25, Cohere 0.21, ByteDance 0.20. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Supplier overlap score (normalised): Scale AI 1.00, Mercor 0.88, Appen 0.76, Turing 0.75, Surge AI 0.73, TELUS International 0.66. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Of the top 15 developers, Scale AI serves 7 and Appen 8. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Mistral AI ranks 14th and Silo AI 11th among the top 15 developers. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **Excess sharing:**
    - Observed network-wide overlap Ω = 91.2.
      - Null model A (degree propensity, 2,000 randomisations): 70.0 ± 7.0, z = 3.03, p < 0.01.
      - Null model B (degree-preserving swaps): 59.3 ± 6.3, z = 5.05. None of 1,000 randomisations reached the observed value.
      [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Size-matching does not explain it either. Of the 78 buyers of the ten highest-overlap suppliers, 59 (76%) have a developer index below 0.05. Of the 214 suppliers the top 15 developers use, 155 (72%) serve only one or two buyers. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Pairwise overlap: OpenAI shares 18 suppliers with Google and 16 with Microsoft. The largest Chinese pair is Alibaba–Baidu with 8. Of the 40 US–China developer pairs, 16 share no supplier at all. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **Shock simulations:**
    - The top 15 developers have 327 data and labour purchasing links.
      - Removing the 20 highest-overlap suppliers cuts 29.4% of these links and hits 13 of the 15 developers.
      - Removing 40 cuts 44.6%, against 6.0% for 40 random suppliers drawn from the whole network and 18.7% for 40 drawn at random from the panel's own suppliers.
      [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Contamination upper bound. Scale AI directly serves 21 buyers, and model-supply links reach 104 more organisations: 125 in total, or 14.7% of the 848 organisations that receive supplies. That is 8.8 times the mean supplier, which reaches 2.4 direct buyers plus 11.9 indirect, 14.3 in total. The top 25 suppliers combined reach 275 organisations (32.4%). [primary] (https://arxiv.org/pdf/2612.15301v1)
    - The authors stress that this is an upper bound on potential reach. Whether a defect actually propagates depends on filtering at each step, which the data cannot show. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **Real-world precedent:** After Meta's 2025 investment in Scale AI, Reuters reported that Google planned to move its business elsewhere, and OpenAI said it had already been scaling back. The paper also cites reports that Microsoft and xAI moved to reduce or end their business with Scale. [primary: as cited in the paper] (https://arxiv.org/pdf/2612.15301v1)
  - **Poisoning background cited by the authors:**
    - As few as a hundred poison examples in instruction tuning can make a trigger phrase degrade outputs across hundreds of unseen tasks (Wan et al. 2023).
    - In a medical setting, replacing 0.001% of training tokens made a model more likely to propagate errors while it still passed standard benchmarks (Alber et al. 2025).
    [primary: as cited in the paper] (https://arxiv.org/pdf/2612.15301v1)
  - **Communities:**
    - The Leiden algorithm with directed modularity finds 33 communities, 16 of them with at least 30 members, Q = 0.751. Across 300 degree-preserving rewirings, mean Q was 0.642 (sd 0.004), and none reached the observed value. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - The largest community has 127 members (66 US), centred on OpenAI, Google, Meta and Microsoft. The second has 124 (75 China), centred on Alibaba, ByteDance and domestic suppliers. The third is a Korean community of 85 members (51 Korea), around Crowdworks, Samsung, Naver and SK Telecom. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Europe: 108 named European-headquartered organisations. Only 23 are in the European community centred on Silo AI, RWS and Aleph Alpha; 69 sit in communities where the US has the most members. Examples: Axel Springer supplies data to OpenAI, and Mistral AI supplies models to Microsoft. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **US–China channels:**
    - Of 616 links between named US or Chinese organisations, 583 (94.6%) stay within one country: 393 US-domestic and 190 Chinese-domestic. 33 cross the border, 17 US→China and 16 China→US. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - US→China: 9 of the 17 links give model access from six developers (OpenAI, Anthropic, Google, Microsoft, NVIDIA, Reka). Data links include LeetCode→DeepSeek and Disney→MiniMax. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - China→US: 13 of the 16 links carry data or annotation, from firms such as DataoceanAI, Magic Data and DataTang, to Microsoft, Google, Amazon, Meta and NVIDIA. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **Sourcing style:**
    - The median independent-sourcing share is 91% for 16 US developers and 75% for 9 mainland Chinese developers. Anthropic sits at 76%, lower than other US leaders (each above 90%). [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Median number of distinct upstream work countries: 18.5 for the US developers versus 3 for the Chinese ones. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - Chinese buyers' records name 71 work locations, of which 68 are China. US buyers' records name 50 countries; India is mentioned 49 times, more than the US itself (39), and Kenya 36 times. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **Robustness:** randomly deleting 10–20% of edges, or reversing their direction, in 500 replicates per level.
    - The degree-preserving z score stays significant in 1,495 of 1,500 deletion replicates and in all 1,500 reversal replicates.
    - The targeted-versus-random removal ratio never drops below 5.6 under deletion.
    - Under reversal, Scale AI's reach ratio falls from 8.8 to about 3.2. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **Stated limitations:**
    - Public sources rarely give transaction values, purchase shares or switching costs. The authors can therefore say who is exposed, but not how long delays would last or how large losses would be. [primary] (https://arxiv.org/pdf/2612.15301v1)
    - The map is a June 2026 snapshot covering priced relations only. Scraped data, open weights and interaction data are excluded by design. [primary] (https://arxiv.org/pdf/2612.15301v1)
  - **How the press framed it:**
    - The Decoder framed Scale AI and Mercor as the "largest single points of failure" and said shared data may help explain why models are becoming more similar. [secondary] (https://the-decoder.com/openai-google-and-anthropic-rely-on-the-same-small-group-of-data-suppliers-study-finds/)
    - The paper itself is more careful. It ranks suppliers by an overlap score, and it speaks of the same batch possibly giving several developers' models "similar blind spots and biases". It does not test whether models are actually converging.
  - **EU angle:**
    - The Commission's mandatory template for general-purpose AI providers to summarise their training data was presented on 24 July 2025. The summary must "list main data collections and explain other sources used". The GPAI rules apply from 2 August 2025. [primary] (https://digital-strategy.ec.europa.eu/en/news/commission-presents-template-general-purpose-ai-model-providers-summarise-data-used-train-their)
    - The Commission's FAQ states that using the template is mandatory under Article 53(1)(d). [primary] (https://digital-strategy.ec.europa.eu/en/faqs/template-general-purpose-ai-model-providers-summarise-their-training-content)
    - The paper points to Germany's Supply Chain Due Diligence Act and the EU's 2024 Corporate Sustainability Due Diligence Directive (2024/1760) as models for tracing subcontracting tiers down to the team that did the work. [primary] (https://arxiv.org/pdf/2612.15301v1)

- Skeptic corner (for the script):
  - **A map of disclosures, not of the market.** The network only contains relationships someone wrote about publicly. A firm with discreet procurement (the paper names developers sourcing mainly in-house) scores low by construction. LinkedIn being the single most cited source says a lot about where the evidence comes from.
  - **Links, not volumes.** An edge from Scale AI counts the same whether it is a pilot or a nine-figure contract. "29.4% of links cut" is not "29.4% of data supply lost". The authors say outright that whether any developer's operations would halt is unknown.
  - **The contamination numbers are reachability, not transmission.** 125 organisations is an upper bound assuming every defect passes through every model reuse.
  - **Timing.** The map is a June 2026 snapshot in a market that reshuffled visibly after the Meta–Scale deal.
  - **Self-referential tooling.** The agent framework (VeriTrace) is by the same first author, and the whole pipeline runs on Qwen and DeepSeek. Cross-family judging helps, but it is still two LLM families validating each other, anchored by only 200 expert-checked units.
  - **Why the overlap exists is open.** The authors offer "few suppliers can meet frontier requirements" or deliberate choice to secure exclusive inputs, but say explaining it needs transaction-level evidence.

- Practical takeaway Lucas could apply this week:
  1. **Copy the validation design for any LLM extraction job.** Have one model family extract and another judge against the re-fetched source, not the extractor's own summary. Then hand-label 50 units in each stratum (judge-supported and judge-rejected), reweight to population shares, and report both error directions (q1: wrongly accepted; q2: wrongly rejected) plus judge run-to-run agreement next to human–human agreement. This tells you whether your headline number is a lower or an upper bound, which a single kappa never does.
  2. **Search from both ends.** When building any network or dataset with an agent (firm relations, policy diffusion, who cites whom in Dutch policy reports), run searches from both the buyer and the seller side. One-sided search structurally misses shared nodes.
  3. **Map your own dependencies.** Do a 30-minute supplier-overlap check on his own tooling: which models, embedding providers, rerankers and MCP servers sit behind his RAG apps and skills, and which single provider would take out several at once. The paper's point applies at small scale too: multi-sourcing protects against an outage, not against a bad batch or a silently changed model.
  4. **Business angle to test (an idea, not a finding).** Dutch SMEs that deploy AI will increasingly face supplier due-diligence questions from customers and auditors. Under the AI Act, GPAI providers publish training-content summaries, and supply-chain due-diligence rules exist. An agent that builds a sourced, judge-verified map of a firm's AI vendor chain, using exactly this pipeline (two-sided search → verbatim evidence store → cross-family verification → human spot check), is a concrete automation product.

- Mia hooks:
  - "I ran an LLM judge over our extraction pipeline and it said 80% supported. Then I hand-checked and realised I only ever looked at the ones it accepted. How do you sample so you learn which way the judge is wrong?" (Leads into the 50-per-stratum design and q1 versus q2.)
  - "We 'multi-source' our models too: Claude for agents, an open-weight model for embeddings, a hosted reranker. But two of those are fine-tuned on data from the same annotation vendor, for all I know. Does diversification even mean anything if the tier-1 suppliers overlap?" (Leads into disruption versus contamination: redundancy fixes one, not the other.)
  - "When you build a dataset with a research agent, the agent only finds what's on LinkedIn and press releases. Is that a map of the industry or a map of who likes PR?" (Leads into the disclosure-bias skeptic point and why the authors keep under-sourced edges rather than dropping them.)

## Episode
- Title: Scale AI as a nexus supplier: mapping who feeds the frontier labs
- Summary: A Cambridge team used a research agent to map 1,950 paid data and labour supply links behind LLM developers, and found that the leading labs share tier-1 suppliers like Scale AI, Mercor and Appen more than chance predicts, with supply split along US–China lines. We unpack the network economics, the shock simulations and the cross-family validation design Lucas can reuse for his own LLM-built datasets.
