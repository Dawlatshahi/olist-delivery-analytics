# Project notes

## Instructor feedback on proposal (9 Dec 2026, 100/100)
"Accepted. Work locally first to do small experiment and verify everything works on PySpark, and then move to Dataproc for final experiment."

## Log
- 9 Dec: repo set up, data downloaded
- 12 Dec: Java 21 checked; Python venv created in .venv; PySpark 4.3.0 installed
- 12 Dec, step 1: Spark session starts; orders CSV loads with header and inferred schema; 99,441 rows; schema checked
- 12 Dec, step 2: groupBy order_status count; counts add up to 99,441
- 12 Dec, step 3: null check on order_delivered_customer_date by status; 8 delivered orders have no delivery date; 6 canceled orders do have one; other nulls match order status
- 12 Dec, step 4: order_id has 99,441 rows and 99,441 unique values; 0 duplicates
- 12 Dec, step 5: items file has 112,650 rows; inner join on order_id gives 112,650 rows
- 12 Dec, step 6: average days from purchase to delivery = 12.4 for delivered orders; max = 210 (outlier)
