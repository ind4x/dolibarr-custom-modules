# Custom Intervention Report PDF Templates

Custom Dolibarr PDF document models (*Procès-Verbaux d'Intervention*) for field service cards, packaged in [`Models.zip`](Models.zip) (`pdf_perso.modules.php` and `pdf_perso_duree.modules.php`).

## What the Templates Add

- Structured corporate PDF layout for intervention cards (`fichinter`).
- Automatic rendering of custom intervention metadata (type, technician, subject, location, contract number, quarter).
- Chronological start time, end time, and total duration calculation derived from logged intervention task lines.

## Required Extrafields

Before enabling the template, open **Home > Setup > Modules/Applications > Interventions** (setup icon), select **Complementary attributes (Interventions)**, and create these six `String (1 line)` attributes:

| Label | Attribute Code |
| --- | --- |
| Intervention type | `typeintervention` |
| Technician / Assignee | `intervenant` |
| Subject | `objet` |
| Location | `lieu` |
| Contract number | `numeromarche` |
| Quarter | `trimestre` |

## Installation

PDF document models go into Dolibarr's core `fichinter/doc/` directory rather than `custom/`:

```bash
unzip Models.zip
sudo cp pdf_perso.modules.php pdf_perso_duree.modules.php /var/www/html/dolibarr/htdocs/core/modules/fichinter/doc/
sudo chown apache:apache /var/www/html/dolibarr/htdocs/core/modules/fichinter/doc/pdf_perso*.modules.php
sudo chmod 644 /var/www/html/dolibarr/htdocs/core/modules/fichinter/doc/pdf_perso*.modules.php
```

## Activation and Usage

1. In **Home > Setup > Modules/Applications > Interventions**, scroll to **Interventions cards document models**, enable the custom model (and optionally star it as the default).
2. Fill out the custom fields and dated/timed task lines on an intervention card.
3. Select the custom model in the document generation dropdown and click **Generate**.
