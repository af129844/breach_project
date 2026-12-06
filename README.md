# Once Compromised, Permanently Exposed?

**An analysis of repeat data breaches at public companies**
Audit Analytics (29:010:460) group project

Are companies that have been breached once more likely to be breached again, and what kind of firm is most at risk? This project answers both questions with survival analysis on 926 breach disclosures made by publicly traded companies between January 2018 and February 2025.

## Key findings

**H1: breached firms are breached again far more often than the baseline.**

- A typical U.S. listed company has a 2.20% chance per year of disclosing a first breach (about 94 firms a year out of 4,266 listed companies).
- Among U.S. firms that have already been breached, 10.0% suffer a second incident within one year and 17.8% within three years (Kaplan–Meier).
- That is 4.5x the baseline in year 1 and 2.8x over three years (binomial test, 57 of 570 firms, p = 7.5e-21).
- The excess risk fades over time: the repeat rate falls from 10.6% in year 1 to 2.3% in year 4, roughly the baseline.
- Risk is concentrated: 119 of 689 firms (17.3%) were breached two or more times, and they account for 36.4% of all incidents.

**H2: firm size is the main driver of repeat breaches.**

| Factor (Cox model, n = 689, 119 repeat breaches) | Hazard ratio | 95% CI | p |
| :--- | :---: | :---: | :---: |
| Firm size (log assets) | 1.95 | 1.54–2.48 | < 0.001 |
| Financial Services sector | 0.53 | 0.31–0.94 | 0.028 |
| Subsidiary breach | 1.10 | 0.75–1.62 | 0.626 |
| Big 4 auditor | 1.09 | 0.56–2.11 | 0.796 |
| Disclosed via SEC filing | 0.68 | 0.41–1.13 | 0.133 |

- Larger firms repeat more often: the three-year repeat rate is 9.5% for the smallest third of U.S. firms by assets and 31.4% for the largest third.
- Financial Services firms have about half the repeat hazard of the reference sector, but industry as a whole is not significant (joint test p = 0.109).
- Big 4 auditor and SEC disclosure look significant on their own but not once size is controlled for, so they act as proxies for firm size.
- Model concordance is 0.736, and the proportional-hazards assumption holds for every covariate.

The H1 result survives every robustness check in the notebook: an earlier cohort, alternative baseline denominators, censoring at end-2023, and wider windows for merging disclosures. The weakest case, a 180-day merge window, still gives 2.0x the baseline.

The full set of results is in [`output/results_summary.txt`](output/results_summary.txt).

## Repository contents

| Path | What it is |
| :--- | :--- |
| `repeat_breach_analysis.ipynb` | The whole analysis, with explanatory text for every step |
| `data/Data Breach Database.csv` | Input data: 926 disclosures, 76 columns |
| `output/results_summary.txt` | Every statistical result, written by the notebook |
| `output/data_processing_log.txt` | Every data-cleaning decision and validation check |
| `output/disclosures_clean.csv` | Cleaned data, one row per disclosure (926 rows) |
| `output/incidents_clean.csv` | Cleaned data, one row per incident (896 rows) |
| `output/table0`–`table6_*.csv` | Missing values, summary statistics, incidents per firm, most-breached firms, repeat risk by size, Cox hazard ratios, log-rank tests |
| `output/fig1`–`fig5_*.png` | Breaches by year, incidents per firm, repeat risk vs. baseline, repeat risk by size, Cox forest plot |

The notebook follows this structure:

1. Extract
2. Transform (clean and prepare)
3. Validate
4. Descriptive statistics
5. Testing Hypothesis 1 (repeat-breach persistence)
6. Testing Hypothesis 2 (organizational and governance drivers)
7. Robustness checks
8. Executive results summary and audit implications

## Running the analysis

Use Python 3.11–3.13. The data-profiling step depends on `ydata-profiling`, which does not support newer versions; on those the profile cells are skipped and everything else still runs.

```bash
python -m venv .venv
source .venv/bin/activate
pip install jupyter numpy pandas matplotlib seaborn scipy statsmodels lifelines ydata-profiling
jupyter notebook repeat_breach_analysis.ipynb
```

Then choose **Run All**. The notebook reads `data/Data Breach Database.csv` relative to its own folder and rewrites everything in `output/`.

It also writes two data-profile reports, `output/profile_raw.html` and `output/profile_transformed.html`. These are excluded from git, so they only exist after you run the notebook.

The study assumptions are constants in the setup cell, so each can be changed in one place:

| Constant | Value | Meaning |
| :--- | :--- | :--- |
| `DEDUP_DAYS` | 30 | Disclosures by the same firm within 30 days count as one incident |
| `US_LISTED_FIRMS` | 4,266 | U.S. listed companies, the denominator of the H1 baseline (World Bank: 12.99 per million people in 2019 × 328.3M population) |

## Data

The input is the *Data Breach Database* provided on the course Canvas site. Each row is one breach disclosure by a publicly traded company and includes the firm's financials, industry codes, auditor details, and what is known about the breach.

Two terms are used throughout:

- **Disclosure:** one row of the source data, a public report of a breach by a company.
- **Incident:** one or more disclosures by the same firm within 30 days of each other, treated as a single event. The 926 disclosures make 896 incidents at 689 firms (598 of them U.S.).

## Limitations

- **The baseline is an average, not a matched sample.** Breached firms are much larger than a typical listed company (median assets $7.2B), and larger firms are breached more often. The results are consistent with persistent vulnerability after a breach, but they do not prove weak internal controls.
- **Financials are not measured at the breach date.** They are the database's latest figures, so size and profitability are approximate.
- **Recent data is incomplete.** Disclosures average 36 per quarter for 2018–2023 Q3 but 14 per quarter in 2024, which points to a collection lag. The robustness checks address this with an earlier cohort and by censoring at end-2023.
- **Some repeats may be the same event.** In 21 of the 119 second incidents, the breach began or was discovered before the first was disclosed. Excluding them, the one-year repeat rate is 6.8% (3.1x baseline).
- **Many breach details are sparsely reported.** Cost, records lost, and materiality are missing for most rows and are reported descriptively only, not modeled.
