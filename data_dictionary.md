# Data dictionary: data/eatgood_drop1.db

Read from the SQLite file with Python `sqlite3` on 2026-12-06.
6 tables. Orders cover business dates 2026-08-01 to 2026-10-31 (92 days).
Money columns ending in `_paise` are in paise (100 paise = 1 rupee).
A `?` means the meaning cannot be seen in the data; it is only a guess from the column name, or unknown.

## channels: 3 rows
One row = one sales channel a customer can order through.

| Column | Type | What we see |
|---|---|---|
| channel_id | INTEGER, primary key | 1, 2, 3 |
| channel_name | TEXT | `app`, `swiggy`, `zomato` |
| commission_pct | REAL | 0.0 (app), 0.21 (swiggy), 0.22 (zomato). A fraction, not a percent, despite the name. Share the channel takes from each order? |

## cities: 4 rows
One row = one city Eat Good operates in.

| Column | Type | What we see |
|---|---|---|
| city_id | INTEGER, primary key | 1, 4, 5, 6 (gaps: no 2, 3) |
| city_name | TEXT | Mumbai, Bengaluru, Chennai, Hyderabad |
| region | TEXT | `West` (Mumbai) or `South` (the other three) |

## kitchens: 75 rows
One row = one kitchen.

| Column | Type | What we see |
|---|---|---|
| kitchen_id | INTEGER, primary key | 1000 to 1177, not continuous |
| city | TEXT | City name as free text, **12 spellings of 4 cities**: `Mumbai`, `mumbai`, `Bombay`; `Bengaluru`, `Bangalore`, `bangalore ` (trailing space), `BLR`; `Chennai`, `chennai ` (trailing space); `Hyderabad`, `hyderabad`, `HYD`. There is no `city_id`, so it does not join to `cities` directly. |
| location_type | TEXT | `dense_residential` 35, `suburban` 16, `it_corridor` 14, `emerging` 4, `business_district` 4, `student` 2. Exact definitions? |
| capacity_tier | TEXT | `standard` 44, `small` 18, `large` 13. What sets the tier? |
| opened_date | TEXT (date `YYYY-MM-DD`) | 2023-04-01 to 2026-07-20; every kitchen opened before the first order in the file |
| serves_fresh | INTEGER (0/1) | 1 = 22 kitchens, 0 = 53. Items with `menu_line = 'fresh'` are only ever sold by kitchens with 1. |

## menu_items: 399 rows
One row = one dish on the menu.

| Column | Type | What we see |
|---|---|---|
| item_id | INTEGER, primary key | 5000 to 5399; **5216 is missing** (but 3,290 order lines use it) |
| item_name | TEXT | Dish name, all unique, e.g. `Mutton Korma` |
| menu_line | TEXT | `core` 247, `fresh` 152 (see `kitchens.serves_fresh`) |
| category | TEXT | 10 values: `indo_chinese`, `biryani`, `north_indian`, `desserts`, `breads`, `soup`, `smoothie`, `wrap`, `salad`, `protein_bowl` |
| price_rupees | REAL | 59 to 359 rupees. Note: rupees here, paise everywhere else. |
| is_veg | INTEGER (0/1) | 1 = vegetarian (236), 0 = non-veg (163) |

## orders: 343,986 rows
One row = one order, **but 1,370 orders appear twice** (342,616 distinct order_id). The two copies are identical except `_loaded_at`.

| Column | Type | What we see |
|---|---|---|
| order_id | INTEGER | 6999401 to 7787002; not unique (see above) |
| business_date | TEXT (`YYYY-MM-DD 00:00:00`) | Day the order counts for. Orders placed 00:00–01:59 count for the **previous** day (15,336 orders), so the business day seems to end at 2am. |
| order_ts | TEXT (`YYYY-MM-DD HH:MM:SS`) | When the order was placed |
| customer_id | INTEGER | 118,544 distinct customers. No customers table in this file. |
| kitchen_id | INTEGER | Joins to `kitchens`; all 75 kitchens have orders |
| channel_id | INTEGER | Joins to `channels`: app 150,575, swiggy 100,852, zomato 92,559 |
| order_status | TEXT | `delivered` 331,298, `cancelled` 12,688 |
| food_value_paise | INTEGER | Usually the sum of the order's `line_amount_paise` (1,035 orders don't match, mostly because of empty line amounts or negative quantities) |
| discount_paise | INTEGER | 0 to 7,262.55 rupees; never more than food value |
| delivery_fee_paise | INTEGER | 0 to 76 rupees; 0 on about 28% of orders |
| customer_outlay_paise | INTEGER | Always **more** than food − discount + delivery fee, by 22 to 157 rupees. What is the extra (tax? packaging? platform fee?)? |
| _loaded_at | TEXT (`YYYY-MM-DD HH:MM:SS`) | When the row was loaded into this file? Always 3 minutes to 6 days after `order_ts`. |

## order_lines: 864,535 rows
One row = one dish within one order (order_id + item_id is unique).

| Column | Type | What we see |
|---|---|---|
| order_id | INTEGER | Joins to `orders`; every order has at least one line |
| item_id | INTEGER | Joins to `menu_items`, except **5216** (3,290 lines, not on the menu) |
| quantity | INTEGER | 1 to 4, but **284 lines are negative** (−1 or −2), mostly on delivered orders. Returns or corrections? |
| unit_price_paise | INTEGER | Price per unit charged. On the app it usually equals the menu price; on swiggy/zomato it is usually menu price × 1.18. Some lines have other prices. Why? |
| line_amount_paise | INTEGER | Always quantity × unit_price_paise, but **871 lines are empty (NULL)** |
| _loaded_at | TEXT (`YYYY-MM-DD HH:MM:SS`) | When the row was loaded? Matches the order's `_loaded_at` for 99.6% of lines. |

## Problems to fix in silver
- `orders`: 1,370 duplicate order_ids (keep one, e.g. the latest `_loaded_at`).
- `kitchens.city`: 12 spellings → map to the 4 names in `cities`.
- `order_lines`: 871 NULL `line_amount_paise` (can be recomputed as quantity × unit price).
- `order_lines`: 284 negative quantities. Meaning `?`
- `order_lines`: item_id 5216 not in `menu_items`.
- `menu_items.price_rupees` is in rupees; other money is in paise.
