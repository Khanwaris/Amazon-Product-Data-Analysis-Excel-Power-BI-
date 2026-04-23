# 📦 Amazon Product Data Analysis

> **Tools Used:** Microsoft Excel · Power BI  
> **Type:** Fresher Data Analyst Project  
> **Dataset:** 1,465 Amazon products across multiple categories

---

## What Is This Project About?

Amazon sells millions of products across hundreds of categories. On the surface, it looks like a well-oiled machine. But when you actually dig into the data, a clear problem shows up — the business is not making the most of what it already has.

Some products are being discounted heavily and still getting almost no customer attention. Others are pulling thousands of reviews without needing aggressive discounts at all. That gap between what the business is doing and what is actually working became the starting point of this analysis.

The core question I wanted to answer: **are the current pricing and discount strategies actually driving customer demand — or just cutting into margins for nothing?**

---

## The Problem in Plain Terms

- Discounts are being applied the same way across very different products and categories — no one is checking if they are actually working
- Some categories consistently outperform others, but that pattern is not being used to make smarter decisions
- A large portion of customer engagement and revenue is driven by just a few categories, while the rest of the catalog barely registers

---

## What I Analyzed

| Area | What I Was Looking For |
|---|---|
| Category Demand | Which categories are customers actually engaging with |
| Revenue by Category | Where the money is really coming from |
| Discount vs Demand | Does a bigger discount actually mean more buyers |
| Product Ratings | How satisfied are customers across categories |
| Low-Performing Products | What is hurting them — price, visibility, or product itself |

---

## Key Numbers at a Glance

| Metric | Value |
|---|---|
| Total Products Analyzed | 1,465 |
| Average Discount | ~47–48% |
| Average Product Rating | 4.1 / 5 |
| Total Customer Demand (Rating Count) | 27 Million+ |

---

## What the Data Showed

**Electronics dominates everything.**
It has the highest demand, the most customer engagement, and contributes the most to overall revenue — by a significant margin. Every other category is competing for what is left.

**High discounts do not guarantee high demand.**
This was the most surprising finding. Several categories are offering some of the steepest discounts in the entire dataset and still seeing weak engagement. Meanwhile, Electronics performs strongly without relying on heavy discounting at all.

**Low demand is not always a product quality problem.**
Even the weakest categories have average ratings of 4 or above. Customers who buy are satisfied. The issue is getting customers to show up in the first place — which points to pricing, visibility, or positioning rather than product quality.

**Revenue is concentrated, not spread.**
A small number of categories are driving the majority of the business. The rest of the catalog is largely invisible. That is both a red flag and an opportunity.

---

## Project Structure

```
amazon-product-analysis/
│
├── data/
│   └── amazon_products.csv         # Raw dataset
│
├── excel/
│   └── Amazon_Analysis.xlsx        # Cleaned data + calculations
│
├── powerbi/
│   └── Amazon_Dashboard.pbix       # Interactive Power BI dashboard
│
├── report/
│   └── Amazon_Product_Analysis_Report.pdf   # Full project report
│
└── README.md
```

---

## Dashboard Highlights

The Power BI dashboard covers four main views:

1. **KPI Overview** — Total products, average discount, average rating, total demand at a glance
2. **Category Demand** — Which categories are customers engaging with the most
3. **Revenue by Category** — Where the actual revenue is coming from
4. **Discount vs Demand** — Whether higher discounts are translating into more customer activity

---

## What I Would Recommend

**Stop applying discounts uniformly.**
If a product is not selling at 50% off, pushing it to 60% is probably not the answer. Discounts should be applied based on which products actually respond to them.

**Invest more in Electronics.**
It is already the strongest category. More product variety, targeted promotions, and better pricing optimization here would generate the highest return.

**Investigate the low-performing categories properly.**
The products are rated well — so something else is broken. Pricing? Discoverability? Wrong platform altogether? These questions need real answers before continuing to invest in categories that are not pulling their weight.

**Let the data make the decisions.**
A lot of the current approach looks like it was set up once and never revisited. The data is right there. It should be used to make sharper calls on pricing, product selection, and category focus.

---

## Tools & Skills Used

- **Microsoft Excel** — Data cleaning, calculated columns, pivot tables, revenue proxy metric
- **Power BI** — Interactive dashboard, slicers, category-level visualizations, KPI cards
- **Data Analysis** — Demand analysis, discount-engagement correlation, category benchmarking

---

## How to Use This Project

1. Open `excel/Amazon_Analysis.xlsx` to explore the cleaned dataset and calculations
2. Open `powerbi/Amazon_Dashboard.pbix` in Power BI Desktop to interact with the dashboard
3. Use the slicers to filter by category, discount range, or rating
4. Read `report/Amazon_Product_Analysis_Report.pdf` for the full written analysis

---

## About This Project

This is a personal data analysis project built as part of my fresher portfolio. The goal was to take a real-world dataset, ask meaningful business questions, and use Excel and Power BI to find answers worth acting on.

The biggest takeaway for me was not the charts — it was realizing that data analysis is not just about describing what happened. It is about finding the gap between what a business thinks is working and what the numbers actually show.

---

*Built with Excel & Power BI · Fresher Data Analyst Project*
