# D-Reorder AI — BreakCage Smart Inventory Planner

Supplier-facing academic decision-support website based on AMLBT_Project_1.ipynb.

## Run locally
Open `index.html` in a browser, or run `python -m http.server 8000` in this directory and visit http://localhost:8000. No npm install or API key needed.

## Publish on GitHub Pages
1. Create a GitHub repository named `d-reorder-ai`.
2. Upload the contents of this folder to the repository root (not the enclosing folder).
3. Commit to `main`. Go to Settings → Pages → Deploy from a branch → main → / (root) → Save.
4. Open the Pages URL shown in Settings. Review notebook outputs for confidential company information before publishing publicly.

## Features
Editable inventory with browser-local persistence, budget and demand controls, three purchase strategies, urgent delivery warnings, CSV export, historical order chart, notebook model metrics and simulated policy comparison.

## Method
Daily usage = baseline monthly usage × demand factor / 30. Target purchase = max(0, daily usage × (lead time + coverage days + strategy extra days + 30 × buffer) − stock). Positive targets are raised to MOQ and rounded up to 0.01 kg. Budget is allocated by earliest stock coverage minus lead time, with partial orders allowed above MOQ. This greedy heuristic is not an optimizer. Expedited quantities are warnings, not additional orders. Recent-trend factor is mean monthly orders Aug–Oct divided by mean Feb–Oct orders. It assumes proportional usage, not a validated SKU-level relationship.

## Data and limitations
Notebook cells 16, 82, 124–130 and 154 provide historical totals, model scores, BOM, procurement assumptions and policy results. Material names and selected lead times reflect user corrections; costs and MOQ are notebook assumptions, not supplier quotes. Oat powder and peanut butter prices need particular verification because notebook labels were oats and peanuts. The original notebook requires Shopify CSV uploads in Google Colab; these raw files were not supplied. The website runs independently using embedded summary data, and does not retrain ML models or reproduce the original 90-day simulation. No backend, authentication, live Shopify connection or multi-user database. Browser storage is device-specific. Shipping, taxes, inbound orders and batch expiry are excluded.

## Files
- index.html — application shell
- style.css — responsive dashboard
- planner.js — inputs and purchase calculation
- app.js — interface, local storage, export
- AMLBT_Project_1.ipynb — original research notebook
- requirements.txt — notebook dependencies (Colab supplies its own upload module)
- test.js — calculation smoke tests (`node test.js`)
