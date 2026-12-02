# Indonesian Export Value Prediction & Market Opportunity Identification

**CYAN Academic Competition 2026 — Machine Learning Solution Challenge**  
*Organized by EDM Lab, Telkom University* · [Competition Page](https://www.instagram.com/cyancompetition/)

---

## 📌 Project Overview
This project develops a data-driven market intelligence and forecasting tool designed to help **Indonesian Micro, Small, and Medium Enterprises (MSMEs / UMKM)** initiate or expand international exports. Starting from an existing HS6 product, the system answers two critical strategic questions for exporters:

1. **Product-Level Forecasting:** What is the projected Indonesian export value for a specific product in the coming year?
2. **Destination Market Prioritization:** Which destination countries offer the strongest market potential to prioritize before allocating promotion or sample-shipping budgets?

By aligning export demand analytics with sustainable economic growth (**SDG 1**, **SDG 8**, and **SDG 17**), this solution helps lower market-entry barriers for emerging exporters.

---

## 📊 Dataset: CEPII BACI (HS17)
This study utilizes bilateral international trade records from **BACI** (*Base pour l'Analyse du Commerce International*), published by **CEPII** (*Centre d'Études Prospectives et d'Informations Internationales*):
* **Official Source:** [CEPII BACI Database](https://www.cepii.fr/cepii/en/bdd_modele/bdd_modele_item.asp?id=37)
* **Classification:** Harmonized System 2017 (**HS17**, 6-digit product level preserved as string identifiers to maintain exact product traceability)
* **Scope:** Bilateral export values across products and partner countries alongside country and product reference dictionaries.

---

## ⚙️ Methodology & Modeling Pipeline
* **Dual-Level Granularity:** Aggregates total export volume per HS6 product for sales planning while evaluating bilateral product-country flows for destination ranking.
* **Feature Engineering & Encoding:** Preserves domain-critical trade indicators and executes deterministic preprocessing steps tailored for tabular gradient boosting models.
* **Model Evaluation:** Benchmarked tree-based gradient boosting architectures (such as **XGBoost** and **LightGBM**) with strong validation performance ($R^2 > 83\%$).

---

## 👥 Team — *Tim Masukan Nama*
* **Ilham Kholid** (`101032430033`)
* **Hafizh Riziq Hirawan** (`101032400166`)
* **Alya Febriana Cipta** (`101032400209`)
