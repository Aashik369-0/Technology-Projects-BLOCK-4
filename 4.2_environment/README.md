
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*
______= **modern relationsships are already complicated  but what if our digital habitts are also contributing to climate change ?checking someones instagram stories ,sending reels and waiting for replies all depend on physical infrastucture that consumes electricity and water.**
This report examines the envirnonmental imapcts of google data centers and instagram. Google invests in renewable energy and efficient infrastructure, but increasing electricity demand remains a major environmental challenge. Instagram meanwhile depends on vedio processing content storage and recommendation algorithms that requre computing resources.
we recomend google improve regional carbon and water monitoring, while instagram introduces carbonware scheduling for non-urgent computing tasks.these improvements could reduces environmentals impacts without affecting the quality of digital sevices.
the propose of this report is not to dicourage sociaL media use but to highlight its hidden environmental costs.After all your situationship might not be sustainable but the technology behind it should be.
---

## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*

- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)
- According to Google's 2026 Environmental Report, the following figures were recorded in 2025:

- Data-centre electricity consumption: 42.42 million MWh. 
- Scope 1 emissions: 86,100 tonnes of CO2e. 
- Scope 2 market-based emissions: approximately 2.8 million tonnes of CO2e. 
- Total electricity consumption increased by 37% compared with the previous year. 
- Google contracted more than 12 GW of additional clean energy capacity. 
- Google replenished approximately 78% of its freshwater consumption. 

### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*
Location-based (LB) emissions are calculated using the carbon intensity of the electricity grid where a data centre operates. Market-based (MB) emissions consider electricity purchasing contracts and renewable energy agreements.

Location-based measurements are more useful when deciding where and when computing tasks should operate. Google Cloud's Carbon Footprint tool helps customers monitor emissions associated with their cloud resources.

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

---Data centres generate heat and require cooling systems to operate efficiently. Water-based cooling can reduce electricity consumption but increases pressure on local water supplies. Air-based cooling may reduce water consumption but require additional electricity. During hot weather, cooling demand can increase further. Locating servers in regions with cleaner electricity could reduce emissions, but greater distances from users may increase latency. Google must balance environmental sustainability, water availability and service performance. 

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*
Instagram is owned by Meta, which publishes environmental sustainability reports.

According to Meta's 2026 Sustainability Report, its 2025 performance included:

- Scope 1 emissions: 33,555 tonnes of CO2e.
- Scope 2 market-based emissions: 10,861 tonnes of CO2e. 
- Scope 3 emissions: approximately 11.86 million tonnes of CO2e. 
- Annual electricity use matched with renewable and clean energy: 100%. 
- Data-centre water usage effectiveness (WUE): 0.14 L/kWh. 

These figures represent Meta's overall operations rather than Instagram alone

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*
Instagram relies on video streaming, content recommendations, image processing and data storage. Every time someone watches another reel, computing and network resources are involved.
Instagram could reduce location-based emissions by scheduling non-urgent video processing and background analytics during periods when cleaner electricity is available. Meta has previously demonstrated that improving video encoding can reduce computing requirements while maintaining video quality. [5]
This approach could reduce environmental impacts without delaying messages or interrupting users' scrolling experience.

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

---Instagram depends on data centres that require cooling systems. Meta reported consuming 246 million gallons of water in areas experiencing high or extremely high water stress during 2025. [4]

However, Instagram-specific water consumption is not separately identified in the reviewed report. Meta should publish more detailed regional water consumption, WUE and peak-day cooling requirements to improve environmental transparency.

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*
### For Google — Give the Cloud Some Boundaries

Google should introduce a regional environmental dashboard displaying electricity carbon intensity, water usage effectiveness and peak-day water consumption. This would allow developers to identify suitable locations and times for running non-urgent computing tasks without affecting essential services. Google could initially test this approach in water-stressed regions, where environmental monitoring is particularly important. Its effectiveness could be measured by comparing location-based carbon emissions and water consumption before and after implementation.

### For Instagram — Make the Algorithm Less Clingy

Instagram should introduce carbon-aware scheduling for non-urgent video processing and background analytics, allowing these activities to operate when cleaner electricity is available. The platform should also improve video compression to reduce unnecessary computing and data transmission while maintaining video quality. These changes could be tested gradually without affecting messaging, content availability or the overall user experience. Meta could measure their success through electricity consumption, location-based emissions, video quality and processing performance.
---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
