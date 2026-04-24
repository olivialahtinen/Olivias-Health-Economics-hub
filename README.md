# GLP-1 Access Scaling Model

> **Can we scale access to GLP-1 drugs while balancing cost-effectiveness and environmental impact?**

An interactive, open-source model for simulating the trade-offs between healthcare access, budget constraints, and environmental footprint in the rollout of GLP-1 receptor agonists (semaglutide / Ozempic / Wegovy).

---

## Live demo

Open `index.html` in any browser — no server, no dependencies, no build step.

Or deploy instantly via GitHub Pages:

```
Settings → Pages → Branch: main → / (root) → Save
```

Your model will be live at `https://<your-username>.github.io/<repo-name>/`

---

## What this models

### Layer 1 — Health economics

Estimates the **cost per patient treated** and **total budget impact** on a national healthcare system, with a simplified **ICER-style metric** (cost per QALY) as the cost-effectiveness proxy.

| Parameter | EU default | US default |
|-----------|-----------|-----------|
| Cost per patient/yr (base) | €4,200 | $12,000 |
| QALY proxy per patient/yr | +0.18 | +0.20 |
| Eligible population | ~30M | ~35M |
| ICER threshold reference | €30K/QALY | $50K/QALY |

> The QALY proxy reflects estimated quality-of-life improvement from obesity/T2D burden reduction. Clinical-grade modelling would use trial-level data; this model uses defensible proxies suitable for policy framing.

### Layer 2 — Sustainability

Estimates **CO₂e per patient treated**, covering:

- Biologic fermentation energy intensity (GLP-1 peptides are produced via microbial fermentation or chemical synthesis)
- Upstream inputs: feedstocks, water, purification
- Cold-chain distribution approximation

| Parameter | EU default | US default |
|-----------|-----------|-----------|
| CO₂e per patient/yr (base) | 1.2t | 1.4t |
| Renewable energy CO₂ reduction | 0.5% per 1% renewable share | |
| Low-carbon production discount (Scenario C/D) | up to 45% | |

Sources: IEA biopharmaceutical energy intensity benchmarks; EMA environmental risk assessment guidelines; peer-reviewed lifecycle assessment literature for GLP-1 class biologics.

### Layer 3 — Capacity constraints

Models a **hard manufacturing ceiling** (adjustable via slider, default 8M patients/yr) that constrains all scenarios. Reflects current global production bottlenecks for semaglutide.

---

## Scenario engine

| Scenario | Objective | Trade-off |
|----------|-----------|-----------|
| **A — Maximize access** | Treat as many eligible patients as possible | Highest cost, highest emissions |
| **B — Minimize cost** | Stay within budget envelope | Leaves patients untreated |
| **C — Minimize emissions** | Prioritise low-carbon production | Reduced throughput, higher per-unit cost |
| **D — Balanced strategy** | Weighted optimisation across all three | Adjustable via sustainability priority lever |

Scenario D is the heart of the model. At sustainability priority 0, it converges toward B (cost focus). At priority 10, it converges toward C (emissions focus). The formula:

```
pts_D = min(
  capacity × (0.50 + priority/40),
  budget_pts × (1 + (10 - priority)/20),
  eligible_population
)
```

---

## Controls

| Control | Effect |
|---------|--------|
| Market context | Switches between EU and US cost/population parameters |
| Annual budget | Sets the total healthcare system budget for GLP-1 drugs |
| Sustainability priority | Shifts Scenario D between cost and emissions optimisation |
| Manufacturing capacity | Hard ceiling on patients treated (global supply constraint) |
| Biosimilar penetration | Applies a 40% cost discount proportional to biosimilar share |
| Renewable energy share | Reduces CO₂e proportionally (0.5% per 1% renewable) |

---

## Outputs (per scenario)

- % of eligible patients treated
- Total annual cost to the healthcare system
- Total CO₂e emissions (Mt)
- ICER proxy (cost per QALY, in thousands)
- Radar chart: normalised performance across all four dimensions
- **Best trade-off recommendation** with narrative rationale

---

## Methodology notes

This is a **policy-framing model**, not a clinical or actuarial model. Key simplifications:

1. **Flat cost assumption**: real-world cost varies by indication (obesity vs. T2D vs. cardiovascular), payer, and procurement contract. Biosimilar penetration is modelled as a uniform discount.

2. **QALY proxy**: uses a fixed QALY gain per patient-year. A full health technology assessment would use age-stratified, indication-specific utility weights from clinical trial data.

3. **CO₂e estimate**: based on published lifecycle assessments for comparable biologics. Semaglutide-specific LCA data is limited in the public domain; values here are order-of-magnitude estimates.

4. **Capacity constraint**: treated as a single global ceiling. In reality, capacity is distributed across Novo Nordisk's production network and is indication- and formulation-specific.

5. **No adherence modelling**: assumes all treated patients complete treatment. Adherence rates for GLP-1s in real-world settings are materially lower than in trials.

---

## Data sources

- [NICE technology appraisal: semaglutide for obesity (TA875)](https://www.nice.org.uk/guidance/ta875)
- [EMA product information: Ozempic / Wegovy](https://www.ema.europa.eu)
- [IEA Tracking Clean Energy Progress: Pharmaceuticals](https://www.iea.org)
- [WHO Global Health Expenditure Database](https://apps.who.int/nha/database)
- [Novo Nordisk Annual Report 2023 (capacity data)](https://www.novonordisk.com)
- [IQVIA: The Global Use of Medicines 2024](https://www.iqvia.com)

---

## Tech stack

| | |
|--|--|
| Language | Vanilla HTML/CSS/JS — zero framework |
| Charts | [Chart.js 4.4](https://www.chartjs.org/) via CDN |
| Fonts | [DM Mono + DM Sans](https://fonts.google.com/) |
| Deployment | Static file — GitHub Pages, Netlify, or local |
| Dependencies | None (CDN-loaded only) |

---

## Extending the model

Potential next steps for a production-grade version:

- [ ] Pull real-world cost data from IQVIA or national HTA databases via API
- [ ] Add Markov state transition model for long-term QALY projection
- [ ] Integrate supply chain LCA data (scope 1/2/3 breakdown)
- [ ] Add country-level parameters beyond EU/US (e.g. India, Brazil)
- [ ] Monte Carlo sensitivity analysis on key uncertain parameters
- [ ] Export scenario outputs to CSV

---

## Licence

MIT — free to use, adapt, and share with attribution.

---

## Author notes

Built to explore the intersection of health economics, pharmaceutical supply chain sustainability, and access equity. GLP-1 drugs represent one of the most consequential access challenges in modern healthcare — this model is a starting point for structured thinking, not a policy recommendation.

Feedback, issues, and pull requests welcome.
