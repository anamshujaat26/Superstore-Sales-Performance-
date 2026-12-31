# Superstore-Sales-Performance
Three-page Power BI dashboard analysing Superstore sales and profit (2015–2018) with a star schema, DAX measures, interactive slicers and business insights.
# Superstore Retail: Executive Sales & Profit Dashboard

An interactive three-page Power BI dashboard analysing Superstore retail sales and profit (2015–2018).

![Executive Overview](https://github.com/anamshujaat26/Superstore-Sales-Performance-/blob/774d99704afcdc11b402aef09b77b688ddb4fa63/Sales%20Performance%20Dashboard-1.png)

## Objective
Transform raw retail data into an executive dashboard showing sales performance, product profitability and regional results.

## Tools
Power BI Desktop · Power Query · DAX

## Data model
Star schema with one fact table and three dimensions:

- `Fact Orders`
- `Dim Customer`
- `Dim Product`
- `Dim Date`

## DAX measures
Total Sales, Total Profit, Total Orders, Profit Margin %, Previous Year Sales, YoY Sales Growth %

## Dashboard pages
1. **Executive Overview:** KPI cards, monthly sales trend, sales by category and region
2. **Product & Profitability:** category and sub-category treemap, profitability matrix, top products
3. **Regional Performance:** sales, profit and margin by region, sales by segment and state

Slicers on the overview and regional pages filter by date, year, region and segment.

![Product Analysis](https://github.com/anamshujaat26/Superstore-Sales-Performance-/blob/f5aa6e0958fb6493bdbc027616c2e71eb49368e2/Sales%20Performance%20Dashboard-2.png)
![Regional Analysis]([images/regional_analysis.png](https://github.com/anamshujaat26/Superstore-Sales-Performance-/blob/d4031ceefd6bb858549408797bab280125b80fad/Sales%20Performance%20Dashboard-3.png))

## Key insights
- $2.30M sales, $286.4K profit, 12.47% margin, 5,009 orders
- Sales grew 20.4% from 2017 to 2018
- September, November and December bring 43% of sales
- West leads in sales and profit; Central has the weakest margin (7.9%)
- Technology is the top category; Furniture has only a 2.5% margin
- Tables, Bookcases and Supplies make losses
- Order lines discounted above 20% lost $135K in total

## Files
```
├── Superstore_Executive_Sales_Dashboard.pbix
├── Superstore_Executive_Sales_Report.pdf
├── Superstore_Task2_Business_Insights.pdf
├── images/
└── README.md
```

## How to use
Download the `.pbix` file and open it in Power BI Desktop.

## Author
**Anam Shujaat**, Data Analyst 
