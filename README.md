# The Credit Hold Decision

## The problem

You are a Data Engineer supporting a global Finance team. The Global Credit & Collections Leader sends this message:

> “Our DSO has blown out. It was around 65 days in February and it's over 72 now. When I look at the aging, India and UK look terrible, with huge amounts showing as long overdue. I want to put all India and UK customers on credit hold from Monday until they clear their overdue balances. Data Engineering, please confirm the numbers by Friday so the credit team can send the letters.”

**Should the company proceed with the proposed credit hold for India and UK customers?** Use the data to recommend **Go, No-Go, or a Modified Plan**, and explain why. A *credit hold* means temporarily stopping further sales on credit.

You have invoice and payment data from October 2025 through June 2026, covering multiple companies and currencies. Your job is to write code that produces the three results below, then use those results to support your recommendation.

## Your tasks

Produce these three outputs. All amounts must be in **USD**.

1. **Customer AR summary:** One table with `customer_id`, `customer_name`, `country`, `total_invoice_amount`, `total_payment`, and `outstanding_amount` (total invoice amount minus applied payments). *AR (accounts receivable)* is money customers still owe.
2. **AR aging report as of 30 June 2026:** For each customer, show `customer_id`, `customer_name`, and outstanding amounts in these buckets based on days past the invoice `due_date`: `current_bucket` (not yet due), `1–30 days late`, `31–60`, `61–90`, and `over 90`.
3. **DSO as of 30 June 2026:** Calculate one company-wide *Days Sales Outstanding (DSO)* value. DSO estimates how many days of recent sales remain unpaid.

Use **30 June 2026** as the reporting cutoff for all outputs. Include only invoices and payments dated on or before that date.

### DSO formula

`DSO = (Open AR at month-end / Invoiced sales in that month and the preceding two months) × Calendar days in those three months`

For June 2026, the sales window is **April–June 2026**, or **91 calendar days**. Open AR at month-end can include unpaid invoices from earlier months. AR aging buckets are **not** part of this calculation.

## Data provided

The repository contains five source CSV files and a data dictionary:

| File | What it contains |
| --- | --- |
| `ar_invoices.csv` | Invoices and credit notes, including dates, customer, amount, currency, and company |
| `cash_receipts.csv` | Payments, including receipt dates and linked invoice numbers |
| `customer_master.csv` | Customer names and countries |
| `company_codes.csv` | Company, region, and local currency details |
| `fx_rates.csv` | Monthly currency conversion rates |
| `data_dictionary.csv` | Column definitions |

Use `customer_id` to connect customers to invoices; use and invoice number to connect `cash_receipts`(payments) to invoices. One invoice may have multiple payments.

**Calculation rules:**
- Convert amounts to **USD** before aggregating across currencies. Use the invoice month's `avg_rate` for both the invoice and its linked payments. Use the FX rate direction documented in the source data.
- Source dates are text and may use different formats. Parse them appropriately and briefly document any assumptions or records you cannot process. Do not silently discard records.
- Avoid double-counting invoice amounts when multiple receipts belong to one invoice.
- Deduct only **applied** payments when calculating outstanding AR. Report unapplied payments separately in your results.

You may use **Python, SQL, or Pandas**, with any Python environment or SQL database. No specific platform is required. Your code should be runnable and reproduce the submitted results.

## What to submit

Email **one ZIP file**, named `YourName_CaseB.zip`, containing:

- **`Results.xlsx`**: One worksheet containing your **full name**, **Case B: The Credit Hold Decision**, all three outputs, and your **Go / No-Go / Modified Plan** recommendation with a short explanation and supporting numbers. Label each result clearly; include units (USD and days).
- **`code/`**: Your Python and/or SQL files, plus a short text file explaining how to run them and any important assumptions.

Keep the recommendation concise. If you used AI tools, briefly state which tools you used, for what, and how you checked their output. You should be able to explain your submitted code.

**Time allowed:** 48 hours.

*All company, customer, and financial data is fictitious and provided for this exercise only.*
