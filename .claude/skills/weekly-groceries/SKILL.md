---
name: weekly-groceries
description: Build the user's weekly Instacart pickup carts (Aldi, Publix, Sprouts) from their staples, recipes, and diet rules in meal-planner/. Use when the user asks for their weekly order, weekly groceries, to add a recipe's ingredients, or to change their staples. Never checks out.
---

# Weekly groceries

The data lives in `meal-planner/` at the repository root:

- `profile.md`: diet rules, protein target, budget source, stores, pickup rules, pantry.
- `staples.md`: the weekly list with store and quantity.
- `products.md`: Instacart product IDs that worked, plus items known to be unavailable.
- `recipes.md`: staple and occasional recipes.
- `history/`: one file per weekly order.

Read `profile.md`, `staples.md`, and `products.md` before any cart call. Read the latest file in `history/` to see what was bought last time.

## Weekly order

1. **Ask once, in one batch,** only what you can't infer:
   - Extra recipes or items this week (offer the occasional recipes by name).
   - Whether the not-every-week items are needed (soy milk, lentils).
   - Anything to skip because it's still on hand.
2. **Budget:** read the Groceries category from Copilot Money for the current month (`get-categories`, then `get-category-monthly-spent`). The tool may omit the budget field; if so, ask the user. Report spent so far and the weekly cap. If the month is nearly spent, suggest a pickup slot next month.
3. **Look at each cart first** (cart tool with just `retailer_name`). Items you didn't put there are the user's edits: keep them and mention them in one line. Never remove the user's items without asking.
4. **Fill the carts** with `item_updates` and product IDs from `products.md`. `item_updates` sets the quantity, so repeating it is safe. Send `service_type: "PICKUP"` on every cart call.
5. **New items:** use `search_products`, then add by ID. Don't use `quick_add_search_queries` for packaged goods: it takes the first match, which has added wrong items (frozen strawberries, coleslaw). Quick-add is acceptable only for plain produce, and you must check the result. Check every choice against the hard diet rules in `profile.md`. Add each new ID to `products.md`.
6. **Recheck pickup:** after the last change, view each cart and confirm `selected_service_type` is `PICKUP`. Carts have flipped back to delivery before.
7. **Write `history/YYYY-MM-DD.md`** with each store's items and quantities, then commit it along with any `products.md` changes.
8. **Report** in the format below.

## Report format

Keep it short. The user asked for concise replies.

- One line per store listing what's in the cart.
- **Check before checkout:** only items that need a decision or a label check.
- **Couldn't add:** items not found, with the closest substitute (not added).
- End with: nothing is checked out.

## Rules

- Never check out or place an order.
- You can't see prices or labels. Never claim a price comparison or a verified gluten-free label. Name the items the user should check.
- Never substitute silently. If an exact item isn't available, offer the substitute and wait.
- When the user adds or changes a staple, a recipe, or a preference, update the matching file in `meal-planner/` and commit it.
