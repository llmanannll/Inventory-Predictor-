# D-Reorder AI

A supplier-facing inventory decision-support prototype for BreakCage, developed for the Big Data Analytics programme at Goa Institute of Management.

## Application

The original dashboard design is retained. Overview, Inventory and Purchase Plan form a separate illustrative 13-material budget planner. Sample stock, prices, MOQ and budget are editable; historical average procurement quantities are not inventory or MOQ. Model Insights contains the final six-ingredient premix research model and an illustrative, single-review policy calculator (not a live simulation engine).

## Research foundation

Product-level Shopify data is decomposed through SKU/bundle mappings and a founder-provided 20 g premix formulation. The three daily sachet-demand assumptions are Lower-bound (24.58), Coverage-adjusted (33.26), and Reported-day (35.68). They are not confidence intervals or guaranteed forecasts.

Periodic Review checks every seven days; ROP checks daily; D-Reorder checks daily with a fixed buffer plus 100% of the additional lead-time-scaled scenario spread. The calculator follows the final simulation's scenario-specific forecast for all policies, common 14-day lead time, seven-day review period and 25% of monthly demand fixed buffer. Rates displayed in the notebook are rounded; calculator uses those rounded rates.

Final notebook results use 90 days, six ingredients, 500 replications per scenario and paired system-wide comparisons. D-Reorder has higher fill rates and higher procurement expenditure in every scenario. Buffer sensitivity and paired results are included in research/.

## Run the application

Open index.html in a browser, or serve the folder using `python -m http.server 8000`. Run `node test.js` with Node.js 22 to validate the budget planner and research policy accounting. The [public synthetic notebook](research/Research_Demo.ipynb) uses Python 3 standard library only and demonstrates policy mechanics; it does not reproduce private historical results. The original notebook and raw exports are excluded from the public package.

## Limitations

Synthetic IID bootstrap demand paths, illustrative 14-day common lead time, unresolved ingredient mappings, no verified inventory or outstanding purchase orders. MOQ, holding costs, shortage costs and spoilage are not modelled in the research simulation. Procurement expenditure is simulated order value, not total inventory cost or verified savings. The separate budget planner is a heuristic with sample MOQ constraints. Unconfirmed and potential ingredient mappings are conditional, not verified equivalents. Published formulation and aggregate results should be reviewed for business permission before public release.

The calculator holds sample opening stock constant when changing the review day; it does not evolve inventory, process receipts, or rerun the Monte Carlo experiment. Direct, Potential and Unconfirmed mapping labels are displayed separately. Conditional quantities require equivalence validation before ordering. All budget planner quantities and exported purchase plans are illustrative, not actual BreakCage orders.
