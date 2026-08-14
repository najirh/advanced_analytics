
# Dubai Airport Analytics — Microsoft Fabric + Databricks Portfolio Project

## Business theme
Airport traffic, passenger experience, cargo, business/private aviation, operational disruption,
forecasting and research.

## Intended flow
GitHub raw CSV/API extracts -> Fabric Data Factory / Data Pipeline -> Bronze Lakehouse ->
PySpark cleansing + quality framework -> Silver Lakehouse -> Gold Lakehouse star schema ->
Fabric Warehouse -> Semantic Model -> Power BI dashboards.

## Deliberate problems in the data
The flight source contains duplicates, nulls, inconsistent casing, invalid dates, impossible
load factors, negative delays, capacity breaches and operational outliers. Other datasets contain
wait-time, complaint, cargo-hold and disruption patterns that can be investigated rather than
just displayed.

## Suggested executive questions
1. Where are passenger and aircraft capacity bottlenecks developing?
2. Which routes, terminals, hours and airlines drive delay and congestion?
3. What is causing passenger dissatisfaction?
4. Where are cargo dwell-time and customs/security bottlenecks?
5. How is business/private aviation demand changing?
6. What should airport leadership expect for the next 7/30/90 days?
7. Which operational factors are most predictive of delay?
8. How accurate are forecasts by route, terminal, airline and passenger segment?

## Forecasting targets
- Daily passenger movements
- Hourly flight movements
- Load factor
- Cargo tonnage
- Cargo revenue
- Delay minutes
- Terminal peak-hour demand
- Business aviation movements

## Suggested security
Implement RLS by region/terminal/business function and CLS-style protection for sensitive
passenger attributes. Keep synthetic data only; do not model real PII.

## Dataset sizes
Flight operations: 10,120-ish rows including deliberate duplicates
Passenger events: 10,000
Cargo shipments: 10,000
Business aviation: 5,000
Airport incidents: 3,000
Reference dimensions: aircraft, airline, aircraft model, route
