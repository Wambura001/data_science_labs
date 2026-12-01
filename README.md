# Data Science Labs: A/B Testing, Statistics & Data Wrangling in Python

Applied data science notebooks covering the full analyst workflow: cleaning messy data, SQL and API data collection, probability, hypothesis testing, and a complete **A/B test analysis that ends in a business recommendation**.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

---

## ⭐ Featured project: did the new checkout page work?

**Notebook:** [`stats_foundations_tutorial.ipynb`](stats_foundations_tutorial.ipynb) · **Data:** [`shopsphere_ab_test.csv`](shopsphere_ab_test.csv) (10,000 users)

**Business question.** An online retailer (ShopSphere) spent $40,000 redesigning its checkout page and ran a randomized 4-week A/B test. Leadership will roll it out only if the redesign lifts conversion by **at least 1.0 percentage point**. Should they ship it?

![A/B test results](images/ab_test_results.png)

### Key results

| Metric | Control | Treatment | Result |
|---|---|---|---|
| Conversion rate | 9.24% | 10.00% | +0.76 pp lift (+8.2% relative) |
| 95% CI for lift | | | −0.40 pp to +1.92 pp (includes 0) |
| Two-proportion z-test | | | z = 1.29, p = 0.20 → not significant |
| Avg. order value | $49.51 | $49.67 | Welch t-test p = 0.96, Cohen's d ≈ 0 |
| Time on page | | | +3.1 s, p < 0.001, but small effect (d = 0.16) |
| Randomization check | | | χ² tests on device and customer type, p > 0.05 (groups balanced) |

### Recommendation

**Don't ship yet, keep testing.** The observed lift is encouraging but could be noise: the confidence interval includes zero and does not clear the 1.0 pp business threshold. A power analysis shows the test was **underpowered**: detecting a 1.0 pp lift from a 9.24% baseline with 80% power needs ~13,800 users per group (about 11 weeks of traffic), versus the 5,000 per group that were collected.

### What this analysis demonstrates

- **Experiment design:** hypotheses, one- vs two-tailed tests, randomization (balance) checks
- **Inference:** two-proportion z-test, chi-square, Welch's t-test, one-way ANOVA with Tukey HSD post-hoc
- **Uncertainty:** t-based and two-proportion confidence intervals, statistical vs practical significance, effect sizes (Cohen's d and h)
- **Power analysis** with `statsmodels` (required sample size, achieved power, test duration)
- **Experimentation pitfalls, shown by simulation:**
  - **Peeking:** stopping an A/A test at the first p < 0.05 raised the false-positive rate from **5.1% to 14.4%**
  - **Multiple comparisons:** tracking many metrics inflates false wins, and a **Bonferroni** correction brings the rate back to ~5%
- **Communication:** a 200-word, jargon-free memo to the VP of Product

![Peeking simulation](images/peeking_simulation.png)

---

## Statistics foundations

**Notebook:** [`ab_test_checkout_redesign.ipynb`](ab_test_checkout_redesign.ipynb): from descriptive statistics to A/B testing

- Descriptive stats and outlier detection (1.5 × IQR rule); when to report the median/IQR instead of the mean/SD
- Probability distributions: Normal (68-95-99.7 rule), Binomial, Poisson, checked with Monte Carlo simulation
- **Bayes' theorem** and the base-rate fallacy (fraud flags and medical tests)
- **Central Limit Theorem** demonstrated on skewed data
- What "95% confident" really means, shown by repeated sampling

![Central Limit Theorem](images/clt_sample_means.png)

---

## Data wrangling & data collection

| Notebook | What it covers |
|---|---|
| [`week_3.ipynb`](week_3.ipynb) | End-to-end cleaning of a messy e-commerce dataset ([`orders_raw.csv`](orders_raw.csv) → [`orders_clean.csv`](orders_clean.csv)): parsing currency strings, fixing inconsistent categories, imputing missing values, deduplication, merging with [`customers.csv`](customers.csv) and finding orphan records, pivot/melt reshaping, monthly revenue by category |
| [`week_4.ipynb`](week_4.ipynb) | **SQL with SQLite** (filtering, `JOIN`, `GROUP BY … HAVING`, parameterized queries to prevent SQL injection), **REST API** data collection (Open-Meteo weather), and **web scraping** with BeautifulSoup |
| [`pandasDataWrangling.ipynb`](pandasDataWrangling.ipynb) | Core pandas operations and handling missing data |
| [`week_2_Numpy.ipynb`](week_2_Numpy.ipynb) | Vectorized NumPy problems: filtering transactions, reshaping sensor data, matrix operations for revenue and weighted grades, solving linear systems |
| [`firstJob.ipynb`](firstJob.ipynb) | Linear regression with scikit-learn (ad spend vs sales, R² = 0.77) |
| [`week_1_intro.ipynb`](week_1_intro.ipynb) | Python and Jupyter environment setup |

![Monthly revenue by category](images/monthly_revenue_by_category.png)

---

## Tech stack

**Languages & tools:** Python, SQL (SQLite), Jupyter
**Libraries:** pandas, NumPy, SciPy, statsmodels, scikit-learn, Matplotlib, seaborn, requests, BeautifulSoup

## Run it locally

```bash
git clone https://github.com/Wambura001/data_science_labs.git
cd data_science_labs
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

## Author

**Sirincha Meshack Wambura** · Smart Computing, Kyungdong University
[GitHub](https://github.com/Wambura001)

## License

This project is licensed under the [MIT License](LICENSE).
