# Inventory & Supply Chain Analysis using Excel

## Project Overview

This project analyzes inventory and supply chain data in Microsoft Excel: inventory value, stock movement, reorder status, warehouse comparison and February-to-March change, using data validation, KPI calculations, PivotTables and a dashboard.

## Business Objectives

- Analyze inventory value across warehouses and product categories.
- Monitor stock received, issued and closing quantities.
- Analyze records flagged for reorder.
- Compare recorded inventory value between February and March.
- Validate inventory data for consistency.
- Present key metrics and findings through a dashboard.

## Dataset Information

- **Dataset:** BeeProton Stock Register
- **Source:** [BeeProton Inventory Dataset](https://beeprotonai.info/resources/datasets/inventory/)
- **Records:** 1,000 rows, 15 columns
- **Period:** February–March 2026
- **Format:** CSV / Excel

The data covers five warehouses, six product categories and 120 SKUs.

### Key Columns

| Column | Description |
|---|---|
| month | Month of the record |
| warehouse | Warehouse identifier |
| sku | Stock Keeping Unit identifier |
| item_name | Product name |
| category | Product category |
| unit | Unit of measurement |
| opening_stock | Stock at the start of the month |
| received_qty | Quantity received |
| issued_qty | Quantity issued |
| closing_stock | Stock remaining at month end |
| reorder_level | Reorder threshold |
| needs_reorder | Source reorder flag |
| unit_cost | Cost per unit |
| stock_value | Recorded inventory value |
| supplier | Supplier name |

## Tools and Techniques

Microsoft Excel: formulas, validation checks, PivotTables, KPI calculations, bar and pie charts, dashboard design.

## Project Workflow

1. Imported the dataset into Excel.
2. Preserved the original data and created a separate validation sheet.
3. Checked stock movement and inventory value.
4. Checked reorder flags against an assumed threshold rule.
5. Checked that each month, warehouse and SKU combination is unique.
6. Calculated KPIs and created PivotTables.
7. Designed the dashboard.

## Data Validation

1. **Stock movement:** Closing = Opening + Received − Issued. All 1,000 records passed.
2. **Reorder flag:** assumed rule is closing stock at or below reorder level. One record did not match (February 2026, WH-Delhi, SKU-1070, Measuring Tape 5m (Bulk): closing 225, reorder level 225, flag FALSE). The source flag was retained; the source system may treat equality differently.
3. **Inventory value:** recorded value was compared with closing stock × unit cost. All records passed within the selected tolerance. This does not establish the source system's exact valuation method.
4. **Duplicates:** no exact duplicate rows, and all 1,000 month-warehouse-SKU combinations were unique.

## Key Performance Indicators

| KPI | Value | Basis |
|---|---:|---|
| Closing Stock Value | ₹8,73,24,920.01 | March 2026 |
| Closing Stock Units | 135,805 | March 2026 |
| Units Issued | 118,139 | Feb–Mar |
| Units Received | 134,661 | Feb–Mar |
| Inventory Records | 1,000 | Feb–Mar |

Stock value and closing units are balances at a point in time, so they show March only. Units issued and received are movements, so they cover both months.

## Key Findings

### 1. Inventory Value by Warehouse (March 2026)

| Warehouse | Recorded Value |
|---|---:|
| WH-Kolkata | ₹1,88,23,811.79 |
| WH-Mumbai | ₹1,79,13,947.67 |
| WH-Delhi | ₹1,71,22,481.27 |
| WH-Pune | ₹1,70,17,149.83 |
| WH-Chennai | ₹1,64,47,529.45 |

WH-Kolkata held the highest value and WH-Chennai the lowest, a difference of about ₹23.76 lakh.

### 2. Inventory Value by Category (March 2026)

| Category | Recorded Value |
|---|---:|
| Electrical | ₹3,75,21,414.41 |
| Hardware | ₹1,54,32,061.36 |
| Cleaning | ₹91,17,346.86 |
| Packaging | ₹90,13,041.85 |
| Stationery | ₹82,36,614.95 |
| Grocery | ₹80,04,440.58 |

Electrical held about 43% of March value. A high value does not by itself indicate overstocking.

### 3. Reorder Status (March 2026)

| Reorder Flag | Records |
|---|---:|
| TRUE | 105 |
| FALSE | 395 |
| Total | 500 |

21% of March records (SKU-warehouse combinations) were flagged for reorder.

### 4. Monthly Inventory Value

| Month | Recorded Value |
|---|---:|
| February 2026 | ₹7,48,61,784.87 |
| March 2026 | ₹8,73,24,920.01 |

March value was about 16.65% higher than February. In units, receipts rose from 51,834 to 82,827 while issues stayed almost flat (59,085 to 59,054). The data does not show why receipts increased.

## Dashboard

- KPI cards: closing stock value and units (March); units issued, units received and records (Feb–Mar)
- Charts: value by warehouse, value by category and reorder status (March); value by month (February vs March)

![Dashboard](Dashboard.png)

## Business Value

The analysis helps stakeholders compare value across warehouses and categories, spot records that need reordering, check data consistency and follow month-to-month change.

## Limitations

- The dataset is synthetic and may not represent real business operations.
- Two months are not enough to show a trend or seasonality.
- The reorder check uses an assumed threshold rule.
- The value check uses a tolerance.
- The analysis is descriptive; it does not explain causes or prove that any category is overstocked.

## Repository Structure

```text
BeeProton-Stock-Register/
├── README.md
├── inventory_data.xlsx
└── screenshots/
    └── Dashboard.png
```
