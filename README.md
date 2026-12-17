# Age and Gender Distortion in Online Media and Language Models

A partial reproduction of the analysis in *"Age and gender distortion in online media and large language models"* (Guilbeault, Delecourt & Desikan, Nature 646, 2025, [doi:10.1038/s41586-025-09581-z](https://doi.org/10.1038/s41586-025-09581-z)), using the GPT-2 Large word-embedding dimensions and the data of the paper's online experiment.

This was the second assignment of the course *Python for Analytics and AI* (MSc in Business Analytics, Athens University of Economics and Business).

## Research questions

1. Do language models associate women with youth and men with older ages across occupations and social categories?
2. Does Googling images of occupations (instead of unrelated items) change people's age estimates, and does it do so differently for female and male images?

## Data

| File | Description |
|---|---|
| `data/GPT2-large-dimensions.csv` | 3,495 occupational and social categories, each with age and gender association scores (several extraction methods) from GPT-2 Large |
| `data/experiment_control.csv` | Control condition of the online experiment: participants estimate the average age of occupations after searching for unrelated images |
| `data/experiment_treatment.csv` | Treatment condition: participants estimate ages after searching for images of the occupation (female or male images) |

The files were provided as course material and come from the study's replication data. Please refer to the paper for the original data availability statement and terms of use.

## Analysis

| Step | Method | Main result |
|---|---|---|
| Q1 | Pearson correlation of `age_norm_main` and `gender_norm_main` (pingouin) | r = 0.87, n = 3,495, p < 0.001 |
| Q2 | Correlation heatmaps of all age and gender measures (seaborn) | Strong positive correlations across all extraction methods |
| Q3 | OLS: age association on gender association | Slope about 0.75, R² = 0.761 |
| Q4 | Scatter plot with regression line (plotnine) and interactive version (Altair) | High-status categories skew male and old, entry-level ones skew female and young. The largest outliers are in-law family terms (brother-in-law, father-in-law, ...) |
| Q5 | Density plot and t-tests, treatment vs control | Female vs male images: -5.46 years (t = -19.26). Female vs control: -1.75 years. Male vs control: +0.64 years |
| Q6 | OLS with condition, gender, category and subject | Image condition: -4.78 years, female images: -2.20 years, R² = 0.586 |
| Q7 | Predicted ages and residuals by condition and gender | Estimates move further apart after seeing images |
| Q8 | Two-way ANOVA (Sum encoding), without and with category and subject | Without covariates the condition effect is not significant (p = 0.066). With category and subject it is significant (p < 0.001) and so is the condition x gender interaction (p = 0.007) |

The commentary inside the notebook discusses each result in detail.

## Figures

The notebook saves its figures to `figures/`:

- `heatmaps.svg`
- `scatter_plot.svg`
- `interactive_regression_scatter_plot.html` (open in a browser to hover over individual categories)
- `density_plot.svg`
- `pointplots.svg`

## How to run

```bash
git clone https://github.com/akisnt/age-gender-distortion-gpt2.git
cd age-gender-distortion-gpt2
pip install -r requirements.txt
jupyter notebook age_gender_distortion_assignment.ipynb
```

Run the notebook from the repository root so the relative `data/` and `figures/` paths resolve. The notebook was executed end to end with pandas 3.0, statsmodels 0.15, pingouin 0.7, plotnine 0.15 and Altair 6.4.

## Tools

Python, pandas, NumPy, SciPy, statsmodels, pingouin, seaborn, Matplotlib, plotnine, Altair.

## Reference

Guilbeault, D., Delecourt, S. & Desikan, B. S. Age and gender distortion in online media and large language models. *Nature* 646 (2025). https://doi.org/10.1038/s41586-025-09581-z
