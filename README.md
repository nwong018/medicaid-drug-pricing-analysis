# 📊 Medicaid Drug Spend & Pricing Analysis (2025)

## 📌 Executive Project Overview
This project provides an interactive data analysis of the State Drug Utilization Data (SDUD) from Medicaid. By combining high-volume blockbusters with premium specialty biologics, this analytics dashboard is designed to deliver key strategic insights for senior leadership within a biotech/pharmaceutical environment.

### 🎯 Key Objectives
1. **Identify Market Leaders**: Surface the top 10 drugs by total Medicaid pre-rebate spend.
2. **Analyze Portfolio Dynamics**: Contrast high-volume, lower-unit-cost blockbusters against low-volume, high-value specialty drugs.
3. **Assess Pricing Resilience**: Evaluate quarter-over-quarter (QoQ) unit reimbursement trends to assess potential price erosion or stability.
4. **Monitor State-Level Program Variations**: Compare Fee-For-Service (FFSU) vs Managed Care (MCOU) program spend structures.

---

## 🛠️ Data Pipeline & Methodology

1. **Data Ingestion & Preserving Integrity**: Loaded raw state drug utilization records while preserving critical structural strings (such as leading zeros on `NDC` codes).
2. **Cleaning & Standardization**:
   * Standardized all column headers to a clean `snake_case` format.
   * Excluded CMS-suppressed records (rows with `< 11` claims) to ensure statistical validity.
   * Sanitized currency strings into numerical data.
3. **String Normalization & Name Consolidation**:
   * Merged disparate brand listings, varied dosage strings (e.g., `OZEMPIC 2M` vs. `OZEMPIC 2`), and casing discrepancies (e.g., `Biktarvy` vs. `BIKTARVY`) using pattern-matching logic in SQL (`duckdb`) to provide an accurate, consolidated view of total therapeutic asset value.

---

## 📈 Executive Takeaways for Senior Leadership

* **Volume-Driven Blockbusters**: *Ozempic* and *Biktarvy* represent our largest market footprint, with each therapeutic family surpassing **7 billion dollars** in annual pre-rebate Medicaid spend.
* **Pricing Power Resilience**: Premium specialty biologics like *Humira Pen* demonstrate remarkable price inelasticity, maintaining flat, premium-tier pricing at approximately **$3,700 per unit** across all quarters of 2025 despite biosimilar competition.
* **Sustainable Revenue Base**: The flat unit reimbursement rates across our core assets indicate that our top-line Medicaid revenue growth is driven entirely by **expanding prescription volumes** rather than risky price increases, offering a highly stable ESG narrative.

---
