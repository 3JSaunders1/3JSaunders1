# Hi all, my name is John 👋

**Data Scientist** working on causal inference, experimentation, and machine learning, with a background in forecasting and credit risk modeling.

- Currently developing challenger credit risk models and validating banks' CECL models at a public accounting firm
- Previously a Senior Research Associate at the **Federal Reserve Bank of Boston**, building forecasting and nowcasting models for monetary policy

I care about models that hold up in the real world: validated against benchmarks, checked for hidden bias, monitored for drift, and engineered to be reproducible.

---

## Projects

### 🧪 [A/B Testing & Causal Experimentation Lab](https://github.com/3JSaunders1/ab_testing_causal_experimentation_lab)
An end-to-end experimentation pipeline on Criteo's **14-million-user** randomized advertising experiment.
- Power analysis, sample ratio mismatch checks, lift with confidence intervals, sequential testing (mSPRT), and Bayesian ship decisions
- **Caught confounded randomization** with a propensity diagnostic (z = 12.4) and corrected it with cross-fitted doubly robust estimation: the true ad lift was +0.76 points, not the raw +1.01
- X-learner uplift models: targeting the **top 20% of users captures 86%** of incremental visits, 4.3x random
- Instrumental variables to measure the effect of actually seeing an ad, removing a selection bias of about a third
- Interactive Streamlit dashboard, DuckDB, 75 tests in CI

### 🔗 [Credit Risk Platform](https://github.com/3JSaunders1/credit-risk-platform)
An integrated stress-testing platform linking my two credit projects: macroeconomic scenarios flow through loan-level PDs into portfolio expected losses (PD × LGD × EAD).
- Stressed losses for a **$3.62B, 283,000-loan portfolio**, from $238.6M at baseline to $322.2M under a severe recession
- **Data contracts** and **enforced temporal integrity** (no look-ahead), validated end to end
- The portfolio's actual 2015 loss lands almost exactly on the Adverse scenario
- Streamlit dashboard, Docker, 18 tests in CI

### 📉 [Credit Default Prediction Model](https://github.com/3JSaunders1/credit-default-model)
A bank-style probability of default and expected loss model on ~590,000 Lending Club loans.
- Logistic regression, XGBoost, monotonic XGBoost, and a WoE scorecard, validated **out of time**
- Found **concept drift that input monitoring missed:** stable inputs (PSI 0.001), failing calibration
- Expected loss validated against **$274M of realized losses**, with the gap traced to default frequency
- SQL and PySpark pipelines reconciled across 1M+ loans, Docker, logging, 49 tests in CI

### 🌐 [Macro-Driven Credit Risk Lab](https://github.com/3JSaunders1/macro-credit-risk-lab)
A macro stress-testing platform: five forecasting models feeding a dynamic credit loss model.
- VAR, Cholesky and sign-restricted SVARs, a Minnesota-prior **Bayesian VAR**, and local projections
- Backtested out of sample against a random walk, with Diebold-Mariano tests
- Dynamic loss model validated through **2008 and COVID**; eight model errors found and corrected in review
- FastAPI service, Streamlit dashboard, Docker Compose, 67 tests in CI

---

## Tools

**Languages and data:** Python · SQL · R · PySpark · DuckDB · pandas · NumPy
**Modeling:** scikit-learn · XGBoost · statsmodels · SciPy · SHAP
**Causal inference and experimentation:** A/B testing · CUPED · uplift modeling · doubly robust estimation · instrumental variables · Bayesian inference
**Engineering:** Docker · FastAPI · Streamlit · Plotly · pytest · GitHub Actions · Make · Git

---

## Connect
Please feel free to reach out on LinkedIn! 
💼 [LinkedIn](https://www.linkedin.com/in/john-saunders-03a650260/)

I am open to data science roles in experimentation, causal inference, forecasting, and machine learning. Feel free to reach out.
