# Customer Import

The [`customers-import.xlsx`](https://github.com/selldone/excel/blob/main/Customers/customers-import.xlsx) template
imports your customer list, including customer level, segments and an address. This page lists the columns and the
sample values used in the template.

## Columns

| Column | Description | Sample value |
|---|---|---|
| **Name** | Customer's full name. | `Test customer` |
| **Phone** | Phone number. | `4571510000` |
| **Email** | Email address. | |
| **Level** | Customer level. | `BRONZE` |
| **Segments** | Customer segments, separated by commas. | `VIP,Local` |
| **Birthday** | Date of birth. | |
| **Sex** | Gender. | `Male`, `Female` |
| **Currency** | Preferred currency code. | `USD` |
| **Country** | Country code. | `US` |
| **State** | State or province. | `New York` |
| **City** | City. | `New York` |
| **Address** | Street address. | `PO12B` |
| **No** | House or building number. | `25B` |
| **Unit** | Unit or apartment number. | `17` |
| **Postal** | Postal or ZIP code. | `1200-137` |
| **Message** | Delivery note for the address. | |
| **Address Phone** | Phone number for the address. | |
| **Address Name** | Recipient name for the address. | |
| **Lat** | Latitude of the address. | |
| **Lng** | Longitude of the address. | |

Only **Name**, **Email** and **Sex** are filled in the second sample row, so you can leave unknown columns empty.

## Tips

- Use the same date format as other templates (`YYYY-MM-DD`) for **Birthday**.
- Use two-letter country codes (as in the `US` sample) and currency codes such as `USD`.
- Separate multiple segments with commas and no spaces, as in `VIP,Local`.

## Upload

Upload the file from your Selldone shop dashboard and review the imported customers.

## Next steps

- [Vendor Import](Vendor-Import)
- [Category Import](Category-Import)
- [FAQ](FAQ)
