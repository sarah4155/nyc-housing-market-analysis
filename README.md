# NYC Housing Market Analysis | Power BI

An interactive dashboard exploring New York City's single-family home sales from January 2021 through December 2025. This independent portfolio project demonstrates KPI reporting, time-series forecasting, simple linear regression and business-oriented data storytelling.

## Dashboard preview

<img width="1926" height="1153" alt="image" src="https://github.com/user-attachments/assets/03db0e97-770c-40fa-9df1-18afb6750a64" />

## Tools and methods

- Power BI Desktop, Power Query and DAX
- Data cleaning, transformation and borough-level filtering
- Monthly median sale price forecasting with Power BI's built-in forecast (three monthly periods; 95% forecast interval)
- Simple least-squares linear regression of sale price on gross square footage

## Data and preparation

Source: [NYC Department of Finance — NYC Citywide Annualized Calendar Sales Update](https://data.cityofnewyork.us/City-Government/NYC-Citywide-Annualized-Calendar-Sales-Update/w2pb-icbu).

The analysis uses a November 30, 2026 CSV snapshot, restricted to 2021–2025, the `01 ONE FAMILY DWELLINGS` category, sale prices of at least $100,000 and positive gross square footage. The regression subset additionally restricts gross square footage to 500–10,000 and sale prices to no more than $5 million.

## Key findings

| Metric | Citywide result |
|---|---:|
| Qualifying transactions | 55,613 |
| Median sale price | $725,000 |
| Average sale price | $950,108.82 |
| Total recorded sales value | $52.84 billion |
| Regression observations | 54,851 |
| Regression slope | $427.82 per additional sq. ft. |
| In-sample R² | 32.29% |

- Monthly median prices increased 25% from $640,000 in January 2021 to $800,000 in December 2025. This is a change in market medians, not individual property appreciation.
- Queens had the highest transaction count (25,286); Manhattan had the highest median sale price ($6.9 million across 572 qualifying sales).
- The historical January–March 2026 forecast estimates monthly median prices near $800,000.
- The regression suggests a positive association between property size and price, but size alone explains only about one-third of the observed sale price variation in the regression subset.

## Limitations and next steps

The price and size filters may exclude legitimate transactions. The regression uses a single explanatory variable and does not establish causation. Neither model's out-of-sample predictive accuracy has been validated. The January–March 2026 forecast is a retrospective exercise based on data through December 2025, not a current forward-looking prediction. Future work would include backtesting, forecast error metrics (e.g., MAE and RMSE), comparison with baseline forecasts and additional regression predictors such as location and property age.

## How to view

Open `NYC_Housing_Dashboard.pbix` in Power BI Desktop. To refresh the data, download the source CSV from NYC Open Data and update the local source path in Power Query. The public source may change over time; refreshed results may differ from the original snapshot.

The borough slicer is intended to filter the KPI, forecast and regression visuals while the citywide comparison charts and insights retain overall market context.
