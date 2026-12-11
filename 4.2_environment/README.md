
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
Microsoft Azure has made significant progress in renewable-energy procurement and operational efficiency, but growth in cloud and AI infrastructure has increased overall emissions, particularly Scope 3 emissions associated with construction and supply chains. The most impactful improvement would be the publication of more granular region-level location-based (LB) carbon and water data so customers can make better engineering decisions.

YouTube operates on Google's highly efficient data-centre infrastructure, but its global video-streaming workloads still require substantial electricity and supporting infrastructure.The most impactful improvement would be carbon-aware scheduling of non-urgent analytics and data-processing workloads, shifting them to lower-carbon regions and times without affecting user experience. This would reduce electricity-related emissions while preserving service quality.


## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
- Microsoft reported that total emissions remain above its 2020 baseline, driven primarily by growth in Scope 3 emissions from datacentre and AI infrastructure expansion.

- Operational Scope 1 and Scope 2 emissions have decreased relative to Microsoft's 2020 baseline, reflecting procurement of renewable electricity and efficiency improvements.

- Microsoft has contracted a renewable-energy portfolio approaching 20 GW across multiple countries to support cloud operations and reduce dependence on fossil-fuel generation.

- Microsoft reported approximately 5.8 million m³ of water consumed and 10.4 million m³ withdrawn during FY24 operations.

- The company continues pursuing its goal to become water positive by 2030, while acknowledging that datacentre growth creates challenges in reducing water consumption.

- Microsoft provides customer-facing emissions reporting through Azure Carbon Optimization, allowing emissions analysis by subscription, resource group, resource type and geographic location.



### 2.2 LB vs MB in practice (2–4 sentences)
Location-based (LB) emissions reflect the actual carbon intensity of the electricity grid supplying a datacentre. Market-based (MB) emissions adjust electricity emissions to account for renewable-energy contracts, certificates, and power-purchase agreements.

For engineering decisions, LB emissions are more useful because they reveal the real emissions associated with running workloads in a specific region at a specific time. Two Azure regions with identical workloads can have very different LB emissions depending on grid mix. Microsoft's Azure Carbon Optimization tool provides emissions visibility by location and resource, helping organisations identify higher-carbon workloads and optimise deployment decisions.

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
One of the main challenges facing datacentre operators is balancing performance with environmental impact. Hosting services in regions powered by cleaner electricity can reduce location-based emissions, but moving workloads farther away from users may increase latency and harm performance. As a result, organisations often have to balance sustainability goals against user experience requirements.

Water usage is another important issue. Many datacentres use evaporative cooling because it is energy efficient, especially during warm periods. However, this approach can consume large amounts of water. Alternative cooling methods, such as air or refrigerant cooling, usually require less water but often use more electricity. As AI infrastructure grows, concerns around peak-day water demand in water-stressed regions are becoming increasingly important. Microsoft has recognised that reducing water use while expanding datacentre capacity remains a significant challenge.

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
- YouTube is owned by Google and relies on Google's global network of datacentres and cloud infrastructure.

- Google has committed to achieving net-zero emissions across its operations and value chain by 2030.

- The company reported that greenhouse-gas emissions have increased compared with its 2019 baseline, partly because of expanding AI and datacentre operations.

- Google reported achieving 66% carbon-free energy across its global datacentres and offices.

- In 2023, Google's datacentres achieved an average PUE of 1.10, compared with an industry average of around 1.58.

- Google states that its datacentres are approximately 1.8 times more energy efficient than a typical enterprise datacentre.

- Through Google Cloud Carbon Footprint, customers can track both location-based and market-based emissions across regions and services.

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
YouTube's main workloads involve storing, processing and streaming video content. Every uploaded video must be converted into multiple resolutions and formats, while recommendation algorithms continuously analyse user activity in the background.

A practical way to reduce emissions would be to schedule non-urgent processes, such as analytics reporting and machine-learning model updates, during periods when electricity grids have lower carbon intensity. Because these tasks do not directly affect viewers, they can be delayed without reducing service quality. According to Google's sustainability guidance, using location-based carbon data to optimise workloads can help reduce emissions while maintaining performance.

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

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
