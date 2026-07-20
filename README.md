# High-Volume B2B Outbound Pipeline Builder (Manufacturing, Logistics, & CPG)

## 🚀 Project Overview
This repository contains a production-ready Python automation engine engineered to eliminate manual lead sourcing, target account research, and tech-stack mapping. By programmatically building and tiering outbound target lists, this framework shifts administrative data entry into active phone-selling time, making a **100+ dials/day cadence** completely friction-free.

The architecture connects to the **Apollo.io API** to identify mid-market corporate accounts matching specific Ideal Customer Profiles (ICPs). It then crosses-references those accounts with the **Wappalyzer API** to evaluate the prospect's active infrastructure (ERPs, WMS, CRMs) before using **Pandas data frames** to segment them into clean execution tiers.

---

## 🛠️ Technical Architecture & Lead Flow
The data pipeline runs through four automated phases:

1. **Sourcing:** Programmatically queries Apollo for entities tagged under high-priority *manufacturing, logistics, and CPG* verticals within target employee brackets (50–500 employees).
2. **Reconnaissance:** Queries Wappalyzer to extract active software frameworks deployed on the prospect’s root domain.
3. **Algorithmic Account Tiering (Pandas Logic):** 
   - **Tier 1 (High Intent / Immediate Call):** Companies >150 employees utilizing enterprise platforms (SAP, Oracle, NetSuite).
   - **Tier 2 (Multi-Channel Sequence):** Mid-market targets requiring standard automated/manual combination playbooks.
   - **Tier 3 (Automated Nurture):** Smaller footprint accounts funneled directly into marketing flows.
4. **Data Normalization:** Sanitizes formatting discrepancies and exports an automated `SDR_Daily_Call_List.xlsx` directly optimized for immediate CRM or dialer upload (e.g., Orum, Outreach, Salesforce).

---

## 🔒 Rate-Limit Compliance & Traffic Control
Built specifically to respect corporate API boundaries and prevent data scraper blocks, the script implements:
- **Intelligent Micro-Batching:** Processes leads in standard, rate-compliant pagination clusters.
- **Enforced Time Delays:** Implements a hard 1-second `time.sleep()` stagger between domain lookups to respect provider steady-state thresholds.
- **Graceful Error Catching:** Includes explicit `HTTP 429` (Too Many Requests) backoff mechanisms and a sandbox simulation fallback module to preserve database hygiene under heavy network loads.

---

## 📈 Proven Business Impact
This automation logic maps directly to my professional outbound track record:
- **Velocity Multiplier:** Reduces manual list-building time by up to 90%, maximizing active prospecting blocks.
- **Quota Overperformance:** Provided the data infrastructure required to exceed past sales targets by **556%** (selling 10,500 units against a 1,600 target).
- **Revenue Acceleration:** Sourced and scaled annual B2B territory pipeline from **$745K to $1.51M** with zero account attrition.
- **Data Integrity:** Achieved 100% data integrity with zero CRM system discrepancies across the entire database.

---

## 💻 Installation & Local Testing

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd technical-sdr-pipeline
   ```

2. **Install required dependencies:**
   ```bash
   pip install pandas requests openpyxl
   ```

3. **Run the script:**
   ```bash
   python sdr_pipeline_automation.py
   ```
   *(Note: The script features an automated sandbox environment. If live API keys are absent, it will run safely using high-fidelity fallback matrices to demonstrate functionality without breaking).*
