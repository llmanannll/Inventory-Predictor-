# Inventory Management  and Predictor

**An Integrated Framework for Demand-Driven, Risk-Aware Raw-Material Replenishment**

D-Reorder AI is a supplier-facing inventory decision-support application developed for BreakCage, a food and beverage brand. It helps procurement teams decide what to purchase, how much to purchase and when to order within an available budget.

## Application features

* Inventory dashboard with editable stock, monthly usage, lead times, unit prices and minimum order quantities (MOQs).
* Low, normal, high and historical-trend demand scenarios.
* Three purchase strategies: Budget Saver, Balanced Order and Growth Ready.
* Budget-constrained material recommendations and early-delivery warnings.
* Downloadable purchase plans in CSV format and browser-local inventory storage.
* Historical order trends, forecasting model evaluation and simulated replenishment policy comparisons.

## Decision logic

The planner estimates daily ingredient usage from monthly production assumptions and the selected demand scenario. It calculates purchase targets using current stock, supplier lead time, planned coverage, safety buffers and MOQs. A priority-based heuristic allocates the budget to materials at greater risk of shortage. The heuristic does not guarantee a globally optimal purchase plan.

## Research foundation

The study uses 272 daily observations containing 726 aggregate Shopify orders from February–October 2026. Six forecasting methods were evaluated using a chronological holdout and rolling one-step-ahead predictions. Simple Exponential Smoothing achieved the lowest test MAE (1.196) and RMSE (1.582); XGBoost was the strongest machine-learning model.

The research separately compares fixed-periodic, conventional reorder-point and D-Reorder AI policies in a 90-day simulation. D-Reorder AI had the lowest simulated procurement expenditure under low demand, matched conventional ROP under base demand and did not dominate under high demand. These are illustrative simulation results, not measured business savings.

## Run the application

Open `index.html` in a modern browser, or run `python -m http.server 8000` from the project directory and visit `http://localhost:8000`. No API key or package installation is needed for the website. Run `node test.js` to execute the purchase-planner smoke tests (Node.js required).

## Data and limitations

The website uses embedded historical summaries and editable illustrative ingredient inputs. Aggregate order forecasting and ingredient planning remain separate: the website does not execute trained forecasting models or reproduce the research simulation. Prices, opening stock, MOQs and recipe-derived consumption require operational verification. The planner excludes inbound purchase orders, batch ageing, expiry waste, holding and shortage costs. Confidential source exports are not included; reproducing the original research requires authorized access to those exports. The original notebook must be reviewed and sanitized before public release.

## Project team

Manan Sharma, Aditya Sivasankar and Amit Khandare — PGDM Big Data Analytics, Goa Institute of Management.

