# Converting Existing Files

Already have your products in another spreadsheet or in Shopify? This page shows two ways to convert them to the
Selldone product import format: a column mapping for Shopify exports and a ready-made ChatGPT prompt for any other file.

## From Shopify

The [Shopify folder](https://github.com/selldone/excel/tree/main/Products/Shopify) contains a guide and a sample file,
**Wholesale with tiered prices**
([`.xlsx`](https://github.com/selldone/excel/blob/main/Products/Shopify/Wholesale%20with%20tiered%20prices.xlsx),
[`.csv`](https://github.com/selldone/excel/blob/main/Products/Shopify/Wholesale%20with%20tiered%20prices.csv)), that
help you migrate products and use Selldone's tiered pricing.

### Steps

1. **Export your products from Shopify**: in the Shopify admin, go to **Products**, click **Export** and export
   **All products** as **CSV for Excel**.
2. **Open the exported file** in Microsoft Excel or a compatible spreadsheet program.
3. **Map Shopify columns to Selldone columns** with the table below. Rename or add columns as needed.
4. **Fill in additional fields**: add missing Selldone columns and data for tiered pricing, limits and other
   Selldone-specific features.
5. **Save and import into Selldone**: save the file, open your Selldone shop dashboard, go to **Products** and upload
   the file.

### Column mapping

| **Shopify Column** | **Selldone Column** | **Description** | **Required** |
|---|---|---|---|
| **Published** | **Status** | Product availability status. In Selldone, use **Open** for published products and **Close** for unpublished. | Yes |
| **Variant SKU** | **SKU** | Stock Keeping Unit identifier. | Yes |
| **Title** | **Title** | Product title. | Yes |
| **Variant Inventory Qty** | **Quantity** | Total product quantity available. | Yes |
| **Type** | **Type** | Product type. Use **PHYSICAL** for physical products. | Yes |
| **Variant Price** | **Price** | Base product price. | Yes |
| **Currency Code** | **Currency** | Currency of the price (e.g., **USD**, **EUR**). | Yes |
| **Body (HTML)** | **Content Description** | Product description. | Yes |
| **Image Src** | **Image** | Main product image URL. | Yes |
| **Additional Images** | **Images** | Additional product images URLs, separated by commas. | Optional |
| *(Custom Field)* | **Extra** | Extra product details in JSON format (e.g., dimensions). | Optional |
| *(Custom Field)* | **Lead Time** | Product shipping lead time. | Optional |
| *(Custom Field)* | **Limit Min** | Minimum order quantity limit per purchase. | Optional |
| *(Custom Field)* | **Limit Max** | Maximum order quantity limit per purchase. | Optional |
| *(Custom Field)* | **Price 1** to **Price 6** | Tiered prices for different quantity ranges. | Optional |
| *(Custom Field)* | **Qty 1** to **Qty 6** | Quantity thresholds for tiered pricing. | Optional |
| **Product Category** | **Category** | Product category. Should match categories in Selldone or be created accordingly. | Yes |
| *(Custom Field)* | **Image Contain** | Image contain flag (**TRUE** or **FALSE**). | Optional |

Fields marked as *(Custom Field)* are not standard in Shopify exports and need to be added manually.

### Formatting rules

- **JSON fields**: make sure JSON data in the **Extra** column is properly formatted, for example
  `{"length":10,"width":5,"height":2}`.
- **Boolean fields**: use **TRUE** or **FALSE** for fields like **Image Contain**.
- **Numeric fields**: prices and quantities must be numbers.

### Sample data row

| **Status** | **SKU** | **Title** | **Quantity** | **Type** | **Price** | **Currency** | **Content Description** | **Image** | **Images** | **Limit Min** | **Limit Max** | **Qty 1** | **Price 1** | **Qty 2** | **Price 2** | **Category** | **Image Contain** |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Open | PROD-001 | Sample Product | 500 | PHYSICAL | 10.00 | USD | High-quality sample item | http://example.com/images/prod1.jpg | http://example.com/images/prod1a.jpg, http://example.com/images/prod1b.jpg | 1 | 1000 | 10 | 9.50 | 50 | 9.00 | Electronics | TRUE |

In this example the product is published, 500 units are in stock, the order quantity is limited to 1–1000 units and
tiered discounts start at 10 units.

### The sample file

The sample `Wholesale with tiered prices` sheet has these columns: Publish, Status, SKU, Title, Ctn L, Ctn W, Ctn H,
Ctn Qty, Quantity, Ctn Weight, Extra, Production Time, Lead Time, Type, Currency, Price, Limit Min, Limit Max,
Price 1–6, Qty 1–6, Category, Content Description, Image, Picture 2–10, Images, Image Contain. In the sample row, the
carton dimensions and weight are also written as JSON in **Extra** (for example
`{"weight":22.04,"width":12,"length":20,"height":12}`) and the extra pictures are joined with commas in **Images**.

The full guide is in [`Products/Shopify/readme.md`](https://github.com/selldone/excel/blob/main/Products/Shopify/readme.md).

## From any spreadsheet with ChatGPT

The [ChatGPT folder](https://github.com/selldone/excel/blob/main/ChatGPT/README.md) contains a ready-to-use prompt.
Attach your file in ChatGPT and paste the prompt to get the file converted to the Selldone import format.

The prompt asks ChatGPT to:

1. **Rename your column headers** to the Selldone columns. It lists the required columns (**Title**, **Type**,
   **Price**, **Currency**, **Status**, **Image**) and all optional ones, and includes the full column reference.
2. **Modify data values** to the expected formats: numeric prices without currency symbols, currency codes such as
   `USD`, `Open`/`Close` status, `PHYSICAL` type, `TRUE`/`FALSE` booleans, `YYYY-MM-DD` dates and valid JSON.
3. **Exclude unnecessary columns**, such as Visits or Rate.
4. **Report missing required fields** and suggest default values.

Example transformation from the prompt:

| Product Name | Price | Stock | SKU | Description | Image URL |
|---|---|---|---|---|---|
| Blue Office Chair | $49.99 | 100 | BOF-CHAIR | Comfortable chair... | http://example.com/image1.jpg |

becomes

| Title | Type | Price | Currency | Status | Quantity | SKU | Content Description | Image |
|---|---|---|---|---|---|---|---|---|
| Blue Office Chair | PHYSICAL | 49.99 | USD | Open | 100 | BOF-CHAIR | Comfortable chair... | http://example.com/image1.jpg |

The prompt file also has a shorter version you can use when the full prompt is too long. Always review the converted
data before you import it.

## Next steps

- [Product Import](Product-Import)
- [Getting Started](Getting-Started)
- [FAQ](FAQ)
