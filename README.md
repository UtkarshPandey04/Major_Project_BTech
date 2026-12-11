# Multimodal AI System for Personalized Air Quality and Health Risk Alerts

**Project ID:** AIML-19  
**Project type:** Major Group Project  
**Status:** Proposal / Working Draft

A multimodal environmental intelligence prototype that combines air-quality measurements, weather information, short-term forecasting, and limited optional user context to provide understandable, personalized environmental exposure-risk alerts.

> **Important:** This system is intended for informational decision support only. It is not a medical device, does not diagnose illness or predict an individual's medical outcome, and does not replace advice from a qualified healthcare professional.

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Key Features and Planned Outputs](#key-features-and-planned-outputs)
- [Proposed System Workflow](#proposed-system-workflow)
- [Technology Stack](#technology-stack)
- [Data Sources](#data-sources)
- [Forecasting and Evaluation](#forecasting-and-evaluation)
- [Personalized Exposure-Risk Alerts](#personalized-exposure-risk-alerts)
- [Proposed Architecture](#proposed-architecture)
- [Team and Responsibilities](#team-and-responsibilities)
- [Development Roadmap](#development-roadmap)
- [Getting Started](#getting-started)
- [Validation and Evidence](#validation-and-evidence)
- [Privacy and Responsible Use](#privacy-and-responsible-use)
- [Current Scope and Open Decisions](#current-scope-and-open-decisions)
- [References](#references)

## Overview

Air quality varies by location and time because of traffic, weather, and local environmental conditions. Public platforms commonly report pollutant concentrations or a general Air Quality Index (AQI), but a current AQI value alone may not communicate how upcoming conditions and a person's planned activities or voluntarily provided sensitivity context could affect their likely exposure.

**AIML-19** proposes an integrated prototype that will:

1. Collect air-quality and weather information from documented APIs and/or suitable public datasets.
2. Process and analyze environmental time-series data.
3. Forecast short-term air-quality trends using baseline and suitable machine-learning/time-series models.
4. Estimate understandable exposure-risk bands using environmental conditions and a limited set of optional user-context inputs.
5. Present current conditions, trends, forecasts, and informational alerts through a responsive web dashboard.

The project will compare candidate forecasting approaches rather than assuming that one model family will always perform best. Its contribution will be demonstrated through a working application and documented evaluation.

## Problem Statement

Air pollution changes across locations and time. Although existing public platforms provide pollutant concentrations and AQI categories, these values may not fully explain upcoming conditions or how an individual's activity and voluntarily supplied context could affect likely exposure.

This project aims to combine air-quality measurements, weather information, forecasting, and limited user context to estimate short-term trends and communicate understandable exposure-risk alerts. Intended users include people planning outdoor activities, commuters, students, and individuals who may wish to take extra precautions during poor air-quality periods.

The application will provide informational decision support, not medical diagnosis.

## Objectives

- Collect and combine air-quality and weather data from documented APIs and/or suitable public datasets.
- Clean, preprocess, and analyze the data, including temporal patterns, missing values, and relationships between variables.
- Develop and compare baseline and suitable machine-learning/time-series models for short-term air-quality forecasting.
- Design a transparent exposure-risk scoring approach that combines current or forecast environmental conditions with carefully selected user context.
- Build backend APIs and a responsive dashboard for current conditions, trends, forecasts, and personalized informational alerts.
- Deploy an integrated prototype and evaluate data quality, forecasting performance, application functionality, and usability.

## Key Features and Planned Outputs

The planned prototype is expected to include:

- **Environmental data pipeline:** collection and preprocessing of available air-quality and weather observations.
- **Current air-quality view:** AQI and available pollutant measurements, with source and timestamp information.
- **Weather context:** relevant weather variables such as temperature, humidity, wind speed, and rainfall.
- **Short-term forecasting:** forecast trends using a selected model supported by data exploration and evaluation.
- **Personalized informational alerts:** understandable risk bands based on environmental conditions and a small set of optional user-context inputs.
- **Dashboard and visualizations:** pollutant trends, weather information, forecast results, and alerts.
- **Backend REST APIs and database integration.**
- **Deployment and documentation:** containerized prototype, deployment notes, test evidence, architecture diagram, final report, and demonstration.

The final feature set will depend on data availability, API terms, implementation feasibility, and supervisor approval.

## Proposed System Workflow

1. **Data acquisition**  
   Retrieve available pollutant measurements (for example, PM2.5 and PM10) and weather variables. Record source, units, timestamps, and location metadata.

2. **Data preprocessing**  
   Align timestamps and locations, handle missing or invalid values, remove duplicates, inspect outliers, and document data coverage. Large data gaps must not be silently filled.

3. **Exploratory data analysis and feature engineering**  
   Study daily and seasonal patterns, pollutant-weather relationships, and lag effects. Create suitable time-based and lagged features.

4. **Forecast model development**  
   Establish a simple baseline and compare suitable candidate models. LSTM/GRU experiments may be considered if data volume and quality support them. Use time-ordered train, validation, and test splits to avoid data leakage.

5. **Exposure-risk estimation**  
   Combine current and forecast environmental conditions with a small set of optional user-selected context inputs. Produce understandable risk bands and explanations using documented rules or a validated model. Do not describe the score as a clinical prediction.

6. **Application development**  
   Expose data, forecasts, and risk results through backend APIs. Display AQI, pollutant trends, weather, forecast horizon, source/timestamp details, and alerts in the dashboard.

7. **Deployment and evaluation**  
   Containerize and deploy the prototype. Evaluate forecast error, alert logic, API behavior, end-to-end functionality, and usability. Document limitations and failure cases.

## Technology Stack

The following stack is proposed and remains subject to implementation needs and team confirmation.

| Layer | Proposed technologies |
|---|---|
| Programming | Python, JavaScript |
| Data handling | Pandas, NumPy |
| Machine learning | Scikit-learn; TensorFlow or PyTorch if required |
| Time-series models | Baseline statistical/ML models; LSTM/GRU as candidates |
| Data sources | CPCB/available AQI sources, OpenAQ API, suitable weather API, public datasets |
| Backend | FastAPI, REST APIs |
| Frontend | React, optionally Tailwind CSS |
| Database | PostgreSQL, or another database selected after design |
| Visualization | Plotly or Recharts |
| Maps | Mapping library if a location view is included |
| Containerization | Docker |
| Cloud and CI/CD | AWS and GitHub Actions, subject to available credits and approval |
| Monitoring | CloudWatch or equivalent deployment logs/monitoring |
| Version control | Git and GitHub |

Only tools needed for a reliable prototype will be selected. API terms, data availability, cloud costs, and institutional requirements must be checked before implementation.

## Data Sources

Potential sources identified in the proposal:

- **CPCB:** India's National Air Quality Index framework and available air-quality information.
- **OpenAQ:** API access to harmonized ground-level pollutant measurements, subject to station and pollutant coverage.
- **Weather API:** a suitable provider for weather observations and/or forecasts; the provider is yet to be finalized.
- **Public datasets:** additional datasets may be selected after checking relevance, coverage, licensing, and usage terms.

For every dataset or API, document:

- Provider and endpoint/dataset name.
- Pollutants or weather variables and their units.
- Geographic coverage and station/location metadata.
- Observation date range and timestamp/time-zone conventions.
- Missing-data characteristics and update frequency.
- API limits, licensing, and permitted use.

No specific provider, geographic scope, or dataset date range is finalized in this proposal.

## Forecasting and Evaluation

The team will establish a simple baseline and compare suitable candidate models. Statistical and machine-learning approaches will be considered based on the available data. LSTM/GRU models are candidates, not predetermined winners.

Evaluation should use time-ordered train/validation/test splits to reduce the risk of temporal data leakage. The team will document:

- Forecast target, pollutant, location/station scope, and forecast horizon.
- Baseline and candidate model configurations.
- Data split dates and preprocessing decisions.
- Selected forecast-error metrics and model-comparison results.
- Data coverage, uncertainty, failure cases, and limitations.

The final model and forecast horizon will be selected after data exploration.

## Personalized Exposure-Risk Alerts

The proposed alert module will combine current or forecast environmental conditions with a limited set of optional user-context inputs.

The risk output should:

- Use clear, understandable risk bands.
- Explain the environmental inputs and context used.
- Show data sources and timestamps.
- Communicate uncertainty and data-availability warnings.
- Avoid claims of clinical accuracy or individual medical prediction.

User-context attributes have not yet been finalized. They must be minimized, optional, collected with informed consent, and stored securely.

## Proposed Architecture

```text
Air-quality sources       Weather sources       Optional user context
        |                       |                         |
        +-----------------------+-------------------------+
                                |
                       Data ingestion pipeline
                                |
                    Cleaning / validation / storage
                                |
                     Feature engineering and EDA
                                |
                  Forecast model training/inference
                                |
                 Exposure-risk and alert calculation
                                |
                         FastAPI backend
                                |
                    Database and REST endpoints
                                |
                         React dashboard
                                |
              Current AQI | Trends | Forecast | Alerts
```

This is a conceptual architecture. The final design, database schema, API contracts, and deployment topology will be determined during implementation.

## Team and Responsibilities

| Team member | Roll number | Project role | Primary responsibilities |
|---|---:|---|---|
| **Utkarsh Pandey** | 2400291530203 | Team Leader, ML Lead, System Architect | Overall architecture and coordination; baseline and candidate forecasting models; model training, testing, tuning, and evaluation; ML/backend integration; code reviews and supervisor updates. |
| **Shivanshi Dhyani** | 2400291530178 | Backend Developer, Cloud Infrastructure Engineer | FastAPI services and REST APIs; database integration; authentication/authorization if required; backend risk and alert services; containerization, cloud deployment, CI/CD, and monitoring. |
| **Yashi Kesarwani** | 2400291530219 | Frontend Developer, Full-Stack Integration, Cloud and Testing Engineer | React dashboard and user workflows; AQI, pollutant, weather, and forecast visualizations; user preference forms; frontend/backend/ML integration; alert interfaces; testing, documentation, presentation, and demo. |
| **Sujal Kumar** | 2400291530193 | Data Engineer, Data Analyst, Research Lead | Data-source identification and collection; cleaning, merging, preprocessing, and EDA; feature engineering and ingestion pipeline; data-quality validation; literature review and research-gap documentation. |

All team members are expected to contribute to research review and technical documentation.

## Development Roadmap

The proposal provides a provisional 14-week plan beginning after supervisor approval. Calendar dates have not yet been assigned.

| Stage | Proposed target | Expected result |
|---|---|---|
| 1. Research and requirements | Weeks 1–2 | Problem definition, user needs, literature review, gap analysis, requirements, and architecture diagram. |
| 2. Data sourcing and preparation | Weeks 3–4 | Documented sources, sample dataset, preprocessing script/notebook, EDA report, and data-quality checks. |
| 3. Model development | Weeks 5–7 | Baseline and candidate experiments, time-aware evaluation, metrics table, and selected model. |
| 4. Backend and frontend | Weeks 8–10 | Working API endpoints, database schema, dashboard screens, and initial integration. |
| 5. Personalization and deployment | Weeks 11–12 | Risk-score logic, user-context flow, Docker setup, deployed prototype, and CI/CD evidence. |
| 6. Testing and final submission | Weeks 13–14 | Test report, usability feedback, limitations, final documentation, presentation, and demo. |

## Getting Started

This repository is intended to hold the implementation as development progresses. The proposal does not yet specify the final repository structure, dependency versions, environment variables, API endpoints, or deployment configuration.

Once implementation choices are finalized, this section should be updated with verified setup instructions, including:

1. Required software and supported versions.
2. Repository cloning instructions.
3. Python and frontend dependency installation commands.
4. Required environment variables and API-key configuration (without committing secrets).
5. Database setup and migration instructions.
6. Commands to run the backend, frontend, and tests.
7. Docker and deployment instructions.

Do not copy placeholder commands into use until they match the actual repository implementation.

## Validation and Evidence

The team should preserve evidence throughout development. Planned evidence must not be reported as completed work until it has actually been produced.

| Assessment area | Evidence to retain |
|---|---|
| Problem understanding | Problem statement, intended-user description, requirements, justification, and supervisor feedback. |
| Inquiry and approach | References, literature-review notes, data-source documentation, architecture, and model-selection rationale. |
| Execution and validation | Working screenshots, Git commits/PRs, API tests, data-quality report, experiment logs, train/test split details, metrics, and demo recording. |
| Learning and reflection | Issues encountered, model failures, data limitations, trade-offs, changes made, and future improvements. |
| Contribution and communication | Task board, member-wise commits/PRs, meeting notes, review history, module ownership, and presentation material. |

## Privacy and Responsible Use

- The system is for informational environmental exposure-risk guidance only.
- It must not diagnose illness, predict an individual's medical outcome, or replace professional healthcare advice.
- Risk bands should be explained in plain language and linked to their input data and timestamps.
- Uncertainty and missing-data warnings should be visible.
- User context should be optional and limited to what is necessary.
- Obtain informed consent before collecting user context or conducting volunteer usability testing.
- Store any collected user information securely and avoid collecting unnecessary health information.
- Follow data-provider terms, API limits, and applicable institutional requirements.

## Current Scope and Open Decisions

The following items remain to be confirmed by the team and/or supervisor:

- Exact course outcomes and numbering from the course syllabus.
- Supervisor-approved project start date, final deadline, and calendar milestone dates.
- Initial target geography and deployment scope.
- Final air-quality and weather providers, API access, dataset names, date ranges, geographic coverage, and licensing/usage terms.
- Whether the project will use public environmental data only or any approved sensor/hardware input. No hardware is assumed in the current proposal.
- User-context attributes, consent flow, privacy safeguards, and data-minimization approach.
- Final forecasting model and forecast horizon after data exploration.
- Cloud account/platform availability, budget or credits, and deployment constraints.
- Actual implementation progress, including repository, datasets, notebooks, model results, UI screenshots, APIs, and deployment evidence.
- Whether volunteer usability testing is permitted and what consent process is required.

<img width="1568" height="3056" alt="workflow" src="https://github.com/user-attachments/assets/a0e317db-c1c8-4ea2-a334-ad076c94d03f" />


## References

1. World Health Organization. “Ambient (outdoor) air pollution.” Fact sheet, 24 October 2024.  
   https://www.who.int/news-room/fact-sheets/detail/ambient-%28outdoor%29-air-quality-and-health/

2. Central Pollution Control Board (CPCB). “About National Air Quality Index.”  
   https://www.cpcb.gov.in/displaypdf.php?id=bmF0aW9uYWwtYWlyLXF1YWxpdHktaW5kZXgvQWJvdXRfQVFJLnBkZg%3D%3D

3. OpenAQ. “About the API” and OpenAQ API documentation.  
   https://docs.openaq.org/about/about

4. “Air-Quality Forecasting Across Monitoring, Predictor, and Validation Regimes: A Systematic Mapping Review and Decision Framework.”  
   https://www.mdpi.com/2571-9394/8/4/72

---

**Project:** AIML-19 — Multimodal AI System for Personalized Air Quality and Health Risk Alerts  
**Team leader:** Utkarsh Pandey  
**Document basis:** AIML-19 Complete Group Project Proposal (working draft)
