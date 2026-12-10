# Olist Brazilian E-Commerce: Analysis Summary

## Objective

Olist is a Brazilian online marketplace that connects small sellers with customers. This project builds a Power BI dashboard on about 99,000 orders (2016 to 2018) to answer five questions:

1. How much revenue does the marketplace generate, and how does it change over time?
2. Which product categories and sellers drive revenue?
3. How satisfied are customers?
4. How reliably are orders delivered by the promised date, and where does delivery fall short?
5. Do late deliveries explain unhappy customers (1-star reviews)?

## Starting hypotheses

- Revenue is concentrated in a small number of categories and sellers.
- Delivery performance is not equal across Brazil, and regions far from the main hubs are more likely to be late.
- Satisfaction is high overall, with a small group of very unhappy customers.
- Late deliveries are strongly linked to 1-star reviews.

## Key findings

| Metric | Result |
|---|---|
| Total revenue | about R$13.6M (item prices, excluding freight) |
| Total orders | about 99,000 |
| Average order value | about R$137 |
| Average review score | 4.09 out of 5 |
| On-time delivery | 93.2% of delivered orders |
| Late orders | 6,535 of 96,476 delivered orders (6.8%) |
| 1-star rate, late vs on-time orders | 53.8% vs 6.7% |
| Average review, late vs on-time orders | 2.27 vs 4.29 |
| Share of 1-star orders that were late | 36.6% |

**Revenue:** Health and beauty, watches and gifts, and bed, bath and table are among the top-earning categories. The top 10 sellers each earn a large share compared with a typical seller.

**Growth:** Monthly revenue is much higher in 2017 and 2018 than in 2016. The dataset is sparse before January 2017 and after August 2018, so those months are not reliable trends.

**Satisfaction:** Most reviews are 5 stars. There are more 1-star reviews than 2-star or 3-star reviews, which points to a distinct group of unhappy customers rather than a gradual slide in quality.

**Delivery:** On-time delivery dips noticeably in late 2017 and early 2018. By customer state, the lowest rates are in the northeast: Alagoas (AL) at 78.6% and Maranhão (MA) at 82.6%, well below the 93.2% overall rate. The late delivery view confirms this: AL (21.4% late, 85 of 397 delivered orders) and MA (17.4% late, 125 of 717) are the two worst states.

**Late deliveries and reviews:**
- Late orders are rare but score far worse. More than half of late orders (53.8%) get 1 star, against 6.7% of on-time orders, a gap of about 47 points.
- Late orders are about 7% of delivered orders but account for 36.6% of all 1-star orders.
- Review scores fall fastest in the first week of delay: 3.51 at 1-2 days late, 2.47 at 3-5 days and 1.83 at 6-8 days. After about 9 days they level off at roughly 1.5 to 1.7. Orders 30 or more days late are left out because the counts are too small.
- The pattern holds in the large states (SP, RJ, MG, BA, RS, PR, SC), where late orders run into the hundreds.
- AL and MA late customers are as unhappy as late customers elsewhere (1-star rates of 51.2% and 54.9% vs 53.8% nationally). Their problem is how often orders are late, not how unhappy late customers are.

## Conclusion

The marketplace delivers well on average, but the average hides a clear regional gap. Customers in northeastern states such as Alagoas and Maranhão receive far fewer orders by the promised date than customers elsewhere. Late delivery is closely linked to bad reviews: late orders are a small share of all orders but a large share of the 1-star reviews. Revenue also relies heavily on a handful of categories.

## Recommendations for Management

The dashboard shows where the problems are and how they relate to reviews, not their causes, so these are priorities to act on and investigate rather than proven fixes:

1. **Focus on reducing late deliveries in Alagoas and Maranhão.** They have the highest late rates, and their late customers react like late customers everywhere, so fixing lateness is the lever. Find where the delay arises (carrier routes, distance from sellers, seller handling, or estimated dates that are too optimistic). If estimates are the problem, setting more realistic delivery promises for those states would improve on-time rates without changing logistics.
2. **Prevent lateness rather than compensate for it afterwards.** Review scores are already low after about a week of delay and fall little further, so early intervention, such as proactive contact in the first days of a delay, has the best chance of limiting the damage.
3. **Track late delivery % and the late 1-star rate by state over time**, using the Year slicer on the late delivery pages.
4. **Examine the late 2017 and early 2018 delivery dip.** Compare it with order volume in the same months to test whether peak demand overloaded delivery.
5. **Check seller and category concentration.** If a few sellers and categories carry most revenue, losing one would hurt, so consider growing the mid-ranked ones.

## Limitations

- Revenue is the sum of item prices and excludes freight.
- On-time delivery counts only delivered orders and compares against the estimated date. It does not filter order status, so canceled orders with a delivered date count as delivered.
- Late delivery and 1-star reviews are associated, which does not prove that lateness causes the bad reviews. Other factors, such as product problems, may drive both.
- Do not interpret small-state extremes (AP, AC, AM, RR and RO have between 2 and 7 late orders each; TO, with 27, is borderline).
- The Year slicer filters by purchase year. Months before January 2017 and after August 2018 have very few orders, so year-by-year comparisons can mislead.
- Review Count counts review rows, while the 1-star rates count orders.
- Orders more than 30 days late are excluded from the days-late chart (tiny counts).
- The dashboard shows patterns, not causes.

## Tools

Power BI Desktop, Power Query, DAX.
