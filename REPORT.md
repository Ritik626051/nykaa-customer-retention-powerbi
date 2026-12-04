# Nykaa Customer Retention Dashboard: Analysis Report

**Prepared by:** Ritik Jain
**Tool:** Power BI Desktop
**Data:** New customers acquired Jun-Aug 2026, tracked till 31 Oct 2026

---

## 1. Business Problem

Nykaa gets many new customers, but a big part of them do not place a second order. The business goal is to improve the **repeat (retention) rate from about 30% to 40%**. This report checks which channels, offers and categories bring customers who actually come back.

## 2. Dashboard Overview

The dashboard has 3 filters (City Tier, Brand, Order Date), 5 KPI cards and 4 charts.

| KPI | Value | Meaning |
|---|---|---|
| Sales | ₹1.09M | Total sales of the selected customers |
| New Customers | ~1K | Customers acquired in Jun-Aug |
| Repeat Customers | 291 | New customers who ordered again |
| Repeat Rate | 29.01% | Repeat Customers ÷ New Customers |
| CAC | ₹595.66 | Marketing spend ÷ New Customers |

These KPI values are from the **City Tier = Metro** view.

## 3. Method

- Built a data model with Customers, Orders, Products and Channels tables.
- Created DAX measures for Repeat Rate and CAC.
- Compared repeat rate across acquisition channel, welcome offer and category.
- Tested three hypotheses (H1, H2, H3).

```dax
Repeat Rate = DIVIDE([Repeat Customer], [New Customer], 0)
CAC = DIVIDE(SUM(Channels[Spend Jun-Aug (₹)]), [New Customer], 0)
```

## 4. Findings

### 4.1 Repeat Rate by Acquisition Channel

| Channel | Repeat Rate (full data) | CAC (Metro view) |
|---|---|---|
| Referral | 39.9% | ₹4.1K |
| Organic | 35.0% | ₹3.0K |
| Instagram Influencer | 30.6% | ₹1.7K |
| Google Ads | 21.0% | ₹2.0K |

- Referral and Organic customers return the most.
- Google Ads has the weakest retention.
- Instagram Influencer has the lowest CAC.

### 4.2 Repeat Rate by Welcome Offer

| Welcome Offer | Repeat Rate |
|---|---|
| No Offer | 45.6% |
| 20% Off | 33.6% |
| 40% Off | 15.5% |

Bigger discounts bring customers who buy once and leave (deal hunters).

### 4.3 Category Retention

Repeat orders as % of each category's orders:

| Category | Repeat Share |
|---|---|
| Skincare | 48.5% |
| Haircare | 46.0% |
| Bath & Body | 29.7% |
| Makeup | 15.8% |
| Fragrance | 11.6% |

## 5. Hypothesis Check

| Hypothesis | Result | Reason |
|---|---|---|
| H1: Influencers bring one-time buyers | **Not supported** | Influencer repeat rate (30.6%) is near the overall 30% and higher than Google Ads (21.0%) |
| H2: 40% offer brings one-time buyers | **Supported** | 40% Off has 15.5% repeat rate vs 45.6% for No Offer |
| H3: Skincare buyers come back more | **Supported** | Skincare 48.5% vs Makeup 15.8% |

**Extra insight:** About 2 in 3 Google Ads customers joined on the 40% offer, so its low retention is partly the offer effect, not only the channel.

## 6. Cost per Returning Customer (approximate)

| Channel | CAC | Repeat Rate | Approx. cost per repeat customer |
|---|---|---|---|
| Instagram Influencer | ₹1.7K | 30.6% | ₹5.5K |
| Organic | ₹3.0K | 35.0% | ₹8.8K |
| Google Ads | ₹2.0K | 21.0% | ₹10.6K |
| Referral | ₹4.1K | 39.9% | ₹10.6K |

Values are estimates from rounded dashboard figures. Instagram Influencer is the most cost-efficient for getting returning customers.

## 7. Recommendations

1. **Reduce the 40% welcome discount.** Test a smaller offer or no offer.
2. **Do not stop influencer marketing.** Low CAC and decent repeat rate.
3. **Review Google Ads spend.** Lowest repeat rate.
4. **Grow Referral carefully.** Best repeat rate but highest CAC.
5. **Run retention campaigns for Skincare and Haircare** (reminders, refill offers, notifications).

## 8. Limitations

- KPI and CAC values are from the Metro-filtered view; check other city tiers before final decisions.
- Only 3 months of acquisition data.
- Cost per repeat customer uses rounded values.

## 9. Conclusion

Retention is about 29-30%, so the 40% target needs action. Three levers stand out: **cut deep discounts, protect the influencer channel, and focus retention efforts on Skincare and Haircare**. Referral works well for quality but needs cost control.
