# Logistics & Courier Analytics Dashboard 2025

Project analyzing the performance of courier services (Fan Courier, Cargus, DHL, Sameday) on the Romanian market for 2025. The Power BI dashboard provides clear visibility into profitability, delivery times, and customer behavior.

## ETL Process

Raw data was extracted from the initial Excel dataset. The Power Query processing phase included data cleaning and normalization, removal of duplicate records, handling of missing values, and data type consistency checks for all numeric and text attributes.

## Data Model

The architecture uses a star schema optimized for analytical queries. A single fact table, `FactDeliveries`, records all delivery transactions. This table connects directly to six dimension tables (`DimDate`, `DimCustomer`, `DimCourier`, `DimRegion`, `DimService`, `DimDriver`).

## Implemented DAX Formulas

- `Average Delivery Days = AVERAGE(FactDeliveries[DeliveryDays])`
- `AVG Revenue per Delivery = DIVIDE([Total Revenue], [Total Deliveries])`
- `AVG Weight KG = AVERAGE(FactDeliveries[WeightKG])`
- `Card = [Total Deliveries] - [COD Deliveries]`
- `COD % = DIVIDE([COD Deliveries], [Total Deliveries])`
- `COD Deliveries = CALCULATE([Total Deliveries], FactDeliveries[IsCOD]="Yes")`
- `Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)`
- `Revenue per Customer = DIVIDE([Total Revenue], [Distinct Customers])`
- `SLA Breaches = SUM(FactDeliveries[SLA_Breached])`
- `SLA Compliance % = 1 - DIVIDE([SLA Breaches], [Total Deliveries])`
- `Total Cost = SUM(FactDeliveries[CostRON])`
- `Total Deliveries = COUNTROWS(FactDeliveries)`
- `Total Profit = [Total Revenue] - [Total Cost]`
- `Total Revenue = SUM(FactDeliveries[RevenueRON])`

## Dashboard Pages

### 1. Overview

This page highlights core financial metrics and overall business health.
**Insight:** DHL records a profit margin of -24.38%, while Sameday achieves the highest profit margin in the group at +29.20%.

![Overview](image_1.png)

### 2. Courier Performance

This section evaluates the operational efficiency and reliability of the logistics providers.
**Insight:** Sameday delivers the fastest average time (2.33 days). DHL shows the slowest average delivery time (3.47 days).

![Courier Performance](image_2.png)

### 3. Customer & Region

The page details the geographic distribution of orders and customer payment preferences.
**Insight:** Card payments dominate, representing 81.78% of the total. Regionally, the South generates the highest order volume (4513), and the South-West generates the lowest volume (1050).

![Customer & Region](image_3.png)
