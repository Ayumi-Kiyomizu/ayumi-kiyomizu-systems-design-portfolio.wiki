# Beyond the Job Posting: A Quantitative Framework for Evaluating Employers

**Author:** Ayumi Kiyomizu — Systems Designer & Quantitative Analyst  
**Version:** 0.1 *(Work in Progress — Empirical Modeling & Public Workforce Data)*

> **Research Note:** This repository combines publicly reported workforce data with analytical estimates and probabilistic scoring models. Estimated funnel figures are intended for comparative decision analysis and should not be interpreted as official company statistics.

---

## 1. Executive Summary & Core Thesis
Most applicants are taught to evaluate job opportunities using a narrow set of surface variables: salary, benefits, job title, and company reputation. Yet job seekers routinely invest hundreds of hours pursuing roles without conducting the basic due diligence they would apply to purchasing a home, investing in a stock, or starting a business.

**Most candidates ask:** *"Do they want me?"*  
**This framework asks:** *"Should I want them?"*

Applying market-analysis principles to the labor market—examining workforce expansion vs. contraction, replacement hiring, litigation exposure, and funnel probabilities—allows candidates to treat career pursuit as a risk-adjusted investment decision.

---

## 2. Methodology
1. **Workforce Trajectory:** Collect multi-year public employee headcount data (2020–2025).
2. **Hiring Intent Classification:** Distinguish net-new growth hiring from high-churn replacement hiring.
3. **Funnel Estimation:** Model applicant-to-interview and interview-to-offer conversion rates where exact figures are undisclosed.
4. **Risk & Governance Audit:** Review public layoff patterns, EEOC filings, employment litigation, and return-to-office (RTO) friction.
5. **Expected Value Scoring:** Compute a weighted **Employer Score** and **Candidate Expected Value (EV)** across traditional W-2 employers, contracting, self-employment, and trading.

---

## 3. The Quantitative Models

### A. Weighted Employer Quality Score
$$\text{Employer Score} = \sum (\text{Factor}_i \times \text{Weight}_i)$$

| Evaluation Factor | Weight | Rationale |
| :--- | :---: | :--- |
| **Hiring Probability** | 20% | Filters out ultra-low-yield resume black holes |
| **Retention & Stability** | 20% | Measures organizational durability and tenure length |
| **Compensation** | 15% | Total risk-adjusted financial return |
| **Growth Hiring** | 15% | Indicates genuine team expansion rather than churn backfill |
| **Layoff Risk** | 15% | Discounts roles vulnerable to restructuring cuts |
| **Litigation / Toxicity Indicators** | 10% | Accounts for systemic governance and workplace friction |
| **Promotion Potential** | 5% | Long-term upward mobility |

*(Weights are modular and recalibrated dynamically as macroeconomic hiring trends shift.)*

### B. Candidate Expected Value (EV) Model
$$\text{Candidate EV} = P(\text{Hire}) \times \text{Career Value} \times \text{Retention Probability}$$

* **$P(\text{Hire})$:** Estimated probability of clearing all screening, assessment, and interview stages.
* **Career Value:** Composite value of compensation, skill acquisition, and network leverage.
* **Retention Probability:** Likelihood of remaining in the role long enough to realize the expected return.

**Key Insight:** A high-compensation role with a $<1\%$ hiring probability frequently yields a lower Expected Value than a moderate-compensation role or specialized contract track with a $25\%–40\%$ conversion rate.

---

## 4. Comparative Case Studies (2020–2025 Preliminary Data)

### Matrix A: Workforce Headcount Trend (2020–2025)

| Company | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | Trajectory |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Microsoft** | 163,000 | 181,000 | 221,000 | 221,000 | 228,000 | 228,000 | Strong net growth |
| **IBM** | 345,900 | 282,100 | 288,300 | 282,200 | 270,300 | 264,300 | Multi-year contraction |
| **Alphabet / Google** | 135,301 | 156,500 | 190,234 | 182,502 | 183,323 | 190,820 | Growth after 2023 correction |
| **Amazon** | 1,298,000 | 1,608,000 | 1,541,000 | 1,525,000 | 1,556,000 | 1,576,000 | Post-pandemic stabilization |
| **Meta** | 58,604 | 71,970 | 86,482 | 67,317 | 74,067 | 78,865 | Boom $\rightarrow$ correction $\rightarrow$ recovery |

### Matrix B: Hiring Drivers & Estimated Candidate Funnel

| Company | New Growth Hiring | Replacement Hiring | Est. Interview Rate | Est. Hire Rate | Primary Hiring Driver |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Microsoft** | High | Medium | 1–3% | $<1\%$ | AI, Azure, and Copilot expansion |
| **IBM** | Low–Medium | High | 2–5% | $<1\text{–}2\%$ | Consulting transformation & churn replacement |
| **Google** | Medium | Medium | $<2\%$ | $<1\%$ | Selective AI hiring post-restructuring |
| **Amazon** | Medium | Very High | 2–5% | 1–2% | High baseline attrition across large scale |
| **Meta** | Medium | Medium | $<2\%$ | $<1\%$ | AI infrastructure & Reality Labs |

### Matrix C: Governance, Litigation & Retention Stability

| Company | Layoff Risk | Litigation / Governance Signals | RTO Friction | Stability Score | Long-Term Potential |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **Microsoft** | Medium | Moderate public employment cases | Medium | **9 / 10** | Very High |
| **Google** | Medium | Public age/race/EEOC filings | Medium | **8 / 10** | Very High |
| **Meta** | Medium | Public EEOC/employment filings | Medium | **7 / 10** | High |
| **IBM** | Medium–High | High-visibility age-discrimination litigation | Medium | **6 / 10** | Good |
| **Amazon** | Medium–High | High-volume employment & warehouse litigation | High | **5 / 10** | Mixed |

### Preliminary Synthesis: Growth vs. Replacement Hiring
Comparing **Microsoft** and **IBM** highlights why headcount direction matters:
* **Microsoft** exhibits expanding headcount, heavy AI capital allocation, and net-new role creation.
* **IBM** exhibits multi-year headcount contraction alongside high replacement hiring—indicating that open requisitions disproportionately reflect restructuring and attrition backfill rather than net expansion.

---

## 5. Roadmap & Next Steps
* [ ] Add **NCSoft** and **independent contracting / AI research platforms** to the comparative matrices.
* [ ] Build a **Rust CLI scoring engine** (`cargo run`) that ingests company metrics from JSON/CSV and outputs ranked Employer Scores and Candidate EV distributions.
* [ ] Incorporate Bayesian updating for stage-by-stage interview conversion probabilities.

---

## 6. Conclusion
The Candidate Expected Value (EV) model is not designed to predict hiring outcomes with certainty; rather, it provides a probabilistic lens for evaluating career opportunities based on risk, conversion likelihood, and expected return. Just as investors investigate *why* a stock is moving before committing capital, candidates should investigate *why* a role exists before committing their time.
