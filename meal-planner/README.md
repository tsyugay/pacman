# Meal planner

A weekly meal and grocery system for Claude Code. It builds Instacart pickup carts at Aldi, Publix, and Sprouts from your staples and recipes. It never checks out; you review and place each order.

## Use it

In Claude Code, type `/weekly-groceries`, or ask for "my weekly order". To add a recipe's ingredients, paste the recipe and ask Claude to add it.

## Files

| File | What it holds | Edit it when |
|---|---|---|
| `profile.md` | Diet rules, protein target, stores, pickup rules, pantry | Your diet or stores change |
| `staples.md` | What you buy every week, with quantities | Your regular meals change |
| `recipes.md` | Staple and occasional recipes | You add a recipe |
| `products.md` | Instacart product IDs that worked | Claude updates this itself |
| `history/` | One file per weekly order | Claude writes these |

You can edit any file yourself, or tell Claude what changed and it will update the file.

The instructions Claude follows are in `.claude/skills/weekly-groceries/SKILL.md`.
