# Domain context: Eat Good

Sources: a voice note from Bruce and Meera, and Bruce's written answers to our questions.
Only what they said is written here.

## The business
- Finance cares about delivered orders only.
- Swiggy and Zomato take a commission, but that is a different conversation, not for this report.
- Kitchens close at 2 AM.

## Orders
- Cancelled orders earn nothing: don't count them.
- The app sends an order when the customer places it, and again whenever something changes (for example, it is cancelled later).
- So the same order can appear several times; the copy with the newest `_loaded_at` is the real one.
- Two copies of the same order never have the same `_loaded_at`.
- Sometimes the network drops and the app sends the exact same order twice. This is known.
- Orders sometimes arrive late, a day or two after they were placed.
- `_loaded_at` = when the order reached the database.
- `business_date` = the day the order belongs to. It is not the same as `_loaded_at`.
- Because kitchens close at 2 AM, an order placed at 1 AM belongs to the day before.
- Always report on `business_date`, never on the date part of `order_ts`.

## Money
- Everything in the system is in paise.
- Finance wants rupees: divide by 100.
- Revenue for this report = food sales = the sum of the line amounts of delivered orders, before any discount.
- Revenue is not what the customer paid (`customer_outlay_paise`): that also includes things that are not food.
- What the customer paid includes, besides food:
  - the delivery fee;
  - a platform fee of 7 rupees, on every order;
  - a packing charge of 15 rupees, on every order;
  - on some orders, a small order fee of 35 rupees;
  - on some orders, a tip.
- None of those charges is food sales.
- Discounts are split between Eat Good and the channel. That is for the margin report, not this one.
- An order line with no amount, or with a quantity of zero or less, is junk.
- Junk lines must not just be deleted: keep them aside, with the reason they were thrown out. Finance audits them.

## Kitchens
- The kitchens list comes from a spreadsheet; people type the city by hand (you'll see Bombay, BLR, and others).
- The proper city names are the four in the `cities` table.
- Reports must show only those four names.

## Menu
- Items are taken off the menu now and then.
- Old orders still point to removed items, and that money still counts: don't drop those lines.
- Show a removed item as `Unknown item`.

## Open questions for the business
1. **Paise vs rupees:** `menu_items.price_rupees` is already in rupees, not paise. Leave it as it is?
2. **Late orders:** "a day or two late", but some rows reached the database up to 6 days after the order. Are those still valid?
3. **Other prices:** 61,450 lines are priced at neither the menu price nor the menu price × 1.18. Why?
