# Selldone Excel Templates

![Selldone Excel — free bulk import templates for Selldone shops](https://raw.githubusercontent.com/selldone/excel/main/doc/banner-excel.jpg)

This wiki explains the free Excel templates for bulk importing data into shops on **Selldone® Business OS**. Fill a
template in Excel (or any spreadsheet app that saves `.xlsx`), upload it to your shop and Selldone adds or updates the
records for you. Templates cover products (simple, with variants and wholesale), inventory and price updates,
categories, customers and marketplace vendors.

## Start here

- First import? Follow [Getting Started](Getting-Started).
- Importing products? Use the [Product Import](Product-Import) column reference.
- Moving from Shopify or another spreadsheet? Read [Converting Existing Files](Converting-Existing-Files).

## Which template do I need?

| I want to... | Template | Guide |
|---|---|---|
| Import simple products | [`products-import-no-variants-small.xlsx`](https://github.com/selldone/excel/blob/main/Products/products-import-no-variants-small.xlsx) | [Product Import](Product-Import) |
| Import products with variants | [`products-import-variants-full.xlsx`](https://github.com/selldone/excel/blob/main/Products/products-import-variants-full.xlsx) | [Product Import](Product-Import) |
| Import a wholesale catalog with tiered prices | [`products-import-wholesaler.xlsx`](https://github.com/selldone/excel/blob/main/Products/products-import-wholesaler.xlsx) | [Product Import](Product-Import) |
| Convert a Shopify export | [`Wholesale with tiered prices.xlsx`](https://github.com/selldone/excel/blob/main/Products/Shopify/Wholesale%20with%20tiered%20prices.xlsx) | [Converting Existing Files](Converting-Existing-Files) |
| Convert any spreadsheet | [ChatGPT prompt](https://github.com/selldone/excel/blob/main/ChatGPT/README.md) | [Converting Existing Files](Converting-Existing-Files) |
| Update stock or prices | [`Inventory Update`](https://github.com/selldone/excel/tree/main/Inventory%20Update) templates | [Inventory Update](Inventory-Update) |
| Import categories | [`categories.xlsx`](https://github.com/selldone/excel/blob/main/Category/categories.xlsx) | [Category Import](Category-Import) |
| Import customers | [`customers-import.xlsx`](https://github.com/selldone/excel/blob/main/Customers/customers-import.xlsx) | [Customer Import](Customer-Import) |
| Import marketplace vendors | [`vendors-import.xlsx`](https://github.com/selldone/excel/blob/main/Vendors%20Import/vendors-import.xlsx) | [Vendor Import](Vendor-Import) |

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Download, fill and upload your first file. |
| [Product Import](Product-Import) | Every product column, variants, tiered pricing and a full example row. |
| [Converting Existing Files](Converting-Existing-Files) | Shopify column mapping and the ChatGPT conversion prompt. |
| [Inventory Update](Inventory-Update) | Bulk stock and price updates by SKU or with the full sheet. |
| [Category Import](Category-Import) | Categories and subcategories. |
| [Customer Import](Customer-Import) | Customers with levels, segments and addresses. |
| [Vendor Import](Vendor-Import) | Marketplace vendors with contact, bank and business details. |
| [FAQ](FAQ) | Common questions and import errors. |

![Bulk Import Example](https://raw.githubusercontent.com/selldone/excel/main/doc/import_excel.gif)

YouTube tutorial: [How to Bulk Import Products into Selldone](https://youtu.be/fREaoivgq0g)

## Where it fits

The templates are the no-code way to load data into a Selldone shop. Developers can do the same from code with the
[Backoffice SDK](https://github.com/selldone/backoffice-sdk), connect an ERP with the [ERP guide](https://github.com/selldone/erp),
or copy shop data to their own database with [Clone Sheet](https://github.com/selldone/clone-sheet).

[![Selldone open-source ecosystem](https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg)](https://github.com/selldone#ecosystem)

## Related projects

| Project | Description |
|---|---|
| [Backoffice SDK](https://github.com/selldone/backoffice-sdk) ([wiki](https://github.com/selldone/backoffice-sdk/wiki)) | Admin API client for custom dashboards and integrations. |
| [ERP](https://github.com/selldone/erp) ([wiki](https://github.com/selldone/erp/wiki)) | Guide and demos to connect ERP software to Selldone shops. |
| [Clone Sheet](https://github.com/selldone/clone-sheet) ([wiki](https://github.com/selldone/clone-sheet/wiki)) | Clone shop data into MariaDB/MySQL. |
| [GPT](https://github.com/selldone/gpt) ([wiki](https://github.com/selldone/gpt/wiki)) | Schema and guide to build a custom GPT for Selldone. |

## Next steps

- [Getting Started](Getting-Started)
- [Repository on GitHub](https://github.com/selldone/excel)
- [All Selldone repositories](https://github.com/selldone)
