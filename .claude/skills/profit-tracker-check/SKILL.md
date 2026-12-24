---
name: profit-tracker-check
description: "Checks the FK Profit Tracker app after any change. Use for profit, cost, expense, payment or return numbers, label reading, Firebase sync, PIN, backup or offline problems."
---

# Profit tracker check

## Steps
1. Before: `python3 .claude/skills/profit-tracker-check/scripts/check_site.py` from the repo root. Note what already fails.
2. Make the change. Keep the single-file style; add no framework or build step.
3. Run the check again. Then open the page at 390 px and 1280 px wide and look at it. Test every button you touched, including WhatsApp and call links.
4. Confirm there is no sideways scrolling and no console error.

## Rules for this project
- All data is in the browser under keys starting `fpt:`. Never rename or reshape a key without code that reads the old form.
- Before a data change, export a backup and test restore with sample data.
- Work one order out by hand and compare it with the app before saying a profit number is right.
- An order without a cost is "cost missing", never full profit.
- The repo is public: no order file, customer detail, database code or API key may be committed.
- Test sync with a separate test code, never the owner's live data.
- When `index.html` changes, raise the `CACHE` name in `sw.js`.

## Finish
- Work on a new branch, never straight on the default branch. Show the owner the diff in plain words.
- Say honestly what was tested and what was not. Never print or commit secrets.
