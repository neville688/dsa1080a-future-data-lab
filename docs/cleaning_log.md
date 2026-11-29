# Data Cleaning Log — DSA 1080A

| Step | Issue Identified | Action Taken | Rationale | Rows Affected |
| :--- | :--- | :--- | :--- | :--- |
| **1. Deduplication** | Check for exact duplicate records | Applied `drop_duplicates()` across merged table | Prevents double-counting revenue and order counts | 0 duplicate rows found (112,650 retained) |
| **2. Date Parsing** | Six timestamp columns stored as `object` strings | Converted using `pd.to_datetime(..., errors="coerce")` | Enables accurate delivery lead-time and monthly time-series grouping | All 112,650 rows |
| **3. Category Normalization** | Portuguese category names with underscores and ~1,603 nulls | Mapped English translations, filled nulls with `"Uncategorized"`, replaced `_` with spaces, applied `.title()` | Ensures consistent grouping without dropping valid revenue records | ~1,603 null rows preserved |
| **4. Physical Dimensions** | ~18 missing values in product weight and package dimensions | Imputed missing values with column medians | Preserves full dataset scale while avoiding skew from extreme outliers | ~18 rows |
| **5. Delivery Lead Time** | No direct column measuring shipping speed | Computed `delivery_days` from `order_delivered_customer_date - order_purchase_timestamp` | Directly answers Research Question 3 on fulfillment speed | ~110,196 delivered rows |
| **6. Outlier Handling** | Extreme high-price luxury items (`price > Q3 + 1.5 * IQR`) | Flagged using boolean column `is_price_outlier` instead of deleting | Retains real high-value transactions and keeps row count at 112,650 (>= 15,000 minimum) | ~8,427 rows flagged |
