# SaaS Customer Satisfaction: Importance vs. Satisfaction Analysis

<p align="center">
  <img src="ipa_quadrant.png" alt="Importance vs Satisfaction quadrant chart" width="640">
</p>

> **Headline finding.** Documentation is the largest driver of whether customers recommend the product (regression coefficient 0.31, about 50% larger than the next driver), but only 17% of customers rate it 10/10. This is where the next round of investment should go.

**[Read the full findings report (PDF)](Findings.pdf)** · **[Open the analysis notebook](saas_ipa_analysis.ipynb)**

---

## The question this answers

A B2B SaaS team is planning a round of product investment over the next two quarters. Engineering wants to harden reliability, design wants to overhaul the UI, customer success wants more headcount, and product wants to expand the documentation. Each costs real money and pulls people away from other work. Without data on what customers themselves valued, every proposal was equally defensible.

To resolve the debate, the team ran a customer satisfaction survey for six months. This project analyzes the 2,200 responses collected between December 2025 and May 2026, and answers two questions:

1. Which aspects of the product most drive whether customers recommend us?
2. Which aspects are we delivering well, and which are we not?

The combination tells the team where investment is most likely to move the needle.

## Approach

The analysis combines two techniques:

- **Multiple linear regression** to quantify how much each product aspect (onboarding, reliability, ui/ux, support, documentation) drives the overall recommendation score. Each coefficient is treated as the "importance" of that aspect: how much overall recommendation moves when that aspect rating moves by one point.
- **Importance vs. Satisfaction (IPA) framework**, originally from the service industry, plots each aspect on two axes (importance from the regression, satisfaction defined as the share of customers giving a perfect 10) and assigns each aspect to one of four action quadrants: Leverage, Add Resources, Status Quo, or Ignore.

The survey data is **synthetic but engineered**, not random. The aspect ratings and overall score follow realistic distributions and dependencies, including a simulated service incident, so the analysis recovers a deliberate, defensible story.

## Key findings

| Aspect | Quadrant | Recommended action |
|---|---|---|
| **Documentation** | Add Resources | Highest priority: invest in technical writing, examples, tutorials |
| **Reliability** | Leverage | Lead with it in sales; protect operationally |
| **Onboarding** | Status Quo | Maintain; don't expand |
| **UI/UX** | Ignore (borderline) | Monitor, but deprioritize |
| **Support** | Ignore (with caveat) | Investigate qualitatively before deciding |

The model explains 69% of the variation in overall recommendation (R-squared = 0.69), and every aspect coefficient is statistically significant. A control variable was included as a sanity check and came out insignificant, as expected.

## Reproducing the analysis

Open `saas_ipa_analysis.ipynb` in [Google Colab](https://colab.research.google.com/) (no setup required), or run locally:

```bash
pip install -r requirements.txt
jupyter notebook saas_ipa_analysis.ipynb
```

Then **Run All**. The notebook regenerates the synthetic dataset and every chart from scratch.

## Limitations

The dataset is synthetic. It is engineered to demonstrate the IPA methodology on a realistic-feeling SaaS scenario, not to represent a specific real product. The analysis logic, code, and statistical interpretation would all transfer to real survey data; the specific findings would not.

---

*Part of a portfolio exploring different facets of analytics work. See also: [olist-semantic-layer](https://github.com/MadeleineHJ/olist-semantic-layer) (dbt + dimensional modeling + semantic layer + deployed BI dashboard).*