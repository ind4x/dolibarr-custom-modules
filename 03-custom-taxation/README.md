# Custom Tax Label (`customtax`)

Dolibarr module that overrides static global tax labels by letting you set a per-invoice tax acronym (such as `TVA`, `VAT`, `GST`, or `Sales Tax`) rendered through a custom ODT invoice template. Packaged in [`customtax.zip`](customtax.zip).

## Installation

1. Extract [`customtax.zip`](customtax.zip) and copy the `customtax` directory into Dolibarr's `custom/` folder:

```bash
unzip customtax.zip
sudo cp -r customtax /var/www/html/dolibarr/htdocs/custom/
sudo chown -R apache:apache /var/www/html/dolibarr/htdocs/custom/customtax
```

2. In Dolibarr, open **Home > Setup > Modules/Applications** and enable **CustomTax**.

## Required Configuration

### 1. Create the Invoice Extrafield

Open **Home > Setup > Modules/Applications > Invoices and Credit Notes** (setup icon), select **Complementary attributes (invoices)**, and add a new attribute with these exact values:

| Field | Value |
| --- | --- |
| Label / Translation key | `Tax Name` |
| Attribute code | `custom_tax_name` |
| Type | `String (1 line)` |
| Default value | `TVA` |
| Visibility | `1` |

### 2. Upload the ODT Document Template

In the same **Invoices and Credit Notes** setup screen, open the **Document models** tab, upload the `.odt` template provided with the module, and click **Add model**.

## Usage

1. Create or edit an invoice and enter the desired tax acronym in the **Tax Name** field.
2. Under document generation, select the uploaded ODT model in **Model to use** and click **Generate**.
