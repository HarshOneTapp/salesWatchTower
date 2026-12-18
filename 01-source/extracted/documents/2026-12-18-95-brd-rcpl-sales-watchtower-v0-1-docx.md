---
source_item_id: 95
message_id: "doc:SALES:01-source/documents/BRD-RCPL-Sales-Watchtower-v0.1.docx"
thread_key: "doc:SALES:01-source/documents/BRD-RCPL-Sales-Watchtower-v0.1.docx"
project: "SALES"
source_type: "brd"
doc_version: "v0.1"
from: ""
date: "2026-12-18T21:30:50.179860+00:00"
subject: "BRD-RCPL-Sales-Watchtower-v0.1.docx"
---

RCPL Sales Watchtower — Test Setup BRD
Version 0.1  |  Prepared for RCPL Sales Watchtower Setup Verification  |  13 December 2026
1. Background
RCPL Sales Watchtower is a single-screen sales monitoring application built to give a clear view of month-to-date (MTD) sales, outer-case volumes, and returns across RCPL categories, sales channels, and states.
Because live RCPL workspace data is not connected locally yet, this first release runs on a standalone laptop using a sample SQLite database seeded with dummy rows that match the exact column names and data types of the gold DSR view. Its purpose is to verify that the local database, backend API, and frontend screen connect and display metrics accurately before building full multi-page features.
2. Scope
In scope (this release): Create a local SQLite database (data/rcpl_dsr.db) with a single table (dsr_sales) using exact DSR column names.
UI components: Single-screen Sales Watchtower page with 3 top summary cards (Net Sales MTD, Total Cases, Returns / Reversals), 3 dropdown filters (Billing Month, Sales Group, State), and a Category Breakdown table.
Out of scope: Later releases will add multi-page drill-downs (Customer Risk, Discount, Market Share, Pricing & NRM), user sign-in, and live Databricks/PostgreSQL integration.
3. Requirements
Ref | Requirement | Notes
R-01 | Build the app with a Python (FastAPI) backend and React frontend running locally on a Windows laptop with no cloud dependencies. Include a setup script (scripts/setup_db.py) that creates data/rcpl_dsr.db with the dsr_sales table. | All SQL must be plain SQL compatible with both SQLite and PostgreSQL.
R-02 | The dsr_sales table must use the exact gold DSR column names: BILLING_DATE, BILLING_MONTH, NET_SALES, TAX_AMOUNT, NET_SALES_WITH_TAX, BILLED_QUANTITY, Outer_Case_Qty, Sales_Group, RCPL_Category, RCPL_Category_Code, PAYER_ID, PAYER_DESC, Payer_State, Payer_State_Name, Payer_City, Payer_District, Payer_Pincode, ASM_Name, SM, BILLING_TYPE, SALES_CATEGORY, BILLING_CATEGORY, SALES_UNIT, and COMPANY_CODE. | Seed data must include at least one return/reversal line (e.g., BILLING_TYPE = 'ZRRE') to test return calculations.
R-03 | Provide three filter dropdowns at the top of the screen:
• Billing Month (BILLING_MONTH, e.g., 202612, 202611 — defaults to the latest month)
• Sales Channel (Sales_Group, e.g., All, External-GT, External-MT)
• State (Payer_State_Name, e.g., All, Maharashtra, Karnataka, Uttar Pradesh, Gujarat, Andhra Pradesh) | Changing any filter updates both the top summary cards and the category table.
R-04 | Display three summary cards at the top based on the active filters:
• Net Sales (MTD): Sum of NET_SALES_WITH_TAX divided by 10,000,000 (1e7), formatted as ₹ Cr with 2 decimals (e.g., ₹ 22.00 Cr).
• Total Cases: Sum of Outer_Case_Qty, formatted with thousands separator and no decimals (e.g., 82,700).
• Returns / Reversals: Sum of NET_SALES_WITH_TAX divided by 1e7 for rows where BILLING_TYPE is in ('S1', 'ZRRE', 'ZIRE', 'YG2W', 'YGV1'), formatted as ₹ Cr with 2 decimals. | Net Sales (MTD) includes negative return lines so it reflects true net revenue.
R-05 | Below the summary cards, display a Category Breakdown table grouped by RCPL_Category and RCPL_Category_Code, sorted by Net Sales descending. Columns:
• Category Code (RCPL_Category_Code)
• RCPL Category (RCPL_Category)
• Net Sales (₹ Cr) (sum of NET_SALES_WITH_TAX ÷ 1e7, 2 decimals)
• Cases (sum of Outer_Case_Qty, integer with commas) | Empty or zero values display as '-'.
4. Table Structure (dsr_sales)
Column Name | Type | Description / Business Rule
BILLING_DATE | TEXT (Date) | Transaction billing date (YYYY-MM-DD); drives period reporting.
BILLING_MONTH | TEXT | Derived billing month in yyyyMM format (e.g., 202611, 202612).
NET_SALES | REAL | Net sales value in INR excluding tax.
TAX_AMOUNT | REAL | Tax amount in INR per billing line.
NET_SALES_WITH_TAX | REAL | Main revenue metric (= NET_SALES + TAX_AMOUNT); divide by 1e7 for ₹ Cr.
BILLED_QUANTITY | REAL | Billed quantity in sales unit; negative values indicate returns.
Outer_Case_Qty | REAL | Outer-case volume; 0 for non-case items.
Sales_Group | TEXT | Sales channel (External-GT, External-MT, Internal, Lotus, Export, etc.).
RCPL_Category | TEXT | Product category (Beverages, Bev 2.0, Biscuits, Confectionery, Staples, etc.).
RCPL_Category_Code | INTEGER | Numeric category identifier (1001–1017).
PAYER_ID / PAYER_DESC | TEXT | SAP customer code and standardized customer name.
Payer_State / Payer_State_Name | TEXT | State code (MAH, KA, UP, GJ, AP) and full state name used for filtering.
Payer_City / District / Pincode | TEXT | Customer geographic location fields.
ASM_Name / SM | TEXT | Area Sales Manager and Sales Manager assigned to the territory.
BILLING_TYPE | TEXT | SAP document type. S1, ZRRE, ZIRE, YG2W, and YGV1 are treated as returns/reversals.
SALES_CATEGORY | TEXT | Line classification: Gross Sales, Sales Return, Cancelled Invoice, Debit/Credit Note.
BILLING_CATEGORY / SALES_UNIT / COMPANY_CODE | TEXT | Billing category (A, L), unit of measure (CS, EA, KG), and SAP entity (9008, 9139, 9168).
5. Out of Scope
Connecting to live RCPL Databricks gold tables or refreshing real production data.
Login screens, role-based permissions, or user management.
Assigning alerts, logging action feedback, or editing sales records from the UI.
Cloud deployment or multi-page navigation.
6. Verification Checklist (Sample Seed Data)
Use these expected numbers with the 8-row sample seed dataset (filtered to BILLING_MONTH = 202612) to confirm your setup is working:
Screen Element | Expected Value (Dec 2026)
Database File | data/rcpl_dsr.db created cleanly by scripts/setup_db.py with 8 sample rows.
Net Sales (MTD) Card | ₹ 22.00 Cr (includes ₹ 22.39 Cr gross sales minus ₹ 0.39 Cr ZRRE return).
Total Cases Card | 82,700 cases (84,200 gross cases minus 1,500 returned cases).
Returns / Reversals Card | -₹ 0.39 Cr (1 return line under Beverages with BILLING_TYPE = ZRRE).
Category Table Rows | 6 categories shown: Staples Branded/Bulk/Trading (₹ 5.78 Cr), Beverages (₹ 4.31 Cr net), Bev 2.0 (₹ 3.47 Cr), Biscuits (₹ 3.30 Cr), Food And Snacks (₹ 2.83 Cr), and Confectionery (₹ 2.30 Cr).
Filter Check | Selecting State = 'Maharashtra' updates Net Sales (MTD) to ₹ 7.14 Cr across Beverages and Food And Snacks.
