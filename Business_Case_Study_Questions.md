# Case Study: E-Commerce & Logistics Operations Analysis

**Your role:** You're the Data Analyst for a UAE e-commerce operation. Management
wants answers — not code reviews. Use whatever tools/approach you want
(pandas, numpy, loops, whatever) — the business questions below are the brief.

**Files (in `ecommerce_raw_data.zip`):**
- `orders.csv` — order_id, customer_name, category, amount_aed, order_date, payment_status, region
- `couriers.json` — courier_id, name, vehicle_type, avg_rating, active
- `deliveries.xml` — order_id, courier_id, delivery_minutes, delayed, delivery_date

⚠️ Warning: this is real-world messy data — missing values, duplicate rows,
weird sentinel numbers, inconsistent date formats, mismatched IDs across
files. Part of the job is catching and fixing that before trusting any number.

---

## Section A — Data Quality (do this first, always)
1. How many rows are in each file? Are there any duplicate orders? How many,
   and should they be removed?
2. Is there any value in `amount_aed` that looks like an error/placeholder
   rather than a real price? What should you do about it?
3. How many orders are missing a `payment_status`? Does it make sense to drop
   those rows, or handle them another way?
4. Are all 3 files using consistent date formats? If not, fix it — you can't
   trust any "trend over time" answer until dates are real dates.

## Section B — Sales Performance
5. What is total revenue, and what's the average order value?
6. Which product category generates the most revenue? Which generates the
   least?
7. Which region has the highest number of orders? Which has the highest
   average order value (not the same thing — check both)?
8. Rank all regions from highest to lowest total revenue.
9. What % of orders fall into "Low", "Medium", and "High" spend tiers? (you
   decide the tier boundaries, justify them)
10. Is there a payment status that correlates with higher-value orders
    (e.g., are "Pending" orders typically smaller or larger)?

## Section C — Delivery / Logistics Performance
11. What % of deliveries are marked as delayed?
12. What's the average delivery time overall, and how does it differ between
    delayed vs. non-delayed deliveries?
13. Are there any orders that have NO matching delivery record at all? How
    many, and what might explain that (still processing? data error?)?
14. Is there a relationship between delivery time and order amount (e.g., do
    bigger orders take longer to deliver)?

## Section D — Courier Performance
15. Which courier has completed the most deliveries?
16. Which courier has the highest delay rate (% of their deliveries marked
    delayed)? Which has the lowest?
17. Does vehicle type (Bike/Car/Van) correlate with delay rate or average
    delivery time?
18. Is there a relationship between a courier's `avg_rating` and their actual
    delay rate? (i.e., do low-rated couriers actually perform worse?)

## Section E — Cross-File / Combined Analysis
19. Build one combined view that has, for every order: its amount, region,
    category, AND its courier + delivery performance. (Some orders won't have
    a courier yet — decide how to handle that, don't just silently drop them
    without noting it.)
20. Using that combined view: which region has the WORST delivery delay rate?
    Is it also a high-revenue region? (i.e., are we losing money/reputation
    where it matters most?)
21. Top 5 "best" couriers by a combined score of your own definition (you
    decide what "best" means — completed deliveries, low delay rate, rating —
    and justify your formula).

## Section F — Monthly/Trend View (stretch)
22. Build a month-by-region table of total revenue (rows = month, columns =
    region, or vice versa).
23. Is revenue trending up, down, or flat over the months in this dataset?
24. Which month had the worst average delivery delay? Any theory why (e.g.,
    higher order volume that month)?

## Section G — Pivot Tables (multidimensional view)
25. Recreate your Section F month-by-region revenue table using `pivot_table`
    instead of groupby+unstack. Compare: which approach felt cleaner to write?
26. Build a pivot table showing average `delivery_minutes` with **region**
    as rows and **category** as columns. Which region/category combo has the
    slowest average delivery?
27. Add a third dimension: bin `amount_aed` into spend tiers (reuse your
    Section A/B bucketing) and build a pivot table of **delay rate** with
    rows = region, columns = spend tier. Does delay rate get worse for
    higher-value orders in any particular region?
28. Use the `aggfunc` parameter to get TWO statistics at once in one pivot
    table (e.g., both `mean` and `count` of delivery_minutes per region) —
    so you can see the average AND how many deliveries that average is based
    on (a region with only 2 deliveries shouldn't be trusted the same as one
    with 80).
29. Add `margins=True` to one of your pivot tables above. What does the new
    "All" row/column tell you that you didn't have before, in one sentence?

## Section H — Time & Scheduling (operational angle)
30. Using Python's `time` module: write a small script that times how long
    your full cleaning pipeline (Section A steps) takes to run, using
    `time.time()` before/after and printing the elapsed seconds.
31. Convert one `order_date` value from your DataFrame into a Unix epoch
    timestamp, then convert it back to a `datetime` object using
    `datetime.fromtimestamp()`. Confirm you get the same date back.
32. Using `datetime` + `timedelta`: if today's date is the last order date in
    your dataset, what date would it be 30 days later (e.g., a "next
    restock/reorder" deadline)? What date was 30 days before the first order?
33. Format the oldest and newest order dates in your dataset into a
    human-readable string using `strftime`, e.g. `"21 October 2026"` or
    `"Oct 21, 2026 04:29 PM"` — pick a format and justify why it's readable
    for a business report.
34. Write a tiny "scheduler" simulation: using a `while` loop and
    `time.sleep(1)`, make a script that checks every second whether the
    current time has passed a target time you set 10 seconds in the future,
    then prints "Pipeline would run now" and stops. (This is the same pattern
    real cron-style automation uses — you're not actually running the full
    pipeline, just proving you understand the wait-and-check logic.)

---

## Deliverable
A short written summary (half page is fine) as if presenting to a manager:
top 3 findings + 1 recommendation, backed by the numbers above. Numbers
without a "so what" don't impress anyone in a real analyst job — the insight
is the actual skill being tested here.

Stuck on *how* to get an answer (not what the answer should be)? Tell me what
you tried and what broke — I'll help you debug, not hand you the line of code.
