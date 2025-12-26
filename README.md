# Student Re-Enrollment Funnel Analysis & Equity Audit

A comprehensive data-first analysis examining re-enrollment patterns and intervention effectiveness for stopped-out college students, inspired by ReUp Education's mission to help students complete their degrees.

## Project Overview

This analysis uses synthetic data (modeled after real higher education patterns) to answer key questions:

1. **Where do students drop off in the re-enrollment funnel?**
2. **Which factors correlate most strongly with re-enrollment?**
3. **Which outreach interventions appear most effective?**
4. **Are there equity gaps in outcomes across student groups?**

## Analysis Components

- **Synthetic Dataset Generation**: 4,000 stopped-out students with realistic distributions
- **Exploratory Data Analysis**: Summary statistics, correlations, and data quality checks
- **Re-Enrollment Funnel Analysis**: Identification of drop-off points and conversion rates
- **Statistical Analysis**: Logistic regression with odds ratios and confidence intervals
- **Intervention Effectiveness**: Lift analysis comparing intervention types and outreach channels
- **Equity Audit**: Examination of outcomes across student groups with ethical considerations
- **Executive Summary**: Actionable recommendations for non-technical stakeholders

## Key Features

- Data-first approach (not ML-heavy)
- Interpretable statistical analysis
- Clear visualizations and explanations
- Ethical considerations and equity focus
- Mission-driven, impact-oriented insights

## Requirements

Install dependencies with:

```bash
pip install -r requirements.txt
```

Required packages:
- pandas
- numpy
- matplotlib
- seaborn
- scipy
- scikit-learn
- statsmodels (recommended for proper statistical inference)
- jupyter

## Usage

Open the Jupyter notebook `re_enrollment_analysis.ipynb` and run all cells. The analysis generates:

- Synthetic dataset with realistic patterns
- Comprehensive visualizations
- Statistical models with interpretable results
- Equity audit findings
- Executive summary with recommendations

## Note on Data

This project uses **synthetic data** generated based on public higher education patterns. It does not contain real student information. In a real-world application, proper data privacy and consent protocols must be followed.

## License

This project is for educational and analytical purposes.

