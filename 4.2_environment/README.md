
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- My **data‑centre operator** is going to be Google
- My **digital platform** is going to be Youtube

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
(a) Google: Google's data centres use around 42TWh of electricity in 2025, which is about 38% in one year. Also, their operational emissions fell about 2%, its location based Scope 2 emissions (about 15.2 MtCO2e) are about fives times higher that the market based figure (2.8MtCO2e).

(b) YouTube: There is no official data of separate energy, carbon or water data. Is folded with Google's data due to YouTube being owned by Google. 
**Recommendation for Google:** To publish the water use per site per day and have an hourly location based emissions data centre because annual totals doesn't specify the summer days when local water and grid is stress.


---

## 2) Case A — Data‑centre operator: <Google>

### 2.1 What they report (energy, carbon by scope, water)
- **Electricity:** data-centre electricity use reached about 42 TWh in 2025, up 38.4% on 2024. Google calls the 37% widest rise of companies ever.
- **Context** all data centres in the world used about 485 Twh in one year (2025), making Google roughly 8.7% alone of the global tota.
- **Scope** about 15.15 MtCI2e in 2025
- **Total** up 18% on 2024 and 81% above 2019
- **Water** 10.9 billion gallons where consumed and Goole sued about 7.7 billion gallons. Google does not publish peak day figures

  
### 2.2 LB vs MB in practice
- Location based (LB) emissions use the average carbon intensity of the grid where the electricity is actually used; market based (MB) emissions subtract the clean energy contracts the company has bought [7]. For Google the gap is large: 15.15 − 2.8 ≈ 12.3 MtCO₂e "removed" by contracts [1][5]. LB is the right view for engineering choices because the physical grid is what changes when you move a job to a different region or hour; a contract signed elsewhere does not change the electrons at that site. 

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
Google's own report admits that its AI build out is growing faster than grids are decarbonising, with slow grid connections delaying new clean power [2]. Siting is a trade off: regions near users (low latency) such as Taiwan or Tokyo run at under 20% CFE and over 450 gCO₂e/kWh, while clean regions such as Montréal (100% CFE) may be further from users [8]. Water adds a second trade off. Evaporative cooling uses water but less electricity, while air cooling uses little water on site but more electricity [11]; Google says water cooling can cut energy use by about 10% vs air cooling [10]. So a "water saving" choice can raise LB carbon on a dirty grid, and a "carbon saving" choice can stress a dry watershed. 

---

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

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
