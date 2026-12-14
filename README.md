# PBS Utah Donor Prospect Analytics

**Individual analytics portfolio | University of Utah, M.S. Business Analytics**

## Project overview

PBS Utah faced an approximately $2 million annual funding gap following the loss of federal funding in 2025. While major donors (defined in the project as giving at least $1,200 annually) account for a relatively small share of the donor file but a meaningful share of revenue, the organization lacked a repeatable way to identify promising mid-tier prospects in the $2,000–$15,000 range.

The project explored how historical giving and engagement patterns could help a capacity-constrained Major Gifts team prioritize donor research and cultivation. The broader team objective was to develop an interpretable, repeatable prospect-ranking approach that could support fundraiser judgment—not replace it.

## My individual work

This repository contains my two individual notebook deliverables. They document my own exploratory and modeling work, rather than the notebooks submitted for the group assignments.

### 1. Individual exploratory data analysis

[**PBS Utah Donor Prospect Analytics: Individual EDA**](notebooks/pbs-utah-individual-eda.html)

The EDA examined annual giving distributions, the rarity of higher-value giving outcomes, and whether donor behaviors could provide useful signals for future upgrading. The analysis considered giving recency, frequency, amount and consistency; recurring-gift annualization; donor tenure and upgrade history; Passport engagement coverage; solicitation and cultivation history; and the risk of double-counting legacy household gifts.

The exploration also investigated a randomized fundraiser-contact holdout to assess whether outreach could affect subsequent giving, and to identify potential target leakage if contact information were used improperly as a predictor.

### 2. Individual modeling analysis

[**PBS Utah Donor Prospect Analytics: Individual Modeling**](notebooks/pbs-utah-individual-modeling.html)

The modeling work reframed the question around donors already selected for officers' call lists: which donors on that list appear to benefit most from a call?

Using the randomized contact comparison, the analysis found that, among listed donors giving below $1,200, those contacted were more likely to give at least $1,200 the following year than those not contacted (5.0% versus 2.4%) across the 2022–2025 analysis period. The observed benefit was concentrated among donors in the top half of the list by current giving. Prioritizing that half was estimated to retain 91% of the additional upgrades while requiring half as many calls.

Across three time-based evaluation years, five statistical approaches—including three uplift models—did not outperform the simple benchmark of ranking donors by current giving. The notebook therefore recommends using current giving as a practical prioritization rule while retaining a randomized holdout to continue measuring the effect of outreach.

## Approach and methods

- **Exploratory analysis:** Examined giving patterns, target-event frequency, donor history, recurring gifts, engagement coverage, cultivation, and legacy-record quality.
- **Feature and data considerations:** Considered recency, frequency, gift amounts, tenure, upgrade history, annualized recurring value, and observed engagement. Missing Passport information was treated as missing coverage, not as evidence of no engagement.
- **Rare-event evaluation:** Focused on precision-oriented ranking and precision-recall measures rather than relying on overall accuracy.
- **Time-based validation:** Used historical training periods, a validation year, and a separate shock-year test; household members were kept within the same split.
- **Outreach analysis:** Used the randomized contact/holdout design to compare subsequent giving and assess prioritization within the officers' selected lists.

## Business value

A useful prioritization rule can help a fundraising team allocate limited calling and stewardship capacity toward prospects with stronger observed giving signals. In this analysis, focusing calls on the top half of the selected list preserved most of the additional upgrades associated with outreach while reducing the number of calls required.

The findings provide a practical starting point for testing a more focused cultivation workflow. They do not establish that the same results will occur in production or that the approach can identify prospects outside the officers' existing call lists.

## Challenges and limitations

- **Rare outcomes:** Higher-value upgrades are uncommon, so model evaluation must account for class imbalance and uncertainty.
- **Synthetic data:** The course project used synthetic data. The reported rates and comparisons demonstrate analytical feasibility; they are not estimates of expected lift on PBS Utah's real donor file.
- **Legacy household records:** Historical gifts can be associated with more than one household member, creating a risk of double-counting or incorrect individual attribution.
- **Incomplete engagement data:** Passport data is available only for consenting members and is missing for much of the donor population. Missing records should not be interpreted as low engagement.
- **Leakage and validation:** Outreach fields must be handled carefully because contact occurs as part of the intervention. Time-based testing is important, and results from a shock year may differ from ordinary years.
- **Scope of inference:** The contact findings apply to donors already selected for officers' lists, not to all donors in the database.

Any operational use would require approved access to real data, retraining and validation inside PBS Utah's authorized environment, and continued review by fundraising staff.

## What I learned

This project strengthened my ability to translate a business problem into an analytics question, conduct structured exploratory analysis, think carefully about target definitions and data quality, and evaluate models for rare outcomes. It also reinforced the importance of temporal validation, leakage controls, interpretable recommendations, and communicating the limits of synthetic-data results. A key lesson was that a simpler benchmark can be more useful to a business team than a more complex model when it performs as well or better under realistic evaluation.

## Tools and skills

**Python · pandas · scikit-learn · data cleaning · exploratory data analysis · feature engineering · statistical analysis · rare-event modeling · uplift analysis · model evaluation · data visualization · business communication**

## Reproducibility and data notice

The notebooks document the analysis and include their own methodological notes. The course materials used synthetic data; no real donor records or project datasets are included in this repository. The notebooks may refer to course-provided data locations for reproduction. Those data files are intentionally not included here.

---

*Individual work by Anna Reimers. PBS Utah Donor Prospect Analytics case competition project, University of Utah M.S. Business Analytics, 2026.*
