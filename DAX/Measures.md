# DAX Measures --- Brazilian E-Commerce Analysis

This file documents the DAX measures used in the Power BI e-commerce
analysis project.

## Customer Analysis

### Total Customers

``` dax
Total Customers = DISTINCTCOUNT(olist_customers_dataset[customer_unique_id])
```

Counts the distinct customers using the unique customer identifier.

### New Customers

``` dax
New Customers =
DISTINCTCOUNT(
    olist_customers_dataset[customer_unique_id]
)
```

Counts distinct customer IDs. This measure currently has the same
calculation as **Total Customers**.

### Repeat Customers

``` dax
Repeat Customers =
COUNTROWS(
    FILTER(
        VALUES(olist_customers_dataset[customer_unique_id]),
        CALCULATE(
            DISTINCTCOUNT(olist_orders_dataset[order_id])
        ) > 1
    )
)
```

Counts customers who have placed more than one distinct order.

### New Customers Total

``` dax
New Customers Total =
[Total Customers] - [Repeat Customers]
```

Calculates the number of customers who are not classified as repeat
customers.

### Repeat Rate

``` dax
Repeat Rate =
DIVIDE(
    [Repeat Customers],
    [Total Customers],
    0
)
```

Calculates the share of customers who placed more than one order.
Returns 0 if the denominator is zero.

### Customers by Type

``` dax
Customers by Type =
SWITCH(
    SELECTEDVALUE('Customer Type'[Customer Type]),
    "New Customer", [New Customers Total],
    "Repeat Customer", [Repeat Customers]
)
```

Returns the customer count for the selected customer type. It relies on
the `'Customer Type'` table and the two referenced measures.

## Sales & Orders

### Total Revenue

``` dax
Total Revenue = SUM(olist_order_items_dataset[price])
```

Calculates total item revenue by summing the item prices. Freight and
payment amounts are not included in this measure.

### Total Payments

``` dax
Total Payments = SUM(olist_order_payments_dataset[payment_value])
```

Calculates the total recorded payment value.

### Total Orders

``` dax
Total Orders = DISTINCTCOUNT(olist_orders_dataset[order_id])
```

Counts distinct orders.

### Average Order Value

``` dax
Average Order Value = DIVIDE([Total Payments], [Total Orders], 0)
```

Calculates average payment value per order. Returns 0 if there are no
orders.

## Products & Freight

### Total Products Sold

``` dax
Total Products Sold = COUNTROWS(olist_order_items_dataset)
```

Counts the rows in the order-items table. This represents order-item
records, rather than necessarily distinct product types.

### Total Freight

``` dax
Total Freight = SUM(olist_order_items_dataset[freight_value])
```

Calculates the total freight value across order items.

## Customer Reviews

### Average Review Score

``` dax
Average Review Score = AVERAGE(olist_order_reviews_dataset[review_score])
```

Calculates the average customer review score.

------------------------------------------------------------------------

## Notes

-   Measures are listed using the names and formulas supplied for this
    project.
-   `New Customers` currently duplicates the calculation of
    `Total Customers`; `New Customers Total` is the measure that
    subtracts repeat customers.
-   `Average Order Value` uses `Total Payments` divided by
    `Total Orders`, while `Total Revenue` sums item prices. These are
    different business metrics.
-   Correct results depend on the relationships and filter context in
    the Power BI data model.
