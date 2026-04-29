# Project 2: CBSA Trade Compliance — PARS Accuracy & Documentation Error Rate (China-Canada)
**Sinotrans Canada | Freight Forwarding Analytics Portfolio**
*Nicholas Steven | nicholassteven@dal.ca | (782) 882-4111*

---

## Overview

This project analyses CBSA customs compliance performance across Sinotrans Canada's China-Canada import brokerage operations, tracking monthly PARS accuracy rates and documentation error rates over a 24-month observation window. China-Canada brokerage presents a distinctive compliance challenge relative to other origin portfolios: the high volume and product diversity of Chinese-origin imports, combined with CBSA's enhanced scrutiny of Chinese-origin goods across anti-dumping, countervailing duty, and SIMA-targeted product categories, create a compliance environment where accuracy degradation during volume surge periods carries elevated re-determination and examination risk. The analysis identifies an August Year 1 summer volume surge event and a December Year 2 holiday rush as the two primary compliance stress events.

## Chart 1: Monthly PARS Accuracy Rate vs. 95% Target

The line chart tracks Sinotrans Canada's monthly PARS accuracy rate against the 95% target over the 24-month observation window.

Two events produced threshold breaches:

**August Year 1** recorded a PARS accuracy rate of **91.2%** — the more severe of the two breaches. August represents a secondary volume peak in China-Canada forwarding as Chinese factories maximise export production before the Golden Week National Day holiday in October. The August Year 1 accuracy dip reflects the rapid entry volume increase that stresses Sinotrans Canada's brokerage production capacity when Chinese exporters submit compressed booking windows for August sailings, requiring Sinotrans Canada's CBSA brokerage team to process significantly more entries per week than normal while maintaining the classification and valuation accuracy standard required for complex Chinese-origin goods. High-volume periods in China-Canada brokerage are particularly prone to HS classification errors because Chinese manufacturers frequently produce goods across multiple tariff headings in a single shipment, requiring careful item-by-item classification that is susceptible to accuracy degradation under compressed timeline pressure.

**December Year 2** recorded a PARS accuracy rate of **92.4%** — a second threshold breach driven by the December holiday rush, when Canadian retailers and distributors accelerate final year-end inventory replenishment from Chinese suppliers and submit booking volumes that again exceed normal monthly processing capacity.

## Chart 2: Monthly Documentation Error Rate vs. 3% Target

**August Year 1** produced a documentation error rate of **7.1%** — the highest in the dataset — reflecting the specific complexity of correction documentation for Chinese-origin entries, where anti-dumping duty exposure and country of origin marking requirements add layers of documentation review beyond standard HS classification corrections.

**December Year 2** produced an error rate of **6.9%** — nearly as severe as August Year 1 and confirming that Q4 holiday rush volumes create compliance stress comparable to the August seasonal peak.

## Analytical Insights

Protocol M7 — deployed following the August Year 1 event — established a volume-triggered quality gate for Sinotrans Canada's China-Canada brokerage operation: when weekly entry volume exceeds a defined threshold, a dedicated senior broker reviews all entries above CAD 30,000 customs value before PARS transmission, providing a second-level quality check that prevents the accuracy degradation that surge periods produce when the primary brokerage team's per-entry review time is compressed. Protocol M24 — deployed in month 24 after the December Year 2 event — extended the volume trigger to cover the entire Q4 period, recognising that October through December consistently produces above-threshold volumes as Canadian retailers execute pre-holiday Chinese-origin purchasing programmes.

## Skills Demonstrated

This project demonstrates knowledge of high-volume China-Canada CBSA brokerage accuracy management, anti-dumping duty exposure monitoring, and surge-period quality control protocol design. Technical execution used Python with NumPy (seeded simulation) and Matplotlib (PARS accuracy line chart, documentation error rate bar chart with protocol markers).

---
*CIFFA International Freight Forwarding Program — Coursework In Progress*
