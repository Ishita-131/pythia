# Pythia

**Financial forecasting with explainable AI for corporate finance teams.**

Pythia (titled *Financial Forecasting Analytics* in the app) forecasts revenue and other financial KPIs from historical data and explains every prediction, so finance teams can see not just *what* the forecast is, but *why*. I built it as my final-year project at Queen Mary University of London, where I graduated with First Class Honours.

> **This is a showcase repository.** The source code is private. I'm happy to walk through the code and design decisions in an interview.

## Highlights

- **Four forecasting models, compared side by side:** ARIMA (SARIMAX), an LSTM neural network, Random Forest and Ridge regression
- **Explainability for every model:** feature importance, prediction waterfalls, confidence bands, counterfactual what-if analysis, model cards and a transparency scorecard
- **Anomaly detection** with severity ratings and expected-vs-actual analysis
- **Scenario planning:** optimistic, pessimistic, baseline and custom what-if scenarios
- **Multi-KPI tracking:** revenue, expenses, profit, cash flow and operating margin, with correlation analysis
- **Automated insights:** risk scores, alerts and recommendations generated from each forecast
- **Enterprise sign-in:** Google and Microsoft single sign-on (OAuth 2.0) with JWT sessions
- **Collaboration:** threaded comments, tags, saved analyses and sharing between users
- **Reporting:** PDF reports plus Excel and CSV export
- **Light and dark themes**

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="01-overview.png" alt="Dashboard with a plain-English guide to each forecasting model"><p align="center"><b>Dashboard and plain-English model guide</b></p></td>
    <td width="50%"><img src="02-model-comparison.png" alt="Six-month forecasts from all four models compared on one chart"><p align="center"><b>Four models compared side by side</b></p></td>
  </tr>
  <tr>
    <td width="50%"><img src="03-scenario-planning.png" alt="Optimistic, baseline, pessimistic and custom revenue scenarios"><p align="center"><b>What-if scenario planning</b></p></td>
    <td width="50%"><img src="04-anomaly-detection.png" alt="Expected versus actual revenue with anomalies highlighted"><p align="center"><b>Anomaly detection</b></p></td>
  </tr>
  <tr>
    <td width="50%"><img src="05-multi-kpi.png" alt="Revenue, expenses, profit, cash flow and margin forecast together"><p align="center"><b>Multi-KPI tracking</b></p></td>
    <td width="50%"><img src="06-time-series-decomposition.png" alt="Revenue history decomposed into trend, seasonal and residual parts"><p align="center"><b>Time-series decomposition</b></p></td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
    U["Finance user"] --> FE["React front end<br/>13 dashboard tabs · Recharts"]
    FE -- "Google / Microsoft SSO" --> IDP["Identity providers<br/>Google · Microsoft"]
    FE -- "REST + JWT" --> API["Flask REST API<br/>33 endpoints"]
    API -- "verify ID token" --> IDP
    API --> ML["Forecasting engine<br/>SARIMAX · LSTM · Random Forest · Ridge"]
    API --> XAI["Explainability engine<br/>importance · waterfalls · confidence · counterfactuals"]
    API --> AD["Anomaly detection<br/>rolling z-score"]
    API --> DB[("SQLite<br/>users · comments · analyses · sharing")]
```

## How it works

**Forecasting**
- ARIMA via statsmodels' SARIMAX, with automatic order selection (pmdarima) when available
- LSTM (TensorFlow/Keras): a single 64-unit layer with dropout and early stopping, trained on a 60/20/20 train/validation/test split and sized for small monthly datasets
- Random Forest and Ridge regression (scikit-learn) on engineered lag and rolling-average features, built only from months before the one being predicted so no model can see its answer
- Every model reports MAE, RMSE, R² and MAPE so users can compare them

**Explainability**
- A method suited to each model: impurity-based importance for Random Forest, standardised coefficients for Ridge, parameter analysis for SARIMAX and perturbation-based temporal importance for the LSTM
- Results shown as SHAP-style importance charts and waterfall breakdowns, with plain-English explanations; for Ridge, the breakdown adds up exactly to each month's forecast
- 95% confidence intervals with data-support and feature-stability measures for each forecast month
- Counterfactual analysis: set a revenue target and see what would need to change, with feasibility ratings
- Model cards and a transparency scorecard covering interpretability, reproducibility, auditability, fairness, robustness and documentation

**Anomaly detection**
- Each month is compared with a centred rolling mean and outliers are flagged by z-score, rated low, medium (above 2.5σ) or high (above 3σ)
- The dashboard adds an adjustable alert threshold on percentage deviation (±20% by default)

**Security**
- Google Identity Services and MSAL.js on the front end; ID tokens verified server-side, then JWT sessions with 7-day expiry
- A demo mode for evaluation without SSO

**Testing**
- 85 back-end tests (pytest) covering the API, authentication, database, forecasting models and explainability logic, including checks that no input uses future data
- Front-end tests with Jest and React Testing Library

## By the numbers

| REST endpoints | Forecasting models | React components | Back-end tests | Lines of code |
|:---:|:---:|:---:|:---:|:---:|
| 33 | 4 | 19 | 85 | ~10,000 |

## Tech stack

| Layer | Technology |
|---|---|
| Front end | React, JavaScript, Recharts, Axios |
| Sign-in | Google Identity Services, MSAL.js, OAuth 2.0 |
| Back end | Python, Flask, PyJWT, google-auth |
| Machine learning | scikit-learn, TensorFlow/Keras, statsmodels, pandas, NumPy |
| Database | SQLite |
| Reporting | jsPDF, html2canvas, SheetJS |
| Testing | pytest, Jest, React Testing Library |

## Built with regulation in mind

Financial models must be explainable to win trust and to satisfy regulators. Pythia's explainability features were designed around model-risk and AI-transparency expectations in financial services, including the US Federal Reserve's SR 11-7, the PRA's SS1/23 in the UK and Article 13 of the EU AI Act.

## About me

I'm Ishita, a software engineer at Lloyds Banking Group working on cloud data platforms. [Connect with me on LinkedIn](https://www.linkedin.com/in/ishitakaram).

---

© 2026 Ishita Karamchandani. All rights reserved. This repository contains documentation and screenshots only.
