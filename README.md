# Landing page A/B test

**Recommendation: keep the old page.** The new page converted better, but not by enough to pay for its upkeep.

## The experiment
A fictional online shop tested a new landing page (shorter form, bigger product photos) against the old one, 1–21 September 2026, with visitors assigned at random. Conversion means an order placed in the same session. The data is synthetic, provided by VirtualWorks for internship practice.

- **H0:** the conversion rates are equal
- **H1:** the conversion rates differ (two-sided)
- **Significance level:** 0.05
- **Business threshold:** a lift of at least 1 percentage point

## Data cleaning

| Step | Rows removed | Rows left |
|---|---:|---:|
| Raw data | – | 120,995 |
| Exact duplicate rows | 75 | 120,920 |
| All rows of the 560 users seen in both groups | 1,120 | 119,800 |
| Group and page shown do not match | 1,172 | 118,628 |

Users in both groups may have seen both pages, so they were removed entirely. For mismatched rows, we can't be sure what the visitor saw. The final groups are balanced (sample ratio check, p = 0.848), with one row per user.

## Results

| Group | Page | Visitors | Conversions | Conversion rate |
|---|---|---:|---:|---:|
| Control | old_page | 59,281 | 7,095 | 11.97% |
| Treatment | new_page | 59,347 | 7,453 | 12.56% |

| Difference (new − old) | z | p-value | 95% confidence interval |
|---:|---:|---:|---:|
| +0.59 points | 3.10 | 0.0020 | +0.22 to +0.96 points |

**The p-value in simple words:** if the two pages really converted equally well, a gap at least this big (in either direction) would appear by chance only about 2 times in 1,000. It is not the probability that either hypothesis is true.

## Recommendation for the manager
The new page brought about 6 extra orders per 1,000 visitors, and that gain is unlikely to be just luck. You need at least 10 per 1,000 to justify maintaining it. The plausible range is about 2 to 10 per 1,000, and even its top end (9.6) falls short. **Keep the old page.**

If one of the two changes is cheap to keep on its own, test it separately, because this experiment can't tell which one helped. Fix the group/page tracking bug before the next test.

## Robustness
The conclusion is the same with the raw data (+0.53 points) and when keeping each cross-group user's first matched visit (+0.56). Both intervals stay above 0 and below 1. The weekly lifts were 0.30, 0.81 and 0.66 points (descriptive only).

## Run it
Put `landing_page_ab_test.csv` next to the notebook, then:

```bash
pip install -r requirements.txt
jupyter notebook ab_test_analysis.ipynb
```
