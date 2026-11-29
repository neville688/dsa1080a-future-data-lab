# Data Dictionary — Merged Olist E-Commerce Dataset

| Column Name | Data Type | Description | Example Value | Missing Values / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `order_id` | object (string) | Unique identifier for each customer order | `e481f51cbdc54678b7cc49136f2d6af7` | 0 nulls; primary join key |
| `customer_id` | object (string) | Unique order-level customer identifier | `9ef432eb6251297304e76186b10a928d` | 0 nulls |
| `order_status` | object (string) | Current fulfillment state (`delivered`, `shipped`, `canceled`, etc.) | `delivered` | 0 nulls |
| `order_purchase_timestamp` | object (datetime) | Date and time when the order was placed | `2017-10-02 10:56:33` | Stored as string; convert to datetime in Week 3 |
| `order_approved_at` | object (datetime) | Timestamp when payment was approved | `2017-10-02 11:07:15` | 15 nulls |
| `order_delivered_carrier_date` | object (datetime) | Timestamp when order was handed to logistics carrier | `2017-10-04 19:55:00` | ~1,194 nulls (unshipped/canceled orders) |
| `order_delivered_customer_date` | object (datetime) | Actual delivery timestamp to the customer | `2017-10-10 21:25:13` | ~2,454 nulls (undelivered orders) |
| `order_estimated_delivery_date` | object (datetime) | Promised delivery date shown at checkout | `2017-10-18 00:00:00` | 0 nulls |
| `order_item_id` | int64 | Sequential item number within the same order | `1` | 0 nulls |
| `product_id` | object (string) | Unique product identifier | `87285b34884572647811a353c7ac498a` | 0 nulls; join key to products table |
| `seller_id` | object (string) | Unique merchant/seller identifier | `3504c0cb71d7fa48d967e0e4c94d59d9` | 0 nulls |
| `shipping_limit_date` | object (datetime) | Seller deadline to hand item over to carrier | `2017-10-06 11:07:15` | 0 nulls |
| `price` | float64 | Item selling price in Brazilian Real (BRL) | `29.99` | 0 nulls; right-skewed |
| `freight_value` | float64 | Shipping/freight cost charged for the item (BRL) | `8.72` | 0 nulls |
| `product_category_name` | object (string) | Product category label (in Portuguese) | `utilidades_domesticas` | ~1,603 nulls; needs standardization |
| `product_name_lenght` | float64 | Character count of product title | `40.0` | ~1,603 nulls |
| `product_description_lenght` | float64 | Character count of product description | `268.0` | ~1,603 nulls |
| `product_photos_qty` | float64 | Number of published product photos | `4.0` | ~1,603 nulls |
| `product_weight_g` | float64 | Product weight in grams | `500.0` | ~18 nulls |
| `product_length_cm` | float64 | Product package length in centimeters | `19.0` | ~18 nulls |
| `product_height_cm` | float64 | Product package height in centimeters | `8.0` | ~18 nulls |
| `product_width_cm` | float64 | Product package width in centimeters | `13.0` | ~18 nulls |
