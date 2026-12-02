<div align="center">

  <img src="https://img.shields.io/badge/CYAN%20ACADEMIC%20COMPETITION%202026-MACHINE%20LEARNING%20SOLUTION%20CHALLENGE-ea580c?style=for-the-badge&labelColor=0f172a" alt="CYAN Competition 2026" />
  <br/>
  <img src="https://img.shields.io/badge/EDM%20LAB-TELKOM%20UNIVERSITY-1e3a8a?style=for-the-badge&labelColor=0f172a" alt="EDM Lab Telkom University" />
  <img src="https://img.shields.io/badge/DATASET-CEPII%20BACI%20HS17%20(2020--2024)-0284c7?style=for-the-badge&labelColor=0f172a" alt="CEPII BACI" />
  <img src="https://img.shields.io/badge/2024%20TEST%20R%C2%B2%20(USD)-97.13%25-16a34a?style=for-the-badge&labelColor=0f172a" alt="R2 USD Score" />

  <h1>🧭 Radar Ekspor — Indonesian Export Forecasting & Market Opportunity Engine</h1>

  <p>
    <i>Data-driven bilateral trade intelligence and predictive modeling for Indonesian MSMEs (UMKM) export expansion, powered by CEPII BACI HS17 international trade records.</i>
  </p>

  <p>
    <a href="https://www.instagram.com/cyancompetition/" target="_blank">
      <img src="https://img.shields.io/badge/Competition-CYAN_2026-E4405F?style=flat-square&logo=instagram&logoColor=white" />
    </a>
    <a href="https://www.cepii.fr/DATA_DOWNLOAD/baci/doc/baci_webpage.html" target="_blank">
      <img src="https://img.shields.io/badge/Data_Source-CEPII_BACI-00599C?style=flat-square&logo=databricks&logoColor=white" />
    </a>
    <img src="https://img.shields.io/badge/Classification-HS17_(6--Digit)-F97316?style=flat-square" />
    <img src="https://img.shields.io/badge/Status-Competition_Submission-10B981?style=flat-square" />
  </p>

</div>

---

> **Executive Summary:** Entering global markets carries high upfront risk for Indonesian MSMEs (*UMKM*). Starting from an existing HS6 product, **Radar Ekspor** resolves two strategic decisions before exporters allocate capital for promotion or sample shipping: **(1) Multi-year export value projection (`2025–2027`)** at the product level, and **(2) Destination country prioritization** using a log-linear gravity model.

---

## 🎯 Strategic Objectives & SDG Alignment

| Pillar | Strategic Role in Radar Ekspor |
| :--- | :--- |
| **Product-Level Forecasting** | Projects Indonesia's upcoming export value per HS6 commodity (`2025–2027`) to guide capacity and sales planning. |
| **Destination Ranking** | Evaluates bilateral product-partner flows to pinpoint active export destinations with the highest growth gap. |
| **SDG 1 — No Poverty (Target 1.4)** | Expands market visibility so micro-enterprises and household producers can tap into international revenue streams. |
| **SDG 8 — Decent Work & Growth (Target 8.3)** | Supports sustainable business scaling and export-driven job creation through empirical demand intelligence. |
| **SDG 17 — Partnerships (Targets 17.16–17.17)** | Provides a shared quantitative baseline for MSMEs, cooperatives, export advisors, and global buyers. |

---

## 📊 Dataset Architecture: CEPII BACI (`HS17 V202601`)

Due to GitHub file size limits, raw trade files (**57,245,745 integrated transactions** across 226 active exporters/importers) are referenced directly from the official **CEPII** (*Centre d'Études Prospectives et d'Informations Internationales*) portal rather than hosted inside this repository.

* **Official Portal:** [CEPII BACI Documentation & Download](https://www.cepii.fr/DATA_DOWNLOAD/baci/doc/baci_webpage.html)
* **Temporal Coverage (`2020–2024`):** Uses five annual CSV files (`2020–2024`), leveraging `2020–2021` for temporal windowing/lag construction, `2022–2023` for model & policy selection, and `2024` for out-of-sample testing.
* **Product Granularity:** Harmonized System 2017 (**HS17**) at the 6-digit level (`5,384` product codes), strictly preserved as zero-padded strings (e.g., `010121`) to prevent numeric truncation.

| Component | Description | Role in Pipeline |
| :--- | :--- | :--- |
| `BACI_HS17_Y2020–Y2024` | Bilateral trade flows (`t`, `i`, `j`, `k`, `v`, `q`) | Partitioned binary caching, lag features, and model training/evaluation |
| `country_codes_V202601` | `238` country/territory entries (preserving `NA` for Namibia) | Exporter/importer indexing & destination mapping |
| `product_codes_HS17` | `5,384` 6-digit HS17 commodity descriptions | Product-level filtering & MSME case-study traceability |

---

## ⚙️ Two-Stage Modeling Pipeline & Key Results

```text
┌───────────────────────────┐     ┌──────────────────────────────────┐     ┌──────────────────────────────┐
│   CEPII BACI (2020–2024)  │ ──▶ │  Stage 1: Export Forecasting     │ ──▶ │  XGBoost (Scale = 0.50)      │
│  57.24M Bilateral Flows   │     │  • 7 Temporal & Relative Features│     │  • 2024 R² (USD): 0.9713     │
│  Binary Partition Cache   │     │  • Ridge / LightGBM / XGBoost    │     │  • 2024 WAPE: 17.71%         │
└───────────────────────────┘     └──────────────────────────────────┘     │  • Recursive 2025–2027 + SHAP│
                                                                           └──────────────┬───────────────┘
                                                                                          │
                                                                                          ▼
┌───────────────────────────┐     ┌──────────────────────────────────┐     ┌──────────────────────────────┐
│   Actionable Outputs      │ ◀── │  Stage 2: Gravity Market Ranking │ ◀── │  Policy Locked on 2022–2023  │
│  • 743,420 Pair Forecasts │     │  • Log-Linear Gravity Regression │     │  • Active Market Expansion   │
│  • 37,778 ID Market Recs  │     │  • Opportunity Gap Score (0–100) │     │  • 2024 Hit@10: 32.13%       │
└───────────────────────────┘     └──────────────────────────────────┘     └──────────────────────────────┘
```
---

## 🛠️ Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost-181717?style=for-the-badge&logo=xgboost&logoColor=00BFFF" />
  <img src="https://img.shields.io/badge/LightGBM-2E8B57?style=for-the-badge&logo=leaflet&logoColor=white" />
  <img src="https://img.shields.io/badge/SHAP-FF0051?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" />
</p>

---

## 📁 Repository Structure

```text
cyan-competition-2026-export-radar-baci/
├── notebooks/
│   └── final-export-radar2.ipynb   # Complete research report, audit, modeling, SHAP & market ranking
├── README.md                       # Project documentation & benchmark summary
└── LICENSE                         # Repository license
```
---

## 👥 Research Team — *Tim Masukan Nama*

| Member | Student ID (NIM) | Affiliation |
| :--- | :---: | :--- |
| **Ilham Kholid (Leader)** | `101032430033` | Telkom University |
| **Hafizh Riziq Hirawan** | `101032400166` | Telkom University |
| **Alya Febriana Cipta** | `101032400209` | Telkom University |

---

<div align="center">
  <sub>Developed for <b>CYAN Academic Competition 2026 — Machine Learning Solution Challenge</b> · EDM Lab, Telkom University</sub>
</div>
