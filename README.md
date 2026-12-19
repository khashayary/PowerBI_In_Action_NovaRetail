# Power BI in Action | NovaRetail Malaysia

**From raw data to business intelligence**

A practical Power BI project developed for the **Power BI in Action** webinar, delivered on 19 December 2026. Follow a complete retail analytics workflow, from preparing raw Excel data to building a validated data model, writing DAX measures and designing an interactive business intelligence report.

**Presented by Khashayar Yazdani, MCT**  
Microsoft Certified Trainer | KayPowerHub

| Webinar | Details |
| :--- | :--- |
| Date | 19 December 2026 |
| Duration | 90 minutes |
| Tools | Microsoft Power BI Desktop, Power Query, DAX and Microsoft Excel |
| Level | Beginner to intermediate |
| Scenario | NovaRetail Malaysia, a fictional retail business |
| Reporting period | January 2025 to November 2026 |
| Currency | Malaysian Ringgit (RM) |

## Dashboard preview

![NovaRetail Malaysia interactive Power BI sales analytics dashboard](Dashboard_Preview.png)

## Business scenario

NovaRetail Malaysia operates across eight retail stores and multiple sales channels. Management needs a reliable view of sales performance, profitability, customer transactions and the impact of discounts to support better business decisions.

The objective is to build a Power BI report that answers the following questions:

1. How much revenue and gross profit does the business generate?
2. Which product categories, stores, regions and sales channels perform best?
3. Which categories achieve the highest profit margins?
4. How does profitability vary across discount bands?
5. How does sales performance in 2026 compare with the equivalent period in 2025?

## Learning outcomes

By completing this project, you will be able to:

1. Import and profile Excel data in Power Query.
2. Identify duplicate records, missing values and inconsistent categories.
3. Transform and validate data using repeatable applied steps.
4. Design a star schema with active relationships and a dedicated calendar table.
5. Create business measures in DAX, including profitability and time intelligence.
6. Design an interactive report with KPI cards, visuals, slicers and conditional formatting.
7. Reconcile dashboard results against verified business metrics and communicate insights.

## Repository resources

| File | Description |
| :--- | :--- |
| [KayPowerHub_NovaRetail_PowerBI_Webinar_Dataset.xlsx](KayPowerHub_NovaRetail_PowerBI_Webinar_Dataset.xlsx) | Synthetic retail dataset containing sales, product and store records. |
| [Practical_Guide.pdf](Practical_Guide.pdf) | Complete illustrated guide with step by step instructions, validation checkpoints and a final business challenge. |
| [Calendar_Table.dax](Calendar_Table.dax) | Calendar table expression, date attributes and sorting instructions. |
| [Business_Measures.dax](Business_Measures.dax) | Ten business measures, including sales, gross profit, profit margin and annual growth. |
| [NovaRetail_Theme.json](NovaRetail_Theme.json) | Custom Power BI report theme using a KayPowerHub palette of yellow, navy and slate blue. |
| [Dashboard_Preview.png](Dashboard_Preview.png) | Preview of the Power BI dashboard. |
| [Data_Model.png](Data_Model.png) | Screenshot of the data model and relationships. |

## Dataset overview

| Source table | Rows | Key information |
| :--- | ---: | :--- |
| SalesData | 2,532 | Transaction ID, order date, product, store, sales channel, quantity, unit price, unit cost and discount |
| ProductsData | 24 | Product ID, product name, category, brand, list price and standard cost |
| StoresData | 8 | Store ID, store name, state, region and store type |

This dataset intentionally includes data quality issues for practical learning:

| Quality check | Expected result |
| :--- | ---: |
| Raw sales records | 2,532 |
| Duplicate sales records removed | 12 |
| Valid unique transactions | 2,520 |
| Missing discounts replaced with zero | 30 |
| Standardized sales channels | 3 |

**Data disclaimer:** All records are synthetic and created for educational purposes. The company and business results are fictional.

## Data model

The project uses a star schema with a central Sales fact table and three dimensions: Products, Stores and DimDate.

![Power BI star schema showing the Sales fact table and related dimensions](Data_Model.png)

| Dimension key | Fact table key | Relationship |
| :--- | :--- | :--- |
| Products[ProductID] | Sales[ProductID] | One to many |
| Stores[StoreID] | Sales[StoreID] | One to many |
| DimDate[Date] | Sales[OrderDate] | One to many |

Use active relationships with single direction filtering from each dimension to the Sales table. Mark DimDate as the date table and configure chronological sorting of month labels.

## DAX measures

The measure reference file contains the following ten expressions. Create each measure separately in Power BI Desktop in the order listed.

| Measure | Business purpose |
| :--- | :--- |
| Gross Sales | Revenue before discounts |
| Net Sales | Revenue after discounts, rounded to two decimal places at the transaction level |
| Total Cost | Cost of products sold |
| Gross Profit | Net sales less product cost, excluding operating expenses |
| Profit Margin % | Gross profit divided by net sales |
| Total Transactions | Distinct transaction count |
| Total Units Sold | Total quantity sold |
| Total Discount | Difference between gross and net sales |
| Sales LY | Net sales for the equivalent period in the previous year |
| Sales Growth % | Percentage change in net sales versus the equivalent prior year period |

Example measure:

```dax
Gross Profit =
[Net Sales] - [Total Cost]
```

For accurate year comparison, filter the date range to 1 January through 30 November 2026. The calendar includes full years 2025 and 2026, but the dataset ends in November 2026.

## Practical workflow

### 1. Download the project

Use the repository's **Code > Download ZIP** option, extract the files and open Power BI Desktop. Keep the Excel workbook, DAX reference files and theme together. Start with the [practical guide](Practical_Guide.pdf).

### 2. Import and inspect

Connect to the Excel workbook using **Get data > Excel workbook**. Select SalesData, ProductsData and StoresData. Choose **Transform Data** and rename the queries to Sales, Products and Stores.

Review the column types, quality, distribution and profile across the entire dataset.

### 3. Prepare the data

Remove exact duplicate transactions using TransactionID, trim and standardize SalesChannel, and replace missing DiscountPct values with zero for this specific scenario. Create a DiscountBand column:

* High Discount: DiscountPct is greater than or equal to 0.20.
* Standard Discount: DiscountPct is less than 0.20.

Validate the cleaning results and select Close & Apply.

### 4. Model the data

Create DimDate using [Calendar_Table.dax](Calendar_Table.dax), build the three relationships and configure date sorting.

### 5. Build DAX measures

Use [Business_Measures.dax](Business_Measures.dax) to create the ten measures individually. Format monetary measures in RM and percentages to two decimal places.

### 6. Design the report

Import [NovaRetail_Theme.json](NovaRetail_Theme.json) using the theme import option in Power BI Desktop. Build KPI cards for net sales, gross profit, profit margin and transactions.

Add visuals for monthly sales, product category performance, regional profitability, sales channels, discount bands and store performance. Add date, year, region, category and sales channel slicers. Check that report visuals respond correctly.

### 7. Validate and communicate

Clear all report filters and compare the report totals with the validation table below. Apply the equivalent period date filter for the growth calculation. Save your completed report and explain the business insights supported by the data.

## Expected results

These totals provide independent reconciliation checks for the cleaned dataset.

| Business metric | Expected value |
| :--- | ---: |
| Gross sales | RM 619,211.45 |
| Net sales | RM 571,199.42 |
| Total cost | RM 354,907.55 |
| Gross profit | RM 216,291.87 |
| Gross profit margin | 37.87% |
| Total discount | RM 48,012.03 |
| Total transactions | 2,520 |
| Total units sold | 4,522 |

### Equivalent period growth

| Metric | Value |
| :--- | ---: |
| Net sales, January to November 2025 | RM 227,192.35 |
| Net sales, January to November 2026 | RM 313,343.34 |
| Net sales growth | 37.92% |

### Key business insights

* Electronics generates the highest net sales at RM 241,047.32.
* Health and Beauty achieves the highest gross profit margin at 55.12%.
* KL City Centre is the leading store by gross profit at RM 51,381.80.
* Retail Store is the largest sales channel by net sales at RM 316,853.70.
* Transactions with high discounts have a lower aggregate margin than standard discount transactions. This is an association, not evidence that discounting alone causes the difference.

## Webinar recording

The webinar recording is being prepared for publication on YouTube. A link will be added here once the video is available.

## About the presenter

**Khashayar Yazdani, MCT**  
Microsoft Certified Trainer and Associate Professor

KayPowerHub brings practical, accessible learning to the Power BI and business analytics community through real world scenarios, demonstrations and reusable resources.

Connect with the presenter on the [Microsoft Fabric Community](https://community.fabric.microsoft.com/users/khashayar/615021).

## Acknowledgements and feedback

Thank you to everyone who participated in the **Power BI in Action** webinar.

If you find this project useful, consider starring the repository, sharing it with fellow learners or opening a GitHub issue with questions, feedback and suggestions for improvement.

**Created by Khashayar Yazdani, MCT | KayPowerHub | December 2026**
