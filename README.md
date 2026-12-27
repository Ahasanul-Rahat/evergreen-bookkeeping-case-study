# Full-Cycle Bookkeeping Case Study: E-commerce SME

**QuickBooks Online | Xero | Shopify | Stripe | PayPal | Sales Tax | A/R & A/P | Bank Reconciliation | Month-End Close**

> **Disclaimer:** Evergreen Trail Outfitters LLC is a fictional company. All data is illustrative and created for portfolio demonstration.

## Summary

A simulated US online retailer (about $90K/month revenue) arrived with three months of unreconciled books. I rebuilt the books end to end: chart of accounts, A/R and A/P, Stripe and PayPal netting, sales tax, bank and card reconciliations, and month-end close.

| Metric | Result |
|---|---|
| Period covered | Sep-Nov 2026 (3 months) |
| Transaction lines processed | About 500 |
| Reconciliation variance | $0.00 |
| Nov 2026 net revenue | $92,000 |
| Gross margin / Net margin | 50.2% / 7.1% |
| Reported result (before) vs. actual (after) | Loss of $7,901 vs. profit of $6,505 |

## Challenge

- Stripe and PayPal deposits sat in Uncategorized Income, hiding fees and refunds.
- Sales tax was recorded as revenue.
- A vendor bill and its payment were entered twice.
- The Amex card was unreconciled for three months and included personal charges.
- The owner's draw was booked as payroll; contractors had no 1099 tracking.

## Action

1. Redesigned a 47-account chart of accounts for e-commerce.
2. Set up Stripe and PayPal clearing accounts to separate gross sales, refunds and fees.
3. Voided duplicates and managed A/R and A/P aging.
4. Moved sales tax to a liability account and built a monthly roll-forward.
5. Reconciled checking and Amex for Sep, Oct and Nov.
6. Posted month-end entries: depreciation, prepaid insurance, accrued payroll, loan split, COGS.
7. Locked each closed period and produced the final reports.

![Project workflow](screenshots/project_flow_diagram.png)

## Result

![Net income before and after](screenshots/chart_net_income_before_after.png)

![November operating expenses](screenshots/chart_nov_opex_breakdown.png)

- Cash, card and payables now agree to statements.
- Hidden costs surfaced: $3,800 in processing fees and a $6,100 sales tax liability.
- KPIs delivered: advertising 10.9% of revenue, merchant fees 4.1%, about 2.0 months of fixed-cost cash runway.

## Report Previews

Previews generated from the sample data. Live QuickBooks Online / Xero screenshots are in the folders below.

| Before | After |
|---|---|
| ![Before financials](screenshots/01_before_pl_bs_issues.png) | ![After P&L](screenshots/05_after_p01.png) |

![Bank and card reconciliation](screenshots/02_bank_card_reconciliation.png)

![A/R and A/P aging](screenshots/03_ar_ap_aging.png)

![Sales tax report](screenshots/04_sales_tax_report.png)

## Repository Guide

| Folder | Contents |
|---|---|
| `data/` | 11 CSV files (chart of accounts, bank, card, processors, A/R, A/P, journal entries) |
| `reports/` | PDF reports (before, reconciliation, aging, sales tax, after) |
| `presentation/` | Full portfolio presentation (PDF) |
| `screenshots/` | Report previews and live QBO/Xero screenshots |
| `docs/` | Month-end checklist, reconciliation notes, sales tax workflow |
| `diagrams/` | Project workflow diagram |

## Tools

QuickBooks Online, Xero, Shopify, Stripe, PayPal, Excel/CSV.

## Contact

[Your Name] | [LinkedIn URL] | [Email]
