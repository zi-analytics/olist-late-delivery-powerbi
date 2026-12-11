# Olist Brazilian E-Commerce: Business Decision Dashboard

A Power BI dashboard on about 99,000 orders (2016 to 2018) from the Olist marketplace. It answers five questions: revenue and growth, which categories and sellers drive revenue, customer satisfaction, delivery reliability, and whether late deliveries explain 1-star reviews.

## Headline findings

- On-time delivery is 93.2% overall, but Alagoas (AL, 78.6%) and Maranhão (MA, 82.6%) fall well below it (by customer state).
- Late orders are 6.8% of delivered orders, but 53.8% of them get a 1-star review, against 6.7% of on-time orders.
- Late orders account for 36.6% of all 1-star orders.
- Review scores drop fastest in the first week of delay (3.51 at 1-2 days late, 1.83 at 6-8 days) and then level off at about 1.5 to 1.7.
- AL and MA late customers are as unhappy as late customers elsewhere. Their problem is how often orders are late.

Late vs 1-star shows association, not causation. **[Read the full analysis summary](docs/Olist_Summary.md)**, with recommendations for Management.

## Dashboard pages

1. **Overview:** revenue, orders, average order value, review score, on-time delivery, monthly revenue by year, top categories and sellers.

   ![Overview](docs/images/01_overview.png)

2. **Delivery and Reviews:** reviews by star rating, on-time rate by month, the 10 states with the lowest on-time delivery.

   ![Delivery and Reviews](docs/images/02_delivery_and_reviews.png)

3. **Late Deliveries and 1-Star:** late delivery % and 1-star rates by customer state, with AL and MA highlighted and a Year slicer.

   ![Late Deliveries and 1-Star](docs/images/03_late_deliveries_and_1star.png)

4. **Late Deliveries Detail:** state table, review score by delivery status, and review score by days late.

   ![Late Deliveries Detail](docs/images/04_late_deliveries_detail.png)

A PDF export of the dashboard is in `reports/`.

## Data

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle (9 CSV files). The raw data is not stored in this repository.

## How to open the dashboard

1. Download the dataset from Kaggle and extract the CSVs into a folder named `raw`.
2. Open `powerbi/olist_dashboard.pbix` in Power BI Desktop.
3. In Power Query, change the `FolderPath` parameter to the full path of your `raw` folder. It must end with `\raw\`.
4. Refresh the data.

The geolocation file is not loaded.

## Model and measures

![Data model](docs/images/05_model_view.png)

- orders to customers is one-to-one; reviews to orders is many-to-one; the Date table joins on order purchase date, so the Year slicer is purchase year.
- Calculated columns on orders: Delivery Status (Late / On time / Not delivered), Days Late, Has Review, Has 1-Star, and Days Late (bins) with a bin size of 3.
- Key measures: On-Time Delivery %, Late Delivery %, 1-Star Rate (Late), 1-Star Rate (On time), 1-Star Gap (pts), Share of 1-Star from Late Orders, Avg Review (Late), Avg Review (On time).

## Notes and limitations

- Revenue is the sum of item prices and excludes freight.
- On-time logic does not filter order status, so canceled orders with a delivered date count as delivered.
- Late means delivered on a later calendar date than the estimate. A delivery on the estimated day but after the estimated time does not count as late.
- Review Count counts review rows; the 1-star rates count orders. 1-star rates are the share of reviewed orders.
- The dataset is sparse before January 2017 and after August 2018.
- The days-late chart excludes orders 30 or more days late because the counts are too small.
- Small states have very few late orders (for example AP, AC, AM, RR, RO), so their rates are not interpreted.

## Tools

Power BI Desktop, Power Query, DAX.


## Author

Zurie Ismail | [LinkedIn](https://www.linkedin.com/in/zurie-i-8b1a36452) | [GitHub](https://github.com/zi-analytics)
