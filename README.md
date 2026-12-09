# Aircraft Spare Parts Inventory & MICAP Stockout Risk Dashboard

**End-to-end sustainment analytics pipeline built to prevent Mission Impaired Capability Awaiting Parts (MICAP) delays while minimizing excess depot holding costs.**

🔗 https://public.tableau.com:9443/views/AFCSInventoryAnalysis/AFCSSparePartsReadiness?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

<img width="1369" height="772" alt="Screenshot 2026-12-08 at 9 05 41 PM" src="https://github.com/user-attachments/assets/890b21b2-bfd7-47ca-8369-ed467b750aba" />


---

## Executive Summary
In aerospace sustainment, static reorder thresholds fail when supplier lead times fluctuate—resulting in either grounded aircraft (MICAP events) or millions of dollars locked in stagnant warehouse inventory. 

This project models a multi-depot spare parts network across **Robins AFB, Tinker AFB, and Hill AFB** (150 National Stock Numbers, 5 suppliers, and 24 months of requisition history). It replaces manual spreadsheet tracking with an automated Python optimization engine and an interactive Tableau executive dashboard that tells logistics managers **what is at risk, why it is at risk, and exactly how many units to order today**.

---

## Methodology & Inventory Math
The optimization engine (`scripts/optimize_inventory.py`) transforms raw requisition and lead-time logs into four standard supply chain policies:

1. **ABC Classification (Pareto Analysis):** Ranks all 150 parts by annual usage value (`Annual Demand × Unit Cost`) to allocate tighter service-level targets to mission-critical, high-spend assets:
   * **Class A (Top 80% of spend):** 99% service level ($Z = 2.33$)
   * **Class B (Next 15% of spend):** 95% service level ($Z = 1.65$)
   * **Class C (Bottom 5% of spend):** 90% service level ($Z = 1.28$)
2. **Economic Order Quantity (EOQ):** Calculates the optimal replenishment quantity to balance administrative ordering costs against annual carrying costs.
3. **Stochastic Safety Stock:** Buffers against **both** demand spikes ($\sigma_D$) and unreliable supplier delivery variance ($\sigma_L$):
   $$SS = Z \times \sqrt{(\bar{L} \cdot \sigma_D^2) + (\bar{D}^2 \cdot \sigma_L^2)}$$
4. **Dynamic Reorder Point (ROP) & Risk Flagging:** Automatically classifies every part into one of four operational states:
   * **Critical (MICAP Risk):** `On-Hand <= Safety Stock`
   * **Reorder Now:** `On-Hand <= ROP`
   * **Dead Stock:** Zero requisition demand over the trailing 12 months
   * **Healthy:** `On-Hand > ROP`

---

## Key Dashboard Capabilities
* **3-Second Readiness Health Check:** Top-level KPI strip tracking Total Inventory Value, Critical MICAP Risk Count, Parts Below ROP, and Dead-Stock Capital.
* **Actionable Buyer Worklist:** Filtered queue displaying NSN, Part Name, Depot Location, Current Stock, ROP, and Recommended Order Quantity (EOQ) for immediate procurement action.
* **Supplier Volatility Analysis:** Scatter plot mapping Unit Cost against Lead-Time Standard Deviation to expose high-value Class A parts tied to unreliable vendors.
* **Interactive Depot & System Filtering:** Cross-filtering by aircraft system (*Avionics, Hydraulics, Propulsion, Airframe*) and global filtering by Air Force Sustainment Center depot.

---

## Tech Stack & Repository Structure
* **Data Engineering & Modeling:** Python (`pandas`, `numpy`), Relational Schema Design (SQL-ready)
* **Business Intelligence:** Tableau Public (Calculated Fields, Dynamic Filtering, Executive Layout)
