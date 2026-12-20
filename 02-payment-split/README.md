# Payment Split (`splitpayment`)

Dolibarr `14.0+` module that splits a single customer invoice payment into two deposits across different bank accounts, supporting partial foreign-currency retention and manual bank exchange-rate conversion into local currency. Packaged in [`splitpayment.zip`](splitpayment.zip).

## Capabilities

- **Invoice action button**: Adds a **Split Payment** (*Ventiler un règlement*) button to validated invoice cards.
- **Dual-account routing**: Splits one received payment into two bank deposits targeting separate accounts.
- **Multi-currency conversion**: Converts the second split into the default local currency using the exact bank exchange rate entered by the operator, with live conversion previews.
- **Linked records**: Writes both payments, invoice links, extrafields, and bank ledger entries via direct SQL queries to work around Dolibarr `14.0+` multi-currency API constraints.

## Prerequisites and Database Schema

- Dolibarr ERP/CRM `14.0+` with **Banks and Cash** (`banque`) and **Invoices** (`facture`) enabled.
- An existing `llx_payment_extrafields` table in MySQL/MariaDB with a `batch_ref` column to group paired split transactions:

| Column | Type | Purpose |
| --- | --- | --- |
| `fk_object` | `INT` | Foreign key to `llx_paiement.rowid` |
| `batch_ref` | `VARCHAR` | Shared batch reference for the two split payments |

## Installation

1. Extract [`splitpayment.zip`](splitpayment.zip) and deploy the `splitpayment` directory:

```bash
unzip splitpayment.zip
sudo cp -r splitpayment /var/www/html/dolibarr/htdocs/custom/
sudo chown -R apache:apache /var/www/html/dolibarr/htdocs/custom/splitpayment
```

2. Open **Home > Setup > Modules/Applications** as an administrator and enable **Splitpayment**.

## Workflow

1. Open a validated unpaid or partially paid customer invoice and click **Split Payment** under **Add payment**.
2. Enter the **Total received amount** in the invoice's currency.
3. Configure **Split 1** (amount kept unconverted and target bank account) and **Split 2** (remaining amount, bank exchange rate, and target local bank account).
4. Click **Save payment** to create both payment records and bank ledger entries.
