# Applied Econometrics: Wage Determination, Functional Specification, Classical Diagnostics & Serial Correlation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EconUttam/Applied-Econometrics-Analysis-of-Wage-Determination/blob/main/Applied_Econometrics_Analysis_of_Wage_Determination.ipynb)

## 📌 Project Overview
This repository contains an end-to-end applied econometric investigation into individual hourly wage determination and classical linear regression validation. Using Wooldridge's cross-sectional **`wage1`** dataset ($n = 526$ workers across 24 audited variables) as the primary empirical sample and Wooldridge's annual U.S. macroeconomic **`phillips`** dataset ($n = 56$, spanning 1948–2003) for supplementary serial correlation diagnostics, the study progresses systematically from data auditing and exploratory profiling to Ordinary Least Squares (OLS) estimation, functional-form comparison, classical Gauss–Markov residual diagnostics, and specification testing.

---

## 📊 Key Highlights & Empirical Findings
- **Robust Returns to Schooling**: In the baseline multiple linear OLS model, each additional year of education is associated with a **$+\$0.5551/\text{hr}$** higher wage ($\text{SE} = 0.0501$, $\text{HC1 SE} = 0.0626$, $p = 8.57 \times 10^{-26}$), virtually unchanged from the simple bivariate slope of $+\$0.5414/\text{hr}$[cite: 3, 4]. Under the preferred Mincerian semi-log specification, an extra year of schooling yields an implied **$+8.75\%$** wage premium ($\hat{\beta} = 0.0839$, $t = 11.98$, $p = 2.20 \times 10^{-29}$)[cite: 3, 4].
- **Experience & Employer Tenure**: Employer tenure adds **$+\$0.1388/\text{hr}$** ($+1.70\%$ in log wages, $p = 1.99 \times 10^{-8}$) per year[cite: 3, 4]. While potential experience is individually insignificant in linear levels ($p = 0.1201$), a joint Wald test confirms overwhelming joint significance of experience and tenure ($F(2, 519) = 35.21$, $p = 4.59 \times 10^{-15}$)[cite: 3, 4].
- **Conditional Gender Gap & Parallel Schooling Slopes**: Controlling for schooling, experience, tenure, marital status, and race, female workers earn **$-\$1.7424/\text{hr}$** less than comparable male workers ($p = 1.57 \times 10^{-10}$), corresponding to a **$-24.84\%$** conditional differential in the semi-log model ($\hat{\beta} = -0.2856$, $p = 9.59 \times 10^{-14}$)[cite: 3, 4]. Adding an education-by-gender interaction term (`educ × female`) yields an insignificant slope difference ($\hat{\beta} = -0.0069$, $p = 0.6088$), indicating that the gender gap acts as a parallel level shift rather than a difference in returns to education[cite: 3, 4].
- **Superiority of the Semi-Log Functional Form**: Transforming the dependent variable from `wage` to `log_wage` increases $R^2$ from **$0.3682$ to $0.4036$** (Adjusted $R^2$ from $0.3609$ to $0.3967$), lowers AIC from $2638.58$ to $569.01$, eliminates non-positive predicted wages, and directly addresses the functional-form misspecification flagged in the linear model by the Ramsey RESET test ($F = 15.17$, $p = 3.97 \times 10^{-7}$)[cite: 3, 4].
- **Heteroskedasticity & White HC1 Robust Inference**: Variance Inflation Factors confirm negligible multicollinearity ($\text{all VIF} \le 1.6084$)[cite: 3, 4]. However, both Breusch–Pagan–Godfrey ($\text{LM} = 44.21$, $p = 6.70 \times 10^{-8}$) and White ($\text{LM} = 73.85$, $p = 5.62 \times 10^{-7}$) tests strongly reject homoskedasticity, and Jarque–Bera confirms right-skewed non-normal residuals ($\text{JB} = 728.04$, $p = 8.11 \times 10^{-159}$)[cite: 3, 4]. Applying White HC1 robust standard errors shifts the marital wage premium ($+\$0.5566/\text{hr}$) from borderline insignificance (conventional $p = 0.0528$) to 5% significance ($\text{HC1 } p = 0.0323$)[cite: 3, 4].
- **Time-Series Serial Correlation (`phillips`)**: Estimating a static contemporaneous Phillips curve (`inf ~ unem`, $n = 56$) reveals severe positive serial correlation ($\text{Durbin–Watson} = 0.8015$; Breusch–Godfrey $\text{LM}(4) = 26.07$, $p = 3.06 \times 10^{-5}$; $F(4, 50) = 10.89$, $p = 1.99 \times 10^{-6}$), illustrating the breakdown of independent-error assumptions and the need for Newey–West HAC estimators or dynamic respecification[cite: 3, 4].

---

## 🧪 Summary of Estimated Models

| Model | Specification | Key Findings & Fit |
| :--- | :--- | :--- |
| **1. Simple OLS** | $\text{wage} = \beta_0 + \beta_1 \text{educ} + u$ | $\hat{\beta}_{\text{educ}} = +\$0.5414/\text{hr}$ ($p = 2.78 \times 10^{-22}$), $R^2 = 0.1648$, $F(1, 524) = 103.36$[cite: 3, 4] |
| **2. Multiple OLS (Levels)** | $\text{wage} = \beta_0 + \beta_1 \text{educ} + \beta_2 \text{exper} + \beta_3 \text{tenure} + \beta_4 \text{female} + \beta_5 \text{married} + \beta_6 \text{nonwhite} + u$ | $R^2 = 0.3682$, Adj. $R^2 = 0.3609$, $\text{AIC} = 2638.58$, $\text{RESET } F = 15.17$[cite: 3, 4] |
| **3. Semi-Log (Mincerian)** | $\ln(\text{wage}) = X\beta + u$ *(Preferred)* | $R^2 = 0.4036$, Adj. $R^2 = 0.3967$, $\text{AIC} = 569.01$, Joint Demographic $F(3, 519) = 25.41$[cite: 3, 4] |
| **4. Gender Interaction** | $\ln(\text{wage}) = X\beta + \beta_7 (\text{educ} \times \text{female}) + u$ | $\hat{\beta}_{\text{educ:female}} = -0.0069$ ($t = -0.5121$, $p = 0.6088$)[cite: 3, 4] |
| **5. Static Phillips Curve** | $\text{inf}_t = \alpha_0 + \alpha_1 \text{unem}_t + \varepsilon_t$ | $\text{DW} = 0.8015$, Breusch–Godfrey $\text{LM}(4) = 26.07$ ($p = 3.06 \times 10^{-5}$)[cite: 3, 4] |

---

## 📁 Repository Structure
```text
├── Applied_Econometrics_Analysis_of_Wage_Determination.ipynb  # Main Google Colab / Python analysis notebook
├── Applied_Econometrics_Project_Report.docx                   # Full publication-grade research report (Word)
├── Applied_Econometrics_Project_Report.pdf                    # Full research report (PDF for inline GitHub viewing)
├── Applied_Econometrics_Executive_Summary.docx                # 1-Page Executive Summary brief (Word)
├── Applied_Econometrics_Executive_Summary.pdf                 # 1-Page Executive Summary brief (PDF)
├── README.md                                                  # Project documentation
└── .gitignore                                                 # Git ignore file
