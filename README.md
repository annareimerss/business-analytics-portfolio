# PBS Utah Donor Prospect Analytics

**Individual project | University of Utah, M.S. Business Analytics**

## Project overview

PBS Utah faced an annual funding gap of approximately $2 million after losing federal funding in 2025. Major donors, defined in the project as people giving at least $1,200 per year, represent roughly 1% of the donor file but contribute about 19% of revenue. The organization wanted a more consistent way to identify promising donors in the $2,000 to $15,000 range, while recognizing that its Major Gifts team has limited time to research and contact every potential prospect.

Our project explored how donor giving history and engagement data could help PBS Utah prioritize outreach. The goal was to create a practical process that gives fundraising staff useful information for their decisions while keeping relationship management and professional judgment at the center.

## The group's solution

As a team, we developed a household-level donor ranking approach and a prototype shared workspace for fundraising staff.

The analytical workflow combined available giving and donor history at the household level, ranked households by expected future dollar growth, and compared the dollar-growth ranking with other prioritization approaches. We evaluated the rankings using three expanding-window historical validation periods, with a consistent review capacity of 1,000 households per list. The final presentation reported that the dollar-growth ranking produced average observed net hard-credit growth of $34,300 across the three validation years. The comparison rankings for any increase and meaningful increase averaged $10,400 and $2,200, respectively. The dollar-growth ranking led in each of the three validation years.

The team also developed a shared workspace concept to make the rankings useful in day-to-day fundraising work. It organizes work around one household, one coordinated outreach plan, one priority rank, and one contact history. The prototype includes household search, giving history, notes and preferences, contact restrictions, staff assignments, and prepared CSV uploads. Gift and preference updates can pause outreach when a household should not be contacted.

The presentation also outlined a household-level randomized holdout as a way to measure the added effect of future outreach. This was a proposed measurement design, not a completed new experiment. Unattended scheduling and live fiscal-year feature refresh were identified as remaining deployment work.

**Important context:** The reported $34,300 is an observed average change in synthetic hard-credit giving within the selected lists. It is not a revenue forecast and does not show that the ranking or outreach caused that increase. The presentation also noted that recognized giving moved differently from hard-credit giving, so changes in credit mix need to be considered.

## My individual work

This repository includes my individual exploratory data analysis and modeling notebooks. They document my own work and are separate from the group's shared deliverables.

### 1. Individual exploratory data analysis

[**PBS Utah Donor Prospect Analytics: Individual EDA (Jupyter Notebook)**](notebooks/pbs-utah-individual-eda.ipynb) | [View HTML version](notebooks/pbs-utah-individual-eda.html)

I examined annual giving patterns and how often donors reached higher giving levels. I explored whether giving recency, frequency, amount, consistency, donor tenure, and past upgrades could help identify donors with the potential to give more.

I also reviewed recurring gifts, Passport engagement data, and solicitation history. This included looking at data quality issues such as incomplete engagement records, legacy gifts that could not be linked to an individual, duplicate soft credits, and the risk of counting household gifts more than once. The EDA helped narrow the modeling question and identify practical limitations in the available data.

### 2. Individual modeling analysis

[**PBS Utah Donor Prospect Analytics: Individual Modeling (Jupyter Notebook)**](notebooks/pbs-utah-individual-modeling.ipynb) | [View HTML version](notebooks/pbs-utah-individual-modeling.html)

For my individual modeling work, I focused on a specific question: among donors already selected for an officer's call list, which ones appear most likely to benefit from a call?

In the randomized contact comparison, donors on the list who were contacted were more likely to give at least $1,200 the following year than donors who were not contacted (5.0% compared with 2.4%) among donors who had previously given less than $1,200. The benefit was concentrated among donors in the top half of the list by current giving. Calling only that half was estimated to retain about 91% of the additional upgrades while requiring half as many calls.

I compared five statistical approaches, including three uplift models, across three time-based evaluation years. None outperformed the straightforward approach of ranking donors by their current giving. My individual analysis therefore recommended using current giving as a practical starting point for prioritizing the existing call list and maintaining a random holdout so the effect of outreach can continue to be measured.

## Approach and methods

- **Exploratory analysis:** Reviewed giving patterns, donor history, recurring gifts, engagement coverage, cultivation activity, and data quality issues in legacy records.
- **Feature development:** Considered giving recency, frequency, amounts, donor tenure, upgrade history, annualized recurring gifts, soft-credit history, and available engagement information.
- **Household-level analysis:** Considered linked household members together to avoid splitting related records across evaluation samples and to support coordinated outreach.
- **Rare-event and ranking evaluation:** Used ranking comparisons and precision-focused measures because higher-value upgrades were uncommon.
- **Time-based validation:** Used expanding historical windows to evaluate how rankings performed on later fiscal years.
- **Outreach analysis:** Used randomized contact and holdout groups in my individual modeling work to compare subsequent giving and assess how calls could be prioritized within existing officer lists.

## Business value

Fundraising teams have limited time for donor research, calls, and ongoing stewardship. A household-level ranking and shared workspace could help staff organize their work, identify households for review, and keep relevant giving history and contact preferences together.

In my individual analysis, focusing calls on the top half of the officers' selected list was estimated to retain most of the additional upgrades associated with outreach while using half as many calls. In the group's broader analysis, the dollar-growth ranking had the highest observed average net hard-credit change among the primary ranking policies tested. Together, these findings suggest ways to make limited fundraising capacity more focused.

These results are based on synthetic data and historical validation. They should not be treated as a forecast of future donations or proof that the ranking itself causes increased giving. The outreach findings in my individual notebook apply to donors already selected for officers' call lists, not the full donor database.

## Challenges and limitations

- **Synthetic data:** The course project used synthetic records. The reported rates and comparisons demonstrate the analytical approach, but they are not estimates of the results PBS Utah would see using its actual donor records.
- **Rare outcomes:** Higher-value upgrades were uncommon, making model evaluation more challenging and requiring attention to class imbalance and uncertainty.
- **Legacy household records:** Some historical gifts could not be linked to an individual, and household relationships may be incomplete. This creates a risk of double-counting or incorrect attribution.
- **Incomplete engagement data:** Passport data was available only for consenting members and was missing for much of the donor population. A missing record does not necessarily mean a donor was not engaged.
- **Giving-credit differences:** The group presentation showed that hard-credit giving increased in the selected lists while recognized giving declined. Changes in credit mix may explain part of the difference, so hard-credit growth should not be interpreted as audited net receipts.
- **Forecast uncertainty:** The dollar-growth model had a higher average absolute error than a no-change benchmark, although it performed better on the measure that places more weight on large errors. The scores are more useful for prioritizing review than predicting an exact dollar amount for an individual household.
- **Deployment requirements:** The workspace is a prototype. Live fiscal-year feature refresh and unattended scheduling remained future work. A new randomized outreach experiment would also need an agreed protocol, completed follow-up, and uncertainty analysis before making claims about incremental revenue.

Before operational use, the approach would need to be retrained and validated with approved real donor data inside PBS Utah's authorized environment, with fundraising staff reviewing whether the rankings and supporting information are useful.

## What I learned

This project gave me experience translating a business problem into concrete analytics questions and working through the data challenges involved in answering them. I strengthened my skills in exploratory analysis, feature development, statistical modeling, model evaluation, and communicating results to a business audience.

One of my biggest takeaways was that a more complex model is not always the better choice. In my individual analysis, a simple ranking based on current giving performed as well as or better than the more advanced approaches we tested. The group project also reinforced that a useful analytics solution needs more than a model. It needs a clear workflow, understandable results, realistic validation, and a plan for how people will use the output.

## Tools and skills

**Python · pandas · scikit-learn · data cleaning · exploratory data analysis · feature engineering · statistical analysis · rare-event modeling · uplift analysis · ranking evaluation · data visualization · business communication**

## Reproducibility and data notice

The notebooks document the analysis and include methodological notes. The course project used synthetic data, and this repository does not contain real donor records or project datasets. Some notebook steps refer to data files provided separately as part of the course. Those files are intentionally not included in this repository.

---

*Individual work by Anna Reimers | PBS Utah Donor Prospect Analytics | University of Utah, M.S. Business Analytics, 2026*
