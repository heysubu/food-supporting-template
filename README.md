# 🍽️ Corporate Catering & Food Billing Tracker

> **Open & Unlocked Template Notice:** `Corporate_Catering_Food_Billing_Tracker.xlsx` ships completely unlocked (no sheet passwords) and contains 100% synthetic demonstration data (`Staff Member 001`..`035`, `FinEdge Advisory LLP`, `RoyalPlatter Hospitality LLP`) for educational use. Replace sample rows with your own facility metrics.

Excel-based corporate cafeteria and catering billing system uniting dynamic menu tier rates, daily lunch/dinner tallies, biometric employee attendance integration (`Per-Employee Cost`), GST invoicing, and vendor SLA remarks auditing.

## 📋 Workbook File

**[Download `Corporate_Catering_Food_Billing_Tracker.xlsx`](./Corporate_Catering_Food_Billing_Tracker.xlsx)**

- **Format:** Unlocked `.xlsx` (`sheetProtection: False` across all 5 worksheets)
- **Sheets:** `Dashboard`, `RAW DATA`, `Attandance Data`, `Remark Data`, `Validation`
- **Live Formulas:** `COUNTIFS`, `SUMIFS`, `AVERAGEIF`, `IFERROR`, `INDEX/MATCH`, `EDATE` + native Excel Bar Charts (`Day Wise Consumption` and `Billing Amount`)

---

## 📸 System Screenshots

### Executive Canteen Dashboard
<img width="1278" height="860" alt="Corporate Catering Dashboard" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhE6Fown6_IBnFvcJZh3SXJJoKbQGuLX6dc6PVuvXWXHQi2FDtkhkk3nDvojXY8NZW3SKaKbKhXRy5bgEXSboWrJGvIFBsKGPDkVYgndO09g7Dqo5DTGNMLdYRiJM9pgO_h-wQEfWoDeVJEsGIQIRF8UTH0paboamkHigu9yVPUBF4u762p7bAK9CvENmo/s1600/Fig1_Corporate_food_supporting_dashboard_inter.png" />

*Interactive Dashboard showing `FinEdge Advisory LLP`, `RoyalPlatter Hospitality LLP`, `By System Order` pricing, daily meal counts, employee headcounts, `Per Emp Cost`, GST monthly summary, and Day Wise Consumption chart.*

### Vendor Remarks & SLA Audit Log
<img width="1270" height="835" alt="Vendor Remarks Audit Log" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi3HQDQzwBNAqiZuqkXDK4wUiKJBCQ9Aqfo3mnvFealDzOtvgsS6nLgHegaiJUzDTx5bgMNVkp9iQWBk6bK5PIvoeT5F7DXIZ-KBXrwH47s3q9WKLjPCuYactZnDgYRWT5FAgeZhPm7RXk3YjzuO-vYkomEndDzyYjHJtmV3Fyw12CtyJq19OYlfd0tVLI/s1600/Fig2_Vendor_remarks_log_tracking_delivery.png" />

*Vendor audit log capturing delivery timings, staffing volume changes, service notes, and unique month+vendor lookup keys.*

---

## ✨ Key Features

- **Dynamic Company & Vendor Filtering:** Dropdown selectors on `Dashboard` (`D2`, `D3`, `D4`, `G8`) drive 31-day `COUNTIFS` and `SUMIFS` meal aggregations automatically.
- **Attendance-Linked Per-Employee Cost (`PEC`):** Combines daily food expenditure with daily employee headcount from `Attandance Data` via `IFERROR(Spend / Attendance, 0)`.
- **Monthly GST Invoice Summary:** Aggregates trailing 3-month billable totals (`Invoice Amount`, `2.5% CGST`, `2.5% SGST`, `Total Amount`) paired with automated `Remark Data` lookups.
- **Menu & Rate Validation:** Centralizes synthetic client companies, catering vendors, order types, and GST percentages inside the unlocked `Validation` tab.

---

## 🛡️ Educational Demonstration & Data Safety Notice

All vendor names, corporate accounts, employee codes (`EMP-001`..`EMP-035`), meal counts, rates, and invoice totals in this repository are 100% synthetic demonstration models created for training purposes. Never upload confidential corporate data or personal employee records to public repositories.
