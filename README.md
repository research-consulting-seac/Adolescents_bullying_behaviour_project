# Adolescent Bullying Behaviour in Uttar Pradesh and Bihar

**A quantitative social science research portfolio project by Social Evidence and Consulting (SEAC)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![STATA](https://img.shields.io/badge/Analysis-STATA-orange.svg)](https://www.stata.com/)

This project examines the factors associated with bullying behaviour among adolescents in Uttar Pradesh and Bihar, India. It combines secondary survey data, STATA-based statistical analysis and gender-specific modelling to identify patterns relevant to research, policy and intervention planning.

The complete findings are presented in the [Bullying Research Report](Bullying%20report.pdf).

---

## Table of Contents

- [Research Context](#research-context)
- [Research Objective](#research-objective)
- [Data Source](#data-source)
- [Methodology](#methodology)
- [Analytical Workflow](#analytical-workflow)
- [Key Findings](#key-findings)
- [Interpretation and Implications](#interpretation-and-implications)
- [Repository Structure](#repository-structure)
- [Tools and Technologies](#tools-and-technologies)
- [Limitations](#limitations)
- [About Social Evidence and Consulting](#about-social-evidence-and-consulting)
- [Contact and Collaboration](#contact-and-collaboration)

---

## Research Context

Adolescent bullying is a significant social and public-health concern because it may affect interpersonal relationships, educational environments and wellbeing. Understanding whether bullying is associated with family dynamics, mental health, educational aspirations, physical activity, social mobility or community integration can help researchers and practitioners develop more targeted prevention strategies.

This project focuses on adolescents in two Indian states: **Uttar Pradesh** and **Bihar**. The analysis distinguishes male and female respondents because the report identifies both shared and gender-specific patterns.

## Research Objective

The primary aim of the project was to examine the factors associated with adolescents engaging in bullying behaviour using UDAYA survey data.

The project sought to:

- Estimate descriptive patterns in reported bullying behaviour.
- Compare bullying-related patterns across age, sex and residence.
- Examine associations with family environment, parental violence, role models and educational aspirations.
- Assess the relationship with depression, physical activity, substance use and social participation.
- Develop separate multivariate logistic regression models for male and female adolescents.
- Identify statistically supported factors that may inform intervention design.

## Data Source

The project uses data from the **Understanding the Lives of Adolescents and Young Adults (UDAYA)** survey, conducted by the Population Council of India.

According to the research report, the project combines:

- **UDAYA Wave 1 data**
- **UDAYA Wave 2 data**

The public dataset is available through the [Harvard Dataverse](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/ZJPKW5).

> The dataset files are not currently included in this repository. The present package documents the transformation and analysis scripts and provides the final research report.

### Dataset and Analysis Scale

| Component | Information reported in the project |
|---|---|
| Geographic scope | Uttar Pradesh and Bihar, India |
| Initial analytical scope | More than 16,000 participants for the preliminary analysis |
| Complete-case modelling sample | Approximately 1,549 male and 3,306 female respondents |
| Data source | UDAYA, Population Council of India |
| Statistical software | STATA 15 |

The approximately 4,600 complete-case observations in the multivariate models should not be assumed to represent the full descriptive sample.

## Methodology

### Research Approach

The project applies a quantitative, secondary-data analysis approach. It begins with descriptive comparison and proceeds to multivariate logistic regression to examine associations between selected variables and reported bullying behaviour.

The outcome variable in the scripts is `bullied_someone`, constructed from the UDAYA bullying item:

- **1 = Yes**
- **0 = No**

### Data Preparation

The STATA cleaning script [01_data_cleaning.do](01_data_cleaning.do) defines derived variables for:

- Age groups
- School attendance
- Mother's education
- Parental hurt
- Sharing personal matters with parents
- Acceptance of violence as a family norm
- Role models
- Number and frequency of meeting friends
- Physical activity
- Substance abuse
- Educational aspirations
- Depression indicators
- Media and mobile use
- Dating/relationship status

The script also recodes values that indicate missing or non-response categories in the source variables.

### Statistical Methods

The analysis uses the following procedures:

1. Recoding and variable creation in STATA.
2. Descriptive tabulation and comparison of bullying prevalence.
3. Factor analysis and PHQ-9-based depression assessment.
4. Principal component analysis (PCA) for social inclusivity and mobility indices.
5. Comparison of index scores across bullying groups.
6. Separate multivariate logistic regressions for male and female respondents.
7. Odds ratios with confidence intervals and p-values.
8. ROC analysis and model discrimination assessment.

### Depression Measure

The cleaning script recreates a depression score from nine PHQ-9-style items. These items cover sleep, fatigue, appetite, concentration, interest, self-worth, movement and suicidal thoughts. A binary depression variable is created using a score threshold of **10 or more**.

The advanced analysis script additionally uses:

- **Promax-rotated factor analysis** to derive a depression factor score.
- **PCA** to construct social inclusivity and mobility indices.

## Analytical Workflow

1. **Prepare the source data**  
   Recode outcome, demographic and behavioural variables and define missing-value conventions.

2. **Create analysis variables**  
   Derive age groups, bullying status, education, family environment, depression and social indicators.

3. **Conduct preliminary analysis**  
   Compare prevalence by gender, age and residence.

4. **Construct composite measures**  
   Use factor analysis/PCA for depression and social indicators where documented.

5. **Compare groups**  
   Examine mean differences in composite scores between adolescents who reported bullying someone and those who did not.

6. **Estimate logistic regressions**  
   Run separate gender-specific models and estimate odds ratios.

7. **Assess model performance**  
   Review ROC/AUC measures and model outputs.

8. **Interpret and communicate findings**  
   Present the results, model limitations and implications in the final report.

The cleaning and transformation procedures are implemented in [01_data_cleaning.do](01_data_cleaning.do). Factor/PCA procedures, group comparisons and final models are implemented in [05_advanced_analysis_tools.do](05_advanced_analysis_tools.do).

## Key Findings

The following findings are reported in the research report and should be interpreted as associations in a secondary, cross-sectional analysis.

### Descriptive Patterns

- **Boys:** approximately **20.03%** reported bullying behaviour.
- **Girls:** approximately **11.33%** reported bullying behaviour.
- **Adolescents under 14:** approximately **26.70%** reported bullying behaviour.
- **Rural adolescents:** approximately **14.63%** reported bullying behaviour.
- **Urban adolescents:** approximately **12.42%** reported bullying behaviour.

### Factors in the Multivariate Models

| Factor | Male cohort | Female cohort | Interpretation |
|---|---:|---:|---|
| Rural residence | OR 1.57 | OR 1.24 | Rural residence was statistically significant for males in the adjusted model. |
| No parental hurt, relative to reported hurt | OR 0.47 | OR 0.46 | Not being hurt by parents was associated with lower odds of bullying. |
| Family does not accept violence as normal | OR 0.60 | OR 0.46 | Lower odds of bullying were observed where violence was not accepted as a family norm. |
| No physical activity involvement, relative to involvement | OR 0.40 | OR 0.62 | Associations varied by gender; the report cautions against simplistic conclusions and proposes reform rather than avoidance of physical activity. |
| No role model, relative to having a role model | OR 0.93 | OR 0.63 | Having a role model was associated with lower odds among females. |
| Higher educational aspirations | OR 0.77 | OR 0.69 | Higher aspirations were associated with lower odds in females. |
| Depression indicator | OR 1.23 | OR 1.98 | Depression was statistically associated with higher odds of bullying among females. |
| Mobility score | OR 1.38 | OR 0.85 | Higher mobility was associated with higher odds among males and lower odds among females. |

These are odds ratios from the final logistic regression tables. They do not represent percentage changes in probability.

The report also documents:

- A **mobility PCA index** that explains approximately **72.5%** of the variation in its three indicators.
- **Pseudo R-squared values** of approximately **0.086** for males and **0.099** for females.
- A reported **AUC of approximately 0.70**, indicating modest-to-acceptable model discrimination rather than perfect prediction.

## Interpretation and Implications

The project suggests that adolescent bullying may be associated with a combination of family, educational, health and social factors rather than a single cause.

Consistent with the report, relevant intervention themes include:

- Reducing violence in parenting and family socialisation.
- Connecting family and school-based prevention efforts.
- Providing safe, supervised and non-aggressive forms of physical activity.
- Including role models and aspirations in youth engagement programmes.
- Providing age-appropriate mental-health screening and support, especially for adolescent girls.
- Designing gender-sensitive interventions.
- Considering rural and community-context differences.

These implications are hypotheses for further research and programme design. The reported associations do not establish that any intervention will produce the stated effects.

## Repository Structure

| File | Purpose |
|---|---|
| [README.md](README.md) | Project overview and portfolio documentation |
| [01_data_cleaning.do](01_data_cleaning.do) | STATA variable recoding, renaming and derived-variable creation |
| [05_advanced_analysis_tools.do](05_advanced_analysis_tools.do) | Factor/PCA analysis, group comparisons and gender-specific logistic regression |
| [Bullying report.pdf](Bullying%20report.pdf) | Final report with executive summary, results, tables and recommendations |
| [LICENSE](LICENSE) | MIT licence |

## Tools and Technologies

- **STATA 15** for data preparation, factor/PCA analysis and logistic regression
- **QGIS** for the geographic visualisation presented in the report
- **PDF** for final report communication

The STATA scripts contain the documented analytical transformations and model specifications. UDAYA source data and generated `.dta` or `.log` files are not included in the repository.

## Limitations

- The analysis uses secondary survey data and cannot establish temporal or causal relationships.
- The report uses both waves of UDAYA data but does not provide a full reproducible data-processing or weighting workflow in this repository.
- The final logistic models use listwise deletion, resulting in a smaller complete-case sample than the preliminary descriptive analysis.
- Survey responses may be affected by recall, comprehension and social-desirability bias.
- The repository does not include the source dataset, variable dictionary or complete STATA output/log files needed for independent replication.
- Composite indices and binary depression coding require careful validation before use in future research.
- AUC and pseudo R-squared values describe model performance or fit and should not be interpreted as evidence that bullying behaviour is predictable at the individual level.
- Findings should be restricted to the surveyed population and design context rather than generalised to all adolescents in Uttar Pradesh or Bihar.

## About Social Evidence and Consulting

**Social Evidence and Consulting (SEAC)** is an emerging, independently led research consultancy focused on social science research, quantitative analysis and evidence-based insights.

SEAC's intended areas of work include:

- Quantitative data analysis
- Research methodology and research design
- Statistical analysis using STATA
- Research report writing and interpretation
- Survey design and questionnaire development
- Research assistance across social science and development contexts

This project demonstrates SEAC's approach to data preparation, quantitative modelling, statistical interpretation and professional research reporting.

## Contact and Collaboration

The project is open to engagement from academic researchers, PhD and independent scholars, research institutions, NGOs and organisations seeking evidence-based analysis.

- **Email:** [sea.consulting02@gmail.com](mailto:sea.consulting02@gmail.com)
- **Instagram:** [@research_consulting_seac](https://www.instagram.com/research_consulting_seac/)

For project discussions or research consultancy enquiries, please contact SEAC by email or through the SEAC Instagram profile.

---

*This repository presents an independent analytical project and does not claim that the findings establish causation or represent the full diversity of adolescent experiences across India.*
