# DATA 603 Assignment 3: Regression Diagnostics and Logistic Regression in R

Checks whether linear regression models meet their assumptions, and builds logistic regression models to predict coronary heart disease and Titanic survival. Includes multicollinearity, constant variance, normality and influence diagnostics, a Box-Cox transformation, removal of high-leverage points, train/test evaluation, confusion matrices, ROC/AUC and likelihood-ratio tests.

Completed for DATA 603 in the Master of Data Science and Analytics program at the University of Calgary.

## Builds on earlier assignments

| Problem | Continues from |
|---|---|
| 1 Water usage | [Assignment 1: Multiple Regression and Model Selection](https://github.com/DawsonConlon/multiple-regression-model-selection), Case 1. That assignment built the model; this one checks its assumptions. |
| 2 Caregiver burden | [Assignment 2: Interaction Models and Variable Selection in R](https://github.com/DawsonConlon/Interaction-Models-and-Variable-Selection-in-R), Problem 4. That assignment selected the predictors; this one checks the assumptions and the effect of high-leverage points. |
| 3, 4 | New: logistic regression |

## What's covered

| Problem | Dataset | Question | Methods | Result |
|---|---|---|---|---|
| 1 | Plant water usage (`water.csv`) | Does the water usage interaction model meet the linear regression assumptions? | Pairwise correlations, VIF, Breusch-Pagan, Shapiro-Wilk, residual plots, Cook's distance, Box-Cox | Constant variance and linearity hold. Residuals are not normal, and Box-Cox (λ = 0.75) did not fix it |
| 2 | Caregiver burden (`KBI.csv`) | Does the caregiver burden model meet the assumptions, and how much do high-leverage points matter? | Shapiro-Wilk, Breusch-Pagan, VIF, leverage cut-off 3p/n, refit comparison | All assumptions hold. Removing 2 high-leverage points: adj. R² 0.4222 → 0.4300, RSE 15.25 → 15.19 |
| 3 | Western Collaborative Group Study (`CLEANEDWCGS`) | Which risk factors predict coronary heart disease (CHD)? | 70/30 stratified split, logistic regression, Wald tests (α = 0.1), confusion matrix at a 0.3 threshold, ROC/AUC | 6-predictor model, test accuracy 92.5%, **AUC = 0.916** |
| 4 | Titanic passengers (`titanic.csv`) | How did ticket class and sex affect survival? | Logistic regression, likelihood-ratio tests, interaction terms, AIC, ROC/AUC | Class × sex interaction model, AIC 810.1, **AUC = 0.833** |

Each problem states its hypotheses, reports the test statistic or p-value, and interprets the result in plain language.

## Problem walkthroughs

All tests use α = 0.05 unless stated otherwise. RSE is the residual standard error, in the response variable's units.

### Problem 1: Water usage model diagnostics

**Model checked:** the final interaction model from Assignment 1 (249 months of data).

$$
\widehat{\text{USAGE}} = 12.43 - 0.00253X_{\text{PROD}} - 0.00474X_{\text{TEMP}} - 0.2151X_{\text{HOUR}} + 0.00114X_{\text{PROD}}X_{\text{TEMP}} + 0.000787X_{\text{PROD}}X_{\text{HOUR}}
$$

| Adj. R² | RSE | F-statistic |
|---|---|---|
| 0.9647 | 0.9866 | 1357 on 5 and 243 df |

**Method and results:**

| Assumption | Check | Result | Holds? |
|---|---|---|---|
| Multicollinearity | Pairwise correlations and VIF | No predictor pair has \|r\| > 0.8 (largest: PROD and HOUR, r = −0.608). VIFs above 5 for PROD (10.66), PROD × TEMP (7.44) and HOUR (5.45) are expected, because these terms appear in the interactions | ✅ |
| Constant variance | Breusch-Pagan test and residual plot | p = 0.848 | ✅ |
| Normality | Shapiro-Wilk test, histogram and Q-Q plot | W = 0.677, p ≈ 0. The Q-Q plot shows heavy tails | ❌ |
| Linearity | Residuals vs fitted values | Smoothed line is approximately flat | ✅ |
| Influential points | Cook's distance > 1 and residuals vs leverage plot | No points above 1. The largest is 0.298 (observation 163) | ✅ |

**Remedy:** a Box-Cox transformation chose λ = 0.75, so the response became (USAGE^0.75 − 1) / 0.75. After refitting:
- Constant variance still holds (Breusch-Pagan p = 0.908).
- Normality still fails (Shapiro-Wilk W = 0.725, p ≈ 0).

**Conclusion:** the original model is kept. The only remaining concern is non-normal residuals, which the transformation did not fix.

### Problem 2: Caregiver burden diagnostics and leverage

**Model checked:** the final model from Assignment 2, Problem 4 (100 caregivers).

$$
\widehat{\text{BURDEN}} = 115.539 + 0.122X_{\text{CGDUR}} + 0.566X_{\text{MEM}} - 0.492X_{\text{SOCIALSU}}
$$

| Adj. R² | RSE | F-statistic |
|---|---|---|
| 0.4222 | 15.25 | 25.12 on 3 and 96 df |

**Method:**

1. Checked the assumptions. All of them hold:

   | Assumption | Check | Result |
   |---|---|---|
   | Normality | Shapiro-Wilk test | p = 0.272 ✅ |
   | Constant variance | Breusch-Pagan test | p = 0.568 ✅ |
   | Multicollinearity | VIF | All VIFs below 1.05 ✅ |
   | Linearity | Pairwise plot | No violation seen ✅ |

2. Flagged high-leverage points using the cut-off 3p/n = 3(4)/100 = 0.12. Two observations were above it: 58 (leverage 0.153) and 71 (leverage 0.235).
3. Removed those two points and refit the model on the remaining 98 observations.

**Final model (high-leverage points removed):**

$$
\widehat{\text{BURDEN}} = 115.057 + 0.162X_{\text{CGDUR}} + 0.558X_{\text{MEM}} - 0.494X_{\text{SOCIALSU}}
$$

| Model | n | Adj. R² | RSE | CGDUR p-value | Breusch-Pagan p | Shapiro-Wilk p |
|---|---|---|---|---|---|---|
| Original | 100 | 0.4222 | 15.25 | 0.064 | 0.568 | 0.272 |
| **Leverage points removed** | 98 | **0.4300** | **15.19** | **0.035** | 0.670 | 0.481 |

Removing the two points slightly improved the fit, and CGDUR became significant at α = 0.05. High leverage alone does not make a point a response outlier, so this comparison shows how sensitive the model is to those points; it is not a reason to delete them.

### Problem 3: Coronary heart disease risk (WCGS)

**Setup:** 3,142 men aged 39 to 59, of whom 257 (8.2%) had a CHD event. The data was split 70/30 with stratified sampling (`caTools::sample.split`, seed 123). That gives 2,199 training and 943 test observations, with the same CHD rate in each.

**Initial model:** logistic regression on the training set with all 8 predictors, using a significance level of α = 0.1.

$$
\text{logit}(\hat{p}) = \beta_0 + \beta_1\text{age} + \beta_2\text{sbp} + \beta_3\text{dbp} + \beta_4\text{chol} + \beta_5\text{ncigs} + \beta_6\text{time} + \beta_7\text{bmi} + \beta_8\text{dibpat}_1
$$

| Residual deviance | AIC |
|---|---|
| 879.90 on 2190 df | 897.90 |

**Method:**

1. Dropped the two predictors with p > 0.1: diastolic blood pressure (`dbp`, p = 0.464) and BMI (`bmi`, p = 0.159).
2. Refit the model on the training set. All remaining predictors are significant at α = 0.1.
3. Predicted CHD risk for a 44-year-old non-smoking man with Type A behaviour, SBP 150 mm Hg, cholesterol 300 mg/100 ml and 1,050 days of follow-up: **p̂ = 0.544**.
4. Classified the test set with a 0.3 probability threshold and built a confusion matrix.
5. Plotted the ROC curve from the predicted probabilities and calculated AUC.

**Final model:**

$$
\begin{aligned}
\text{logit}(\hat{p}) = \ln\left(\frac{\hat{p}}{1-\hat{p}}\right) = {} & -6.5711 + 0.0634\,\text{age} + 0.0115\,\text{sbp} + 0.0109\,\text{chol} \\
& + 0.0114\,\text{ncigs} - 0.00145\,\text{time} + 0.4792\,\text{dibpat}_1
\end{aligned}
$$

$$
\hat{p} = \frac{e^{\text{logit}(\hat{p})}}{1 + e^{\text{logit}(\hat{p})}}
$$

| Residual deviance | AIC | Test accuracy | Test AUC |
|---|---|---|---|
| 882.04 on 2192 df | **896.04** | **92.5%** | **0.916** |

**Test-set confusion matrix (threshold 0.3):**

| | Actual: no CHD | Actual: CHD |
|---|---|---|
| **Predicted: no CHD** | 837 | 42 |
| **Predicted: CHD** | 29 | 35 |

The model correctly classified 872 of 943 test patients (misclassification rate 7.5%). It caught 35 of the 77 CHD cases (sensitivity 45.5%) and correctly cleared 837 of 866 patients without CHD (specificity 96.7%). An AUC of 0.916 means the model ranks a randomly chosen CHD patient above a randomly chosen non-CHD patient 91.6% of the time.

### Problem 4: Titanic survival

**Initial model:** logistic regression for survival using ticket class, sex and age (891 passengers). Class 1 and female are the reference categories.

$$
\text{logit}(\hat{p}) = 2.1687 - 0.8450X_{\text{Pclass2}} - 1.9152X_{\text{Pclass3}} - 2.6464X_{\text{male}} + 0.0045X_{\text{Age}}
$$

| Residual deviance | AIC |
|---|---|
| 826.34 on 886 df | 836.34 |

**Method:**

1. The Wald tests showed class and sex were significant, but age was not (p = 0.460).
2. A likelihood-ratio test confirmed age could be dropped (deviance difference 0.546 on 1 df, p = 0.460).
3. The class + sex model had AIC 834.89 and AUC 0.833.
4. Added a class × sex interaction while keeping both main effects. A likelihood-ratio test showed it was significant (deviance difference 28.79 on 2 df, p < 0.001), so it was kept.
5. Predicted survival for a 35-year-old man with a third-class ticket: **p̂ = 0.135**. Age is not in the model, so this is the survival rate for all third-class men.

**Final model:**

$$
\begin{aligned}
\text{logit}(\hat{p}) = {} & 3.4122 - 0.9555X_{\text{Pclass2}} - 3.4122X_{\text{Pclass3}} - 3.9494X_{\text{male}} \\
& - 0.1850X_{\text{Pclass2}}X_{\text{male}} + 2.0958X_{\text{Pclass3}}X_{\text{male}}
\end{aligned}
$$

| Model | Residual deviance | AIC | AUC |
|---|---|---|---|
| Class + sex | 826.89 on 887 df | 834.89 | 0.833 |
| **Class × sex interaction** | **798.10 on 885 df** | **810.10** | **0.833** |

The interaction lowered AIC by about 25, but AUC barely changed. Both models rank passengers in almost the same order. The interaction mainly improves the probability estimates for each group.

**Predicted survival by group (final model):**

| Class | Sex | Logit | Odds | Probability |
|---|---|---|---|---|
| 1st | Female | 3.412 | 30.33 | 0.968 |
| 2nd | Female | 2.457 | 11.67 | 0.921 |
| 3rd | Female | 0.000 | 1.00 | 0.500 |
| 1st | Male | −0.537 | 0.58 | 0.369 |
| 2nd | Male | −1.678 | 0.19 | 0.157 |
| 3rd | Male | −1.854 | 0.16 | 0.135 |

**Logistic regression assumptions:**
- **Multicollinearity:** checked with VIF. Only the class 3 × male interaction is above 5, which is expected for an interaction term.
- **Linearity in the logit:** not needed. Every retained predictor is categorical, and age, the only continuous predictor, was dropped.

## Appendix: Variable definitions

### Problem 1: Water usage

249 months of plant data.

| Variable | Role | Type | Description | In model |
|---|---|---|---|---|
| `USAGE` | Response | Quantitative | Monthly water usage rate (gallons/minute) | – |
| `PROD` | Predictor | Quantitative | Monthly amount of production | ✅ |
| `TEMP` | Predictor | Quantitative | Average monthly temperature (degrees Celsius) | ✅ |
| `HOUR` | Predictor | Quantitative | Number of hours shut down for maintenance | ✅ |
| `DAYS` | Predictor | Quantitative | Number of operating days in the month | ❌ (dropped in Assignment 1) |

### Problem 2: Caregiver burden

100 family caregivers in Korea of older adults with dementia. Only the variables in the model are listed. See the [Assignment 2 appendix](https://github.com/DawsonConlon/Interaction-Models-and-Variable-Selection-in-R#appendix-variable-definitions) for the full set.

| Variable | Role | Type | Description | In model |
|---|---|---|---|---|
| `BURDEN` | Response | Quantitative | Caregiver burden on the Korean Burden Inventory (28–140, higher = more burden) | – |
| `CGDUR` | Predictor | Quantitative | Duration of caregiving (months) | ✅ |
| `MEM` | Predictor | Quantitative | Memory and behavioural problems (higher = more problems) | ✅ |
| `SOCIALSU` | Predictor | Quantitative | Perceived social support (25–175, higher = more support) | ✅ |

### Problem 3: Western Collaborative Group Study

3,142 men aged 39 to 59 from 10 California companies, recruited 1960–1961.

| Variable | Role | Type | Description | In final model |
|---|---|---|---|---|
| `chd` | Response | Binary | Coronary heart disease event (0 = none, 1 = yes) | – |
| `ID` | Identifier | – | Subject ID | ❌ (excluded) |
| `age` | Predictor | Quantitative | Age (years) | ✅ |
| `sbp` | Predictor | Quantitative | Systolic blood pressure (mm Hg) | ✅ |
| `dbp` | Predictor | Quantitative | Diastolic blood pressure (mm Hg) | ❌ |
| `chol` | Predictor | Quantitative | Cholesterol (mg/100 ml) | ✅ |
| `ncigs` | Predictor | Quantitative | Smoking (cigarettes/day) | ✅ |
| `dibpat` | Predictor | Binary | Behaviour pattern (0 = Type B, 1 = Type A). Treated as categorical | ✅ |
| `time` | Predictor | Quantitative | Observation (follow-up) time (days) | ✅ |
| `bmi` | Predictor | Quantitative | Body mass index | ❌ |

### Problem 4: Titanic passengers

891 passengers.

| Variable | Role | Type | Description | In final model |
|---|---|---|---|---|
| `Survived` | Response | Binary | Survival (0 = no, 1 = yes) | – |
| `PassengerId` | Identifier | – | Unique passenger identifier | ❌ (excluded) |
| `Name` | Identifier | – | Passenger name | ❌ (excluded) |
| `Pclass` | Predictor | Categorical (1, 2, 3) | Ticket class. Class 1 is the reference category | ✅ |
| `Sex` | Predictor | Categorical | Sex (female or male). Female is the reference category | ✅ |
| `Age` | Predictor | Quantitative | Age (years) | ❌ |

## Files

| File | Description |
|---|---|
| `Assigment_3.Rmd` | R Markdown source: code, hypothesis tests and written answers |
| `assign_3_handin.pdf` | Knitted PDF as submitted |

## Reproduce it

You need R (RStudio recommended) and a LaTeX distribution such as TinyTeX to knit to PDF.

1. Install the packages:

   ```r
   install.packages(c("ggplot2", "GGally", "car", "lmtest", "mctest", "MASS", "caTools", "pROC", "rmarkdown", "tinytex"))
   tinytex::install_tinytex()  # skip if you already have LaTeX
   ```

2. Knit the document:

   ```r
   rmarkdown::render("Assigment_3.Rmd")
   ```

The datasets load from public URLs inside the `.Rmd`, so no local data files are needed. Knitting requires an internet connection. Problem 3 uses `set.seed(123)`, so the train/test split is the same every time.

## Author

Dawson Conlon · [GitHub](https://github.com/DawsonConlon) · [Portfolio](https://dawsonconlon.github.io)
