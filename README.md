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

<img width="1280" height="2080" alt="project_flow_diagram" src="https://github.com/user-attachments/assets/832008cc-103d-4e57-bac3-648571678a58" />


## Result

<img width="850" height="510" alt="chart_net_income_before_after" src="https://github.com/user-attachments/assets/3f63f1af-e9aa-4cd9-b1e7-26b4fccc513b" />

<img width="1105" height="646" alt="chart_nov_opex_breakdown" src="https://github.com/user-attachments/assets/0de54385-5aba-450c-926e-f8619b4ff025" />


- Cash, card and payables now agree to statements.
- Hidden costs surfaced: $3,800 in processing fees and a $6,100 sales tax liability.
- KPIs delivered: advertising 10.9% of revenue, merchant fees 4.1%, about 2.0 months of fixed-cost cash runway.

## Report Previews

Previews generated from the sample data. Live QuickBooks Online / Xero screenshots are in the folders below.

| Before | After |
|---|---|
| <img width="935" height="1210" alt="01_before_pl_bs_issues" src="https://github.com/user-attachments/assets/a645a48a-7e34-4a6c-a1e0-ce9904a33733" />
 | <img width="935" height="1210" alt="05_after_p01" src="https://github.com/user-attachments/assets/dfbf4bec-765e-4c30-bc15-b2b7c09b8482" />
 |

<img width="935" height="1210" alt="02_bank_card_reconciliation" src="https://github.com/user-attachments/assets/d8a1bcb4-5cd5-421e-a3b7-2981cf27ea4b" />


<img width="935" height="1210" alt="03_ar_ap_aging" src="https://github.com/user-attachments/assets/a3ab302c-7223-4898-90f8-21342c661479" />


<img width="935" height="1210" alt="04_sales_tax_report" src="https://github.com/user-attachments/assets/588404d7-29c7-43f4-b711-991d6e6f68f5" />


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
