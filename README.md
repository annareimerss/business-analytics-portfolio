# PBS Utah Donor Prospect Analytics

**Individual project | University of Utah, M.S. Business Analytics**

## Project overview

PBS Utah faced an annual funding gap of approximately $2 million after losing federal funding in 2025. Major donors, defined in this project as people giving at least $1,200 per year, represent a relatively small portion of the donor file but contribute an important share of revenue. At the same time, the organization needed a more consistent way to identify promising mid-tier donors with the potential to increase their giving.

This project explored how donor giving history and engagement data could help PBS Utah's Major Gifts team decide where to focus its limited research and outreach time. The goal was to develop a practical, easy-to-understand way to prioritize prospects that could support the team's judgment, not replace it.

## My individual work

This repository includes my individual exploratory data analysis and modeling notebooks. Both reflect my own work on the project and are separate from the group's shared notebook.

### 1. Individual exploratory data analysis

[**PBS Utah Donor Prospect Analytics: Individual EDA**](notebooks/pbs-utah-individual-eda.html)

I started by looking at patterns in annual giving and how often donors reached higher giving levels. I explored whether factors such as giving recency, frequency, amount, consistency, donor tenure, and past upgrades could help identify donors with the potential to give more.

I also looked at recurring gifts, Passport engagement data, and solicitation history. Part of this work involved understanding data quality issues, including incomplete engagement records and the possibility of counting legacy household gifts more than once.

The EDA also examined the randomized fundraiser-contact holdout. This helped frame a more focused question about whether outreach was associated with changes in future giving and highlighted the importance of avoiding target leakage when working with contact information.

### 2. Individual modeling analysis

[**PBS Utah Donor Prospect Analytics: Individual Modeling**](notebooks/pbs-utah-individual-modeling.html)

For the modeling portion, I focused on a practical question: among donors already selected for an officer's call list, which ones appear most likely to benefit from a call?

In the randomized contact comparison, donors on the list who were contacted were more likely to give at least $1,200 the following year than donors who were not contacted (5.0% compared with 2.4%) among donors who had previously given less than $1,200. This was observed across the 2022 to 2025 analysis period. The difference was most pronounced among donors in the top half of the list based on current giving. Focusing calls on that group was estimated to retain 91% of the additional upgrades while requiring half as many calls.

I also compared five statistical approaches, including three uplift models, across three time-based evaluation years. None performed better than the straightforward approach of ranking donors by their current giving. Based on those results, the notebook recommends using current giving as a practical starting point for prioritization and continuing to use a randomized holdout to measure the impact of outreach.

## Approach and methods

- **Exploratory analysis:** Reviewed giving patterns, donor history, recurring gifts, engagement coverage, cultivation activity, and potential issues in legacy records.
- **Feature considerations:** Looked at giving recency, frequency, amounts, donor tenure, upgrade history, annualized recurring gifts, and available engagement information. Missing Passport data was treated as a gap in coverage, not proof that a donor was disengaged.
- **Rare-event evaluation:** Used precision-focused ranking and precision-recall measures because higher-value upgrades were relatively uncommon.
- **Time-based validation:** Evaluated models using historical training periods, a validation year, and a separate shock-year test. Household members were kept in the same data split.
- **Outreach analysis:** Used the randomized contact and holdout groups to compare subsequent giving and examine how calls could be prioritized within existing officer lists.

## Business value

Fundraising teams have limited time for donor research, calls, and ongoing stewardship. A useful prioritization approach can help direct that time toward prospects with stronger giving signals.

In this analysis, focusing on the top half of the selected call list was estimated to preserve most of the additional upgrades associated with outreach while cutting the number of calls in half. This offers a practical starting point for a more focused cultivation process.

The results should not be interpreted as a guarantee of future fundraising outcomes. They also apply to donors already selected for officers' call lists, rather than the entire donor database.

## Challenges and limitations

- **Rare outcomes:** Higher-value upgrades were uncommon, which made model evaluation more challenging and required attention to class imbalance and uncertainty.
- **Synthetic data:** The course project used synthetic data. The rates and comparisons in the notebooks demonstrate the analytical approach, but they should not be treated as estimates of the results PBS Utah would see with its actual donor records.
- **Legacy household records:** Some historical gifts may be associated with more than one household member, creating a risk of double-counting or attributing gifts to the wrong person.
- **Incomplete engagement data:** Passport data was available only for consenting members and was missing for much of the donor population. A missing record does not necessarily mean a donor was not engaged.
- **Leakage and validation:** Outreach information needs to be handled carefully because contact is part of the intervention being evaluated. Time-based testing also matters, especially when results from an unusual year may not reflect typical giving patterns.
- **Scope of the findings:** The outreach analysis focused on donors already selected for officers' call lists. The results may not apply to donors outside those lists.

Before applying this approach in practice, PBS Utah would need to validate it using approved real donor data and review the results with its fundraising team.

## What I learned

This project gave me experience turning a business problem into a set of concrete analytics questions and working through the data challenges that come with answering them. I strengthened my skills in exploratory analysis, feature development, statistical modeling, and model evaluation, particularly when working with rare outcomes.

One of my biggest takeaways was that a more complex model is not always the better choice. In this case, a simple ranking based on current giving performed as well as or better than the more advanced approaches we tested. That reinforced the importance of choosing methods that are not only statistically sound, but also understandable and useful to the people making decisions.

## Tools and skills

**Python · pandas · scikit-learn · data cleaning · exploratory data analysis · feature engineering · statistical analysis · rare-event modeling · uplift analysis · model evaluation · data visualization · business communication**

## Reproducibility and data notice

The notebooks include the analysis and methodological notes for this project. The course materials used synthetic data, and this repository does not contain real donor records or project datasets. Some notebook steps may refer to data files provided separately as part of the course.

---

*Individual work by Anna Reimers | PBS Utah Donor Prospect Analytics case competition | University of Utah, M.S. Business Analytics, 2026*
