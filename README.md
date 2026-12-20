# Dolibarr Custom Modules

Four extensions for the Dolibarr ERP/CRM, written during an internship at HTBS Africa. They cover cash-flow reporting, split payments across bank accounts, per-invoice tax labels, and a custom field-service report. Each folder ships a packaged module (zip) and its own README with the full setup steps.

| Folder | What it does | Package |
| :--- | :--- | :--- |
| [01-treasury-dashboard](01-treasury-dashboard/README.md) | Monthly cash-flow board and annual synthesis: inflows, VAT, supplier outflows, charges, overdue client and supplier invoices, charts | `tresorerie.zip` |
| [02-payment-split](02-payment-split/README.md) | Splits one invoice payment into two deposits on different bank accounts, with multi-currency handling and manual exchange rates (Dolibarr 14.0+) | `splitpayment.zip` |
| [03-custom-taxation](03-custom-taxation/README.md) | Lets users set the tax label (TVA, VAT, GST, Sales Tax) per invoice, rendered through a customized ODT template | `customtax.zip` |
| [04-intervention-report](04-intervention-report/README.md) | PDF model for field-service reports (Proces-Verbaux d'Intervention) with custom extrafields and automatic task timing | `Models.zip` |

## Notes on how they work

- Modules 01 to 03 are standard Dolibarr modules: unzip into `htdocs/custom/`, fix ownership for the web server user, then enable under **Home > Setup > Modules/Applications**.
- Module 04 is a PDF document model, not a custom module. Its `pdf_perso.modules.php` goes into `htdocs/core/modules/fichinter/doc/`, and six extrafields must be created on Interventions first (listed in its README).
- The payment split module uses direct SQL queries because Dolibarr 14's API does not support this multi-currency split.

Check each module README for version requirements before installing.

## License

MIT. See [LICENSE](LICENSE).

## Author

Youssef Fellah (ind4x_) - https://github.com/ind4x

## Collaborators

This is a solo repository with no other collaborators. Issues and pull requests are welcome.
