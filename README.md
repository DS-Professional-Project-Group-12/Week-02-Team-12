# Home Credit Default Risk — Week 2: Project Planning Documentation

**Group 12** | University of Hertfordshire
**Team GitHub:** https://github.com/DS-Professional-Project-Group-12/Week-02-Team-12.git
**Dataset:** [Home Credit Default Risk — Kaggle](https://www.kaggle.com/competitions/home-credit-default-risk/data)

---

## Research Question

Can we predict whether a loan applicant will default, using demographic, financial, and credit bureau data, while keeping model decisions interpretable for non-technical stakeholders?

---

## Project Summary

This repository contains the Week 2 deliverable for the Home Credit Default Risk project: the planning documentation that scopes and structures every week of work that follows. No code or data has been produced yet — Week 2 is entirely about finalising project objectives, scope, resourcing, and risk management before EDA begins in Week 3.

---

## Repository Structure

```
Week-02-Team-12/
├── Project Specification.docx       # Problem statement, objectives, and scope
├── Project Document Timeline.docx   # Week-by-week Gantt chart and delivery plan
├── Data Management Plan.docx        # How the Kaggle dataset is stored, shared, and protected
├── Pipeline Workflow.docx           # Planned end-to-end pipeline: data → features → models → app
├── Test Plan .docx                  # Planned testing approach and code-review cadence
├── Team Plan.docx                   # Roles, responsibilities, and collaboration norms
├── README.md
└── LICENSE
```

---

## Document Overview

| Document | Purpose |
|---|---|
| **Project Specification** | Defines the research question, target dataset, and success criteria for the project. |
| **Project Document Timeline** | Sets the week-by-week plan (Weeks 1–12) later formalised in `02_Project_Timeline` in subsequent repos — EDA → feature engineering → modelling → tuning → app development → reporting. |
| **Data Management Plan** | Establishes that raw Kaggle CSVs are never committed to git (too large, and excluded via `.gitignore`), shared instead via cloud storage between team members. |
| **Pipeline Workflow** | Sketches the intended technical pipeline: data ingestion/validation, preprocessing, model training, explainability (SHAP/LIME), and a FastAPI/Streamlit serving layer — the plan later Weeks 5–10 actually build. |
| **Test Plan** | Defines coding standards, unit/integration testing expectations, model performance KPIs, and the code-review cadence used across the following weeks. |
| **Team Plan** | Team roles, responsibilities, and how the group collaborates and resolves disagreements. |

---

## Security and Storage

- No datasets are present in this repository — Week 2 is documentation-only.
- The Data Management Plan establishes that datasets will be stored locally and shared via cloud storage once EDA begins in Week 3, never committed to git.
- Repository access is granted to the module supervisor on request.

---

## Ethical Statement

- **Data Licence:** The Home Credit Default Risk dataset is publicly available under Kaggle competition terms, which permit educational and non-commercial use. All team members agreed to those terms ahead of use.
- **UH Policy:** This project's planning complies with the University of Hertfordshire's ethical policies for student research — no human participants, no primary data collection by the team.
- **Collection Ethics:** The dataset was compiled by Home Credit Group, a regulated financial institution, for a legitimate credit risk assessment purpose and subsequently released via Kaggle for research use.

---

## Document Control

- Branch strategy: `main` (production), `dev` (development), `review`, and feature branches per task.
- All feature branches are merged to `dev` via pull request after peer review.
- Commit messages are concise and descriptive of the change made.
- Weekly repos follow the convention `https://github.com/DS-Professional-Project-Group-12/Week-NN-Team-12.git` (NN = week number, 02–12); this repository (Week 2) is the planning foundation for all that follow.
