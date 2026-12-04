# Nykaa Customer Retention Dashboard (Power BI)

An interactive Power BI dashboard that finds **why new Nykaa customers do not come back after their first order**, and what the business can do to improve the repeat rate from **about 30% to 40%**.

![Dashboard Preview](images/dashboard.png)

> Add your dashboard screenshot at `images/dashboard.png` so the preview shows here.

---

## Business Problem

Nykaa gets many new customers, but only about 3 out of 10 place a second order. The goal is to find which **acquisition channel, welcome offer and product category** bring customers who actually return.

## Hypotheses Tested

| # | Hypothesis | Result |
|---|---|---|
| H1 | Influencers bring one-time buyers | Not supported |
| H2 | 40% welcome offer brings only deal hunters | Supported |
| H3 | Skincare buyers come back more than Makeup buyers | Supported |

## Key Insights

- Overall repeat rate is about **29-30%**, below the 40% target.
- **40% Off** customers repeat only **15.5%** vs **45.6%** for No Offer.
- **Google Ads** is the weakest channel (**21.0%**), and about 2 in 3 of its customers joined on the 40% offer.
- **Instagram Influencer** has the lowest CAC and a repeat rate (30.6%) above Google Ads.
- **Skincare (48.5%)** and **Haircare (46.0%)** repeat the most; Fragrance (11.6%) and Makeup (15.8%) the least.

See [`INSIGHTS.md`](INSIGHTS.md) for details and [`REPORT.md`](REPORT.md) for the full report.

## Dashboard Features

- **Filters:** City Tier, Brand, Order Date
- **KPI cards:** Sales, New Customer, Repeat Customer, Repeat Rate, CAC
- **Charts:**
  - Repeat Rate by Acquisition Channel
  - Repeat Rate by Welcome Offer
  - Total Orders by Category (repeat vs first order)
  - CAC by Acquisition Channel
- Custom pink theme with rounded cards, borders and shadows

## Data Model

| Table | Used for |
|---|---|
| Customers | Acquisition channel, city, city tier, age group, welcome offer, first order date |
| Orders | Customer orders, discount % |
| Products | Brand and category |
| Channels | Channel type and marketing spend (Jun-Aug) |
| All_measures | DAX measures |

**Data window:** customers acquired Jun-Aug 2026, tracked till 31 Oct 2026.

## DAX Measures

```dax
Repeat Rate = DIVIDE([Repeat Customer], [New Customer], 0)

CAC = DIVIDE(SUM(Channels[Spend Jun-Aug (₹)]), [New Customer], 0)
```

`New Customer`, `Repeat Customer`, `Sales` and `Total Orders` are also created as measures in the `All_measures` table.

## Recommendations

1. Reduce or test the **40% welcome discount**.
2. **Keep influencer marketing**; it is cost efficient.
3. Review **Google Ads** spend (low repeat rate).
4. Grow **Referral** step by step, because its CAC is the highest.
5. Run retention campaigns for **Skincare and Haircare** customers.

## Tools Used

- Power BI Desktop
- DAX
- Data modelling (star schema)

## Repository Structure

```
├── README.md
├── REPORT.md
├── INSIGHTS.md
├── images/
│   └── dashboard.png
└── Nykaa_Dashboard.pbix
```

## How to Use

1. Download `Nykaa_Dashboard.pbix`.
2. Open it in **Power BI Desktop**.
3. Use the City Tier, Brand and Order Date filters to explore the data.

## Author

**Ritik Jain**
B.Tech CSE (Data Science), Oriental College of Technology, Bhopal
