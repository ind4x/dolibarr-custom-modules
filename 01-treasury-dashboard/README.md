# Treasury Dashboard (`tresoreriemensuelle`)

Dolibarr ERP/CRM module for monthly cash-flow tracking, annual financial synthesis, and overdue invoice monitoring. Packaged in [`tresorerie.zip`](tresorerie.zip).

## Capabilities

- **Monthly summary board**: Realized and forecasted cash flows for the current month — tax-inclusive inflows, VAT collected on inflows, supplier outflows, special charges/expenses, estimated VAT disbursements on debits, and net monthly balance.
- **Annual overview**: Month-by-month summary table with annual totals and a calendar-year selector.
- **Overdue tracking**: Dedicated tables for overdue customer and supplier invoices.
- **Forecast vs. realized separation**: Distinct lists for projected transactions and completed entries.
- **Charts**: Embedded monthly cash-flow synthesis and weekly commercial activity charts.

## Prerequisites

- Dolibarr ERP/CRM `7.0+`
- Active native modules: **Invoices** (`facture`), **Banks and Cash** (`banque`), **Expense Reports** (`ndfp`), and **Taxes, VAT, and Social Dividends** (`tax`).

## Installation

1. Extract [`tresorerie.zip`](tresorerie.zip) and copy the `tresoreriemensuelle` folder into Dolibarr's `custom/` directory:

```bash
unzip tresorerie.zip
sudo cp -r tresoreriemensuelle /var/www/html/dolibarr/htdocs/custom/
sudo chown -R apache:apache /var/www/html/dolibarr/htdocs/custom/tresoreriemensuelle
```

2. Sign in to Dolibarr as an administrator, open **Home > Setup > Modules/Applications**, and enable **Tableau de Bord Trésorerie**.
3. Under **Home > Users & Groups**, grant the **View the treasury dashboard** permission to the target users or groups.

## Usage

After activation, a **Treasury** (*Trésorerie*) entry appears in the top navigation bar:

- **Treasury > Monthly view**: Current month breakdown and charts.
- **Treasury > Annual view**: Full-year monthly summary with a fiscal year selector.
