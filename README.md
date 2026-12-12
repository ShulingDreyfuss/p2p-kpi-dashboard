# P2P KPI Dashboard (Power BI)

A Procure-to-Pay (accounts payable) dashboard built in Power BI. It tracks spend, on-time payment, past-due dollars, PO compliance and invoice cycle time, and it flags invoices to review before payment.

![P2P KPI Dashboard](dashboard.png)

## Business questions

- How much did we spend, and are we paying vendors on time?
- How much money is past due, and how old is it?
- Which vendors drive the most spend and the most late payments?
- Which invoices should be checked before payment (possible duplicates, no PO)?

## Data

- Practice data (made up for this project): 167 invoices from Aug to Nov 2026
- 4 tables: invoices, payments, purchase_orders, vendors
- As-of date for past due and aging: Nov 30, 2026

## Key findings

| Area | Finding | Action |
|---|---|---|
| Spend | $1.39M across 167 invoices | — |
| On-time payment | 89.0% (8 late of 73 paid). Improved every month: 79.3% (Aug) → 94.6% (Sep) → 100% (Oct) | Keep the new process in place |
| Past due | $314.6K across 45 invoices. Most ($247K) is only 1–30 days late, but $40K is 61–90 days late, all from August invoices | Follow up on the 61–90 day invoices first |
| Duplicates | 4 possible duplicate pairs (about $45.5K). 2 pairs were already paid twice ($22.3K) and 2 pairs are still open ($23.2K) | Request refunds for the paid pairs and block the open ones |
| PO compliance | 94.6%. 9 invoices have no PO; 5 are exceptions after excluding utilities | Ask the departments to raise POs before ordering |
| Vendors | Lowest on-time rates: CleanCity Janitorial (50.0%) and Pinnacle Software (66.7%) | Check the approval delays for these vendors |
| Data quality | One vendor is set up twice (Empire Office Products / EMPIRE OFFICE PRODUCTS INC). 2 invoices have no vendor name | Merge the vendor records and fix the missing names before payment |

## How I built it

1. **Power Query (clean and combine)**
   - Loaded the 4 Excel tables and removed helper columns
   - Merged payments (payment_date) and purchase_orders (department) with left outer joins, checking the row count (167) after each merge
   - Added a conditional column, `department_clean`, to label "No PO" and "PO not in PO list"
2. **DAX calculated columns:** invoice_status, on_time, cycle_days, days_past_due, aging_bucket (with aging_sort for the right order), invoice_month, clean_number, dup_count, exception_type
3. **DAX measures:** Total Spend, Paid Invoices, On-time Invoices, On-time %, Past-due $, Avg Cycle Days, PO Compliance %, plus text measures for the card notes
4. **Report:** KPI cards with notes that update with the filters, a monthly trend, a color-coded aging chart, vendor and exceptions tables, month and department slicers, and a Clear filters button
5. **Validation:** a separate Checks page. All 7 measures match the same numbers calculated in Excel and SQL

## Business rules

| Rule | Definition |
|---|---|
| Past due | Unpaid and the due date is before Nov 30, 2026 |
| On time | Paid on or before the due date |
| Cycle time | Days from invoice received to paid |
| Possible duplicate | Same vendor + same clean invoice number (trimmed, uppercase, no dashes) + same amount |
| No PO exception | Missing or invalid PO number, excluding the utilities vendor |

## Key DAX

```DAX
On-time % = DIVIDE([On-time Invoices], [Paid Invoices])

Past-due $ = CALCULATE([Total Spend], invoices[invoice_status] = "Past due")

PO Compliance % =
DIVIDE(
    CALCULATE(COUNTROWS(invoices), LEFT(invoices[po_number], 2) = "PO"),
    COUNTROWS(invoices)
)

dup_count =
CALCULATE(
    COUNTROWS(invoices),
    ALLEXCEPT(invoices, invoices[vendor_id], invoices[clean_number], invoices[invoice_amount])
)
```

## Screenshots

**Filtered to August 2026:** the cards, notes and charts all update.

![Dashboard filtered to August](dashboard_aug.png)

**Checks page:** the measures validated against Excel and SQL.

![Checks page](checks.png)

## Repository structure

```
p2p-kpi-dashboard/
├── README.md
├── p2p_kpi_dashboard.pbix            Power BI report
├── P2P_Practice_Data_version2.xlsx   Practice data
├── dashboard.png                     Screenshot: all months
├── dashboard_aug.png                 Screenshot: filtered to August
└── checks.png                        Screenshot: Checks page
```

## How to open

1. Download the repository and open `p2p_kpi_dashboard.pbix` in Power BI Desktop.
2. To refresh the data: **Home → Transform data → Data source settings → Change Source** → choose `P2P_Practice_Data_version2.xlsx` → **Refresh**.

## Next steps

- Load monthly invoice files from a folder, so a new month only needs a refresh
- Replace the fixed as-of date with `TODAY()` for a live dashboard
- Publish to the Power BI Service with a scheduled refresh

## Tools

Power BI Desktop (Power Query, DAX) · Excel · SQL (SQLite) for validation

---

**Shuling Dreyfuss** · [LinkedIn](https://www.linkedin.com/in/shulingdreyfuss) · [GitHub](https://github.com/ShulingDreyfuss)
