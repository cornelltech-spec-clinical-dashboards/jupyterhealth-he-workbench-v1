# JupyterHealth Clinical Workbench (v1, Spring 2026)

> **Frozen prototype.** This was the Spring 2026 research workbench for Dr. Adam Buckholz's hepatic encephalopathy (HE) Oura study. It runs on older synthetic data. Active work moved to the [HE Clinician Dashboard](https://github.com/cornelltech-spec-clinical-dashboards/jupyterhealth-he-dashboard), whose data matches the study's de-identified export. Keep this repo for its ideas: ML lab, SHAP, AI assistant, care timeline.

## Links

| What | Link |
|---|---|
| This workbench, live (Spring 2026) | <https://jupyterhealth-clinical-workbench.onrender.com> |
| First version, built by Albina Krasykova | <https://oura-clinical-dashboard.onrender.com> · code: [AlbinaKrasykova/oura-clinical-dashboard](https://github.com/AlbinaKrasykova/oura-clinical-dashboard) |
| Current dashboard (Fall 2026) | [live demo](https://he-dashboard-synthetic-demo.onrender.com) · [code](https://github.com/cornelltech-spec-clinical-dashboards/jupyterhealth-he-dashboard) |

History: this repo is a fork of Albina's `oura-clinical-dashboard`. It was renamed from `oura-clinical-workbench` on 2026-11-11, and old links redirect here. The free Render plan sleeps when idle, so the first visit takes about a minute.

## What's in it

- **Cohort dashboard:** patient table with sleep sparklines and risk badges, a cohort data explorer, and a notebook builder that writes to a local Jupyter server.
- **Patient views:** biometrics and sleep detail, an ML risk lab (XGBoost, random forest, LSTM, TFT), a print report, and confounder flags.
- **Research assistant:** a rule-based chat panel.
- **EHR launch tab:** a SMART on FHIR proof of concept with a simulator.
- **Data layer:** adapters for Open mHealth / IEEE 1752 wearable records and Synthea FHIR bundles (`data/`). Henry Yan's de-identified data pipeline is in `di_data/`. Data files are never committed.
- **Notebooks:** `notebooks/*.py` in jupytext format. `.ipynb` copies are git-ignored.

All patients in the app are synthetic.

## Run it locally

```bash
git clone https://github.com/cornelltech-spec-clinical-dashboards/jupyterhealth-he-workbench-v1.git && cd jupyterhealth-he-workbench-v1
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python app.py        # http://localhost:5000
```

Optional: to use the notebook builder, start Jupyter on port 8888 (`JUPYTER_BASE_URL` overrides it). Run the tests with `pip install pytest && pytest tests/`.

## Data safety

Never commit study data, `.env` files or `.ipynb` files with outputs. The app has no login, so don't connect real patient data. `HANDOFF.md` has the full Spring design notes.

Contributors: Albina Krasykova (first version), Diana Cristea, Yuhang (Henry) Yan. Cornell Tech Spec Projects with JupyterHealth.
