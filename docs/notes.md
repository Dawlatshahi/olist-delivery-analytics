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

- 12 Dec, step M1: MongoDB 7.0.50 runs in Docker (container olist-mongo, port 27017); pymongo connects

- 12 Dec, step M2: orders loaded into MongoDB (db olist, collection orders); 99,441 documents; example document checked
- 12 Dec, step M3: MongoDB group by order_status; counts match Spark step 2 (99,441 total)

- 12 Dec, M2 fix: pandas NaN became null (object cast before insert); 2,965 null delivery dates; M4 delivered-with-no-date query checked
- 12 Dec, step M4: delivered orders with null delivery date = 8; matches Spark step 3
- 12 Dec, step M5: find_one by order_id returns the expected document; first run 33.8 ms (no index)

- 12 Dec, step M6: index on order_id. Without index: COLLSCAN, median 13.85 ms (50 random orders). With index: FETCH via IXSCAN, median 0.79 ms.
- 12 Dec: MongoDB queries done: group by status (M3), null delivery date filter (M4), lookup by order_id (M5)
