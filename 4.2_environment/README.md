
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- Selected Data Centre Operator:- Google
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).
Selected Digital Platform:- You Tube
> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*
Ans: (A) Data Centre Operator (Google):- While google maintains an industry-leading 1.09 Power Usage Effectiveness (PUE) and sources 66% Carbon free energy on an hourly basis globally. And its total greenhouse gas emissions rose to 11.5 million tonnes of (CO)2e in 2024 due to surging AI compute demand and supply-chain growth.
Most Powerful Recommendation (Google):- Expand default carbon-aware compute scheduling across all non-urgent Google Cloud and internal batch workloads, which directly lowers real-world grid emissions by shifting flexible tasks to hours when local renewable energy is abundant.

(B). Digital Platform (YouTube): Because YouTube does not publish standalone sustainability metrics, its environmental footprint is reported under Alphabet/Google, where global video streaming relies heavily on content delivery networks (CDNs) and modern codecs like AV1 to keep per-hour viewing energy low despite billions of daily watched hours.
Most Impactful Recommendation (YouTube): Enforce default AV1 video encoding and background pre-fetching during off-peak, low-carbon grid hours, which cuts network and device energy use without reducing video quality for viewers.

## 2) Case A — Data‑centre operator: (Google):-

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*
Ans. *Total Greenhouse Gas Emissions: Google reported 11.5 million metric tons of  (CO)2e  in its 2025 Environmental Report (covering FY2024), driven primarily by data centre electricity growth and hardware supply-chain manufacturing.
* Scope 1, 2, and 3 Breakdown: Scope 1 (direct on-site fuel/refrigerants) accounts for less than 1% of total emissions; Scope 2 (purchased electricity) grew due to AI infrastructure expansion; Scope 3 (supply chain, capital goods, and user devices) remains the largest share at over 75% of total emissions.
*Energy Efficiency & Clean Power Strategy: Google’s global data centre fleet achieved an annual average Power Usage Effectiveness (PUE) of 1.09 (compared to the industry average of ~1.56) and reached 66% regional 24/7 Carbon-Free Energy (CFE) matching across its data centres.

* Water Reporting & Replenishment: In 2024, Google’s data centres consumed approximately 6.1 billion gallons of freshwater for cooling, while the company replenished roughly 64% (about 4.5 billion gallons) of its freshwater consumption through watershed restoration projects.

- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)

### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*
Location-Based (LB) vs. Market-Based (MB) in Practice:-  
Location-based (LB) emissions measure the actual physical carbon intensity of the local electricity grid where a data centre plugs in (CO)2/kWh, whereas market-based (MB) emissions reflect the cleaner numbers a company can claim on paper by purchasing Renewable Energy Certificates (RECs) or Power Purchase Agreements (PPAs). For engineering decisions—such as choosing which region or what time of day to run a computing job—LB data is the right metric because buying a certificate elsewhere does not stop a local fossil-fuel power plant from ramping up during peak demand. Google operationalizes this through Google Cloud Carbon Footprint, which reports both LB and MB emissions at the region and project level so engineers can see real-time grid carbon intensity and shift workloads to cleaner regions 
### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*
Risks & Trade-Offs (Grid & Water)
Ans. Data centre operators face a constant balancing act between latency, grid carbon intensity, and water scarcity. Placing servers close to major cities guarantees low latency for users, but urban grids often rely heavily on natural gas or coal, whereas remote regions with abundant wind or hydro power may introduce network delay or face transmission bottlenecks . Similarly, cooling systems create a direct water-versus-energy trade-off: evaporative water cooling uses significantly less electricity (improving PUE and lowering carbon emissions), but it consumes millions of gallons of freshwater and can cause severe peak-day water spikes during summer heatwaves in drought-prone regions like the American Southwest or parts of Europe . Switching to dry air or closed-loop refrigerant cooling protects local watersheds, but it requires more electricity and increases grid strain on hot days
---

## 3) Case B — Digital platform: (You Tube):-

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*
Ans. YouTube does not release a separate annual sustainability report; instead, its infrastructure energy, carbon, and water footprints are consolidated inside Google’s annual Environmental Report. Publicly, Google highlights that YouTube benefits from its fleet-wide 1.09 PUE and 66% 24/7 CFE data centre operations, alongside hardware acceleration via custom Video Coding Units (VCUs) that improve transcoding efficiency by up to 20x–33x compared to standard CPUs. However, Alphabet does not disclose YouTube’s standalone electricity consumption, Scope 3 user-device streaming emissions, or platform-specific carbon intensity per hour of video streamed.
### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*
Ans. YouTube’s workload splits into two very different operational halves: real-time delivery (video streaming, live broadcasts, and recommendation inference, which cannot be delayed without buffering) and asynchronous background processing (video transcoding into multiple resolutions, thumbnail generation, copyright scanning, and AI model training). Because users upload over 500 hours of video every minute, background transcoding and AI content indexing represent massive, flexible compute loads. YouTube can cut its location-based emissions without hurting user experience by time-shifting non-urgent transcoding (such as generating 4K or secondary resolution formats for low-traffic uploads) to off-peak hours when local wind or solar generation is highest, and by routing background analytics to low-carbon regions like Finland or Iowa.
### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*
Ans. Because YouTube runs on Google’s hyperscale data centres and global edge caching nodes, its water footprint directly mirrors Google’s regional cooling choices. In water-stressed areas—such as data centre hubs in Arizona, Texas, or parts of Spain—heavy AI recommendation inference and video encoding during hot summer afternoons can trigger peak-day evaporative cooling spikes. Because Google only publishes aggregated company-wide water totals rather than platform-level metrics, YouTube’s exact Water Usage Effectiveness (WUE) remains opaque. To close this gap, Alphabet should publish service-level WUE (liters per kWh) and disclose the percentage of YouTube compute running in high water-stress basins
---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*
  Ans. For the Operator (Google): Expand region-level location-based transparency and make carbon-aware job scheduling opt-out rather than opt-in for all batch workloads on Google Cloud and internal services this year . In addition, Google should publish facility-level peak-day water withdrawal caps alongside its annual WUE figures so local municipalities and cloud customers can verify that summer cooling spikes do not strain community water supplies.
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*
Ans. For the Operator (Google): Expand region-level location-based transparency and make carbon-aware job scheduling opt-out rather than opt-in for all batch workloads on Google Cloud and internal services this year. In addition, Google should publish facility-level peak-day water withdrawal caps alongside its annual WUE figures so local municipalities and cloud customers can verify that summer cooling spikes do not strain community water supplies.
---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)
Ans. References
1.Google (2025). 24/7 Carbon-Free Energy: Methodologies and Metrics. https://sustainability.google/reports/

2. Google (2025). Google 2025 Environmental Report (covering FY2024 data). https://sustainability.google/reports/google-2025-environmental-report/

3. Carbon Trust (2021). Carbon Impact of Video Streaming (methodology and per-hour streaming benchmarks). https://www.carbontrust.com/our-work-and-impact/guides-reports-and-tools/carbon-impact-of-video-streaming

4. Radovanović, A. et al. / Google (2022). Carbon-Aware Computing for Datacenters. IEEE Transactions on Power Systems. https://arxiv.org/abs/2106.11750

5. Netflix / Alliance for Open Media (2023). AV1 Streaming Efficiency & Bandwidth Reduction Benchmarks. https://aomedia.org/

6. Greenhouse Gas Protocol (2015). GHG Protocol Scope 2 Guidance: Location-Based vs. Market-Based Methods. https://ghgprotocol.org/scope-2-guidance

7. Google Cloud (2025). Carbon Footprint Reporting Documentation & Methodology. https://cloud.google.com/carbon-footprint/docs/methodology

8. International Energy Agency — IEA (2024). Electricity 2024: Analysis and Forecast to 2026 (Data Centres & AI Energy Demand). https://www.iea.org/reports/electricity-2024

9. Mytton, D. (2021). Data Centre Water Consumption. npj Clean Water, 4(11). https://www.nature.com/articles/s41545-021-00101-w

10. Ranganathan, P. et al. / Google (2021). Warehouse-Scale Video Acceleration: Co-design and Deployment in the Wild (VCUs). ASPLOS. https://dl.acm.org/doi/10.1145/3445814.3446723
> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: .

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*
Ans.
* Location-Based (LB): Measures actual physical emissions from the local power grid where electricity is consumed (CO)2/kWh.
* Market-Based (MB): Measures emissions after accounting for contractual clean-energy purchases like RECs and PPAs.
* Water Usage Effectiveness (WUE): Liters of water used on-site for cooling per kilowatt-hour (kWh) of IT equipment energy.
* Power Usage Effectiveness (PUE): Ratio of total data centre facility energy to IT equipment energy (1.0 is ideal)
* Scope 1 / 2 / 3: Direct fuel emissions (Scope 1), purchased electricity emissions (Scope 2), and supply-chain/downstream user emissions (Scope 3)
---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
