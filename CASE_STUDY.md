<div align="center">

# 📊 Case Study: E-Commerce Performance Insights

## Building Executive-Level Business Intelligence for Retail Analytics

🛒

*How I transformed raw e-commerce data into a strategic decision-making tool*

</div>

---

## 📌 Executive Summary

| Aspect | Details |
|--------|---------|
| **Project** | E-Commerce Sales Analytics Dashboard |
| **Duration** | 3 weeks |
| **Role** | Data Analyst / BI Developer |
| **Tools** | Power BI, DAX, Power Query |
| **Outcome** | 3 executive dashboards, automated reporting, actionable insights |

---

## 🎯 The Challenge

### Business Context

An e-commerce company was struggling to make data-driven decisions due to:

- **Data scattered across spreadsheets** - No single source of truth
- **Manual reporting taking days** - Weekly reports created in Excel
- **No visibility into profitability** - Discounts applied without understanding impact
- **Delivery issues going unnoticed** - Customer complaints without data backing

### Key Problems

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│   ❌ SILOED DATA              Sales data in multiple Excel files   │
│   ❌ SLOW REPORTING           Days to compile weekly reports       │
│   ❌ BLIND DISCOUNTING        No visibility into margin impact     │
│   ❌ OPERATIONAL BLIND SPOTS  Delivery issues discovered too late  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Stakeholder Requirements

| Stakeholder | Need |
|-------------|------|
| **CEO** | High-level KPIs and business health at a glance |
| **Sales Team** | Product and regional performance insights |
| **Marketing** | Customer segmentation and targeting data |
| **Operations** | Delivery metrics and shipping analysis |
| **Finance** | Profitability and discount impact analysis |

---

## 🔍 My Approach

### Phase 1: Requirements Gathering & Data Discovery

**Objective**: Understand business needs and assess data quality

**Stakeholder Interviews**:
- Met with department heads to understand pain points
- Identified key metrics that drive decisions
- Documented reporting requirements

**Data Assessment**:
```
📁 Data Sources Identified:
├── 📋 Sales Transactions (Primary)
│   ├── Order details
│   ├── Product information
│   └── Pricing & discounts
├── 👥 Customer Data
│   ├── Demographics
│   └── Location
└── 🚚 Delivery Records
    ├── Shipping method
    └── Delivery status
```

**Key Questions Defined**:
1. What's our revenue trend and where is it heading?
2. Which products/regions are most profitable?
3. How do discounts affect our bottom line?
4. What's our delivery performance?

---

### Phase 2: Data Preparation & Cleaning

**Objective**: Create a clean, reliable dataset for analysis

**Data Quality Issues Found**:

| Issue | Count | Resolution |
|-------|-------|------------|
| Duplicate orders | 234 | Removed based on Order ID |
| Missing dates | 89 | Imputed from related records |
| Inconsistent formats | Multiple | Standardized in Power Query |
| Null values | 156 | Handled based on field type |

**Power Query Transformations**:

```
Data Cleaning Pipeline:
│
├── 1. Remove Duplicates
│   └── Deduplicated on Order_ID
│
├── 2. Handle Missing Values
│   ├── Dates: Forward fill
│   ├── Amounts: 0 or median
│   └── Categories: "Unknown"
│
├── 3. Standardize Formats
│   ├── Dates: YYYY-MM-DD
│   ├── Currency: 2 decimal places
│   └── Text: Proper case
│
├── 4. Create Calculated Columns
│   ├── Profit = Sales - Cost
│   ├── Margin % = Profit / Sales
│   └── Discount Tier = Switch()
│
└── 5. Validate Relationships
    └── Ensured referential integrity
```

---

### Phase 3: Data Modeling

**Objective**: Build an efficient star schema for analysis

**Schema Design**:

```
                    ┌─────────────────┐
                    │   📅 Calendar   │
                    │   Dimension     │
                    └────────┬────────┘
                             │
┌─────────────────┐          │          ┌─────────────────┐
│   👥 Customers  │          │          │   📦 Products   │
│   Dimension     │          │          │   Dimension     │
└────────┬────────┘          │          └────────┬────────┘
         │                   │                   │
         │         ┌─────────┴─────────┐         │
         └─────────┤   💰 Sales        ├─────────┘
                   │   Fact Table      │
         ┌─────────┤                   ├─────────┐
         │         └───────────────────┘         │
         │                                       │
┌────────┴────────┐                     ┌────────┴────────┐
│   🏷️ Discounts  │                     │   🚚 Shipping   │
│   Dimension     │                     │   Dimension     │
└─────────────────┘                     └─────────────────┘
```

**Relationships Created**:

| From Table | To Table | Cardinality | Active |
|------------|----------|-------------|--------|
| Sales | Calendar | Many-to-One | ✅ |
| Sales | Customers | Many-to-One | ✅ |
| Sales | Products | Many-to-One | ✅ |
| Sales | Shipping | Many-to-One | ✅ |

---

### Phase 4: DAX Measures Development

**Objective**: Create calculated measures for comprehensive analysis

**Core Measures**:

```dax
// Revenue Metrics
Total Revenue = SUM(Sales[Amount])

Average Order Value = 
    DIVIDE([Total Revenue], DISTINCTCOUNT(Sales[Order_ID]), 0)

Revenue Growth % = 
    VAR CurrentPeriod = [Total Revenue]
    VAR PreviousPeriod = CALCULATE([Total Revenue], DATEADD(Calendar[Date], -1, YEAR))
    RETURN DIVIDE(CurrentPeriod - PreviousPeriod, PreviousPeriod, 0)

// Profitability Metrics
Gross Profit = SUM(Sales[Profit])

Profit Margin % = DIVIDE([Gross Profit], [Total Revenue], 0)

Profit After Discount = 
    [Total Revenue] - SUM(Sales[Discount_Amount])

// Operational Metrics
On-Time Delivery % = 
    DIVIDE(
        COUNTROWS(FILTER(Sales, Sales[Delivery_Status] = "On Time")),
        COUNTROWS(Sales),
        0
    )

Avg Delivery Days = AVERAGE(Sales[Delivery_Days])
```

**Measure Categories**:

| Category | Measures | Purpose |
|----------|----------|---------|
| **Revenue** | 5 | Track sales performance |
| **Profitability** | 4 | Understand margins |
| **Customer** | 3 | Segment analysis |
| **Operations** | 3 | Delivery performance |
| **Time Intelligence** | 4 | YoY, MoM comparisons |

---

### Phase 5: Dashboard Design

**Objective**: Create intuitive, actionable dashboards

#### 📌 Dashboard 1: Executive Summary

```
┌─────────────────────────────────────────────────────────────────────┐
│                    💼 EXECUTIVE SUMMARY                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐    │
│  │  Revenue   │  │  Profit    │  │  Orders    │  │  AOV       │    │
│  │  $2.4M     │  │  $480K     │  │  12,847    │  │  $186      │    │
│  │  ▲ 12%     │  │  ▲ 8%      │  │  ▲ 15%     │  │  ▼ 3%      │    │
│  └────────────┘  └────────────┘  └────────────┘  └────────────┘    │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              Monthly Revenue Trend                           │   │
│  │  📈 ════════════════════════════════════════════════════    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌──────────────────────┐  ┌──────────────────────┐                │
│  │  By Category         │  │  By Region           │                │
│  │  📊 [Bar Chart]      │  │  🗺️ [Map]            │                │
│  └──────────────────────┘  └──────────────────────┘                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

#### 📌 Dashboard 2: Customer & Product Insights

```
┌─────────────────────────────────────────────────────────────────────┐
│                    👥 CUSTOMER & PRODUCT INSIGHTS                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────────┐  ┌──────────────────────┐                │
│  │  Customer Segments   │  │  Top Products        │                │
│  │  🥧 [Donut Chart]    │  │  📊 [Horizontal Bar] │                │
│  │                      │  │                      │                │
│  │  New: 35%           │  │  1. Electronics      │                │
│  │  Repeat: 45%        │  │  2. Clothing         │                │
│  │  Loyal: 20%         │  │  3. Home & Garden    │                │
│  └──────────────────────┘  └──────────────────────┘                │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │           Customer Location Distribution                     │   │
│  │  🗺️ [Filled Map with bubbles]                                │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌──────────────────────┐  ┌──────────────────────┐                │
│  │  Purchase Frequency  │  │  Category Mix        │                │
│  │  📈 [Scatter Plot]   │  │  🗺️ [Treemap]        │                │
│  └──────────────────────┘  └──────────────────────┘                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

#### 📌 Dashboard 3: Profit & Operations

```
┌─────────────────────────────────────────────────────────────────────┐
│                    📦 PROFIT & OPERATIONS                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐    │
│  │  Gross     │  │  Net       │  │  On-Time   │  │  Avg       │    │
│  │  Margin    │  │  Profit    │  │  Delivery  │  │  Ship Days │    │
│  │  20%       │  │  $380K     │  │  87%       │  │  3.2       │    │
│  └────────────┘  └────────────┘  └────────────┘  └────────────┘    │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │         Discount Impact on Profitability                     │   │
│  │  📊 [Waterfall Chart]                                        │   │
│  │                                                               │   │
│  │  Gross Revenue → Discounts → Net Revenue → COGS → Profit    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌──────────────────────┐  ┌──────────────────────┐                │
│  │  Margin by Category  │  │  Shipping Performance│                │
│  │  📊 [Combo Chart]    │  │  📊 [Bar Chart]      │                │
│  └──────────────────────┘  └──────────────────────┘                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

### Phase 6: Testing & Deployment

**Objective**: Ensure accuracy and usability

**Validation Performed**:

| Test | Method | Result |
|------|--------|--------|
| Data Accuracy | Cross-checked with source | ✅ 100% match |
| DAX Logic | Edge case testing | ✅ Passed |
| Performance | Load time measurement | ✅ < 3 seconds |
| Usability | Stakeholder UAT | ✅ Approved |
| Cross-filtering | Interaction testing | ✅ Working |

**Feedback Incorporated**:
- Added drill-through for detailed analysis
- Implemented bookmarks for common views
- Created mobile-optimized layout
- Added export functionality for reports

---

## 📊 Results & Impact

### Quantitative Outcomes

<div align="center">

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| **Report Preparation** | 2-3 days | Real-time | ⬇️ 100% |
| **Data Freshness** | Weekly | Daily | ⬆️ 7x faster |
| **Decision Speed** | Days | Hours | ⬆️ 90% faster |
| **Manual Errors** | Frequent | Eliminated | ⬇️ 100% |
| **Stakeholder Satisfaction** | Low | High | ⬆️ Significant |

</div>

### Deliverables Summary

| Deliverable | Details |
|-------------|---------|
| 📊 Executive Dashboard | 4 KPI cards, trend chart, regional map |
| 👥 Customer Dashboard | Segmentation, product mix, geography |
| 📦 Operations Dashboard | Profitability, discounts, delivery |
| 📋 Documentation | Data dictionary, measure guide |

---

## 💡 Key Insights Delivered

### 🎯 Insight 1: Regional Profitability Gap
> **West region generates 40% of revenue but only 25% of profit**

*Root Cause*: Higher shipping costs and discount rates in West
*Recommendation*: Review shipping partnerships; implement regional pricing

### 💰 Insight 2: Discount Erosion
> **Heavy discounts (>20%) reduce margin by 60% while only increasing volume by 15%**

*Root Cause*: Blanket discount policies without ROI analysis
*Recommendation*: Implement tiered discounts; cap at 15% for most products

### 📦 Insight 3: Category Performance
> **Electronics has highest revenue but lowest margin (8%); Home & Garden has 28% margin**

*Root Cause*: Competitive pricing pressure on electronics
*Recommendation*: Promote high-margin categories; bundle electronics with accessories

### 🚚 Insight 4: Delivery Impact
> **On-time delivery correlates with 35% higher repeat purchase rate**

*Root Cause*: Standard shipping too slow for customer expectations
*Recommendation*: Optimize fulfillment; offer express options

### 📅 Insight 5: Seasonality
> **Q4 accounts for 45% of annual revenue; Q1 is slowest at 15%**

*Root Cause*: Holiday shopping patterns
*Recommendation*: Plan inventory and marketing accordingly; Q1 promotions

---

## 🛠️ Technical Implementation

### Architecture Overview

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Excel/CSV  │ ──▶ │ Power Query │ ──▶ │ Data Model  │ ──▶ │ Dashboards  │
│  Sources    │     │ (ETL)       │     │ (Star Schema)│     │ (3 Pages)   │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

### Key Technical Decisions

| Decision | Rationale |
|----------|-----------|
| Star Schema | Optimal for BI querying and DAX performance |
| Separate Date Table | Enable time intelligence functions |
| Calculated Columns vs Measures | Columns for filters, measures for aggregations |
| Incremental Refresh | Future-proofing for larger datasets |

---

## 💭 Lessons Learned

### What Worked Well

✅ **Early stakeholder involvement** - Aligned expectations from day one

✅ **Iterative development** - Regular demos caught issues early

✅ **Star schema design** - Made DAX calculations efficient

✅ **Clear naming conventions** - Self-documenting measures

### Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| Inconsistent data formats | Created comprehensive Power Query transforms |
| Complex discount logic | Built step-by-step DAX with variables |
| Performance with large data | Optimized model, removed unused columns |
| Stakeholder alignment | Created shared KPI glossary |

### What I'd Do Differently

1. **Establish data governance** earlier in the project
2. **Document assumptions** more thoroughly
3. **Plan for mobile** from the start
4. **Build automated data validation** checks

---

## 📚 Skills Demonstrated

<div align="center">

| Category | Skills |
|----------|--------|
| **Power BI** | Data modeling, DAX, Power Query, Visualizations |
| **Data Engineering** | ETL, Data cleaning, Schema design |
| **Business Intelligence** | KPI definition, Dashboard design, Data storytelling |
| **Analysis** | Trend analysis, Segmentation, Profitability analysis |
| **Communication** | Stakeholder management, Requirements gathering |

</div>

---

## 🔗 Project Links

<div align="center">

| Resource | Link |
|----------|------|
| 📁 **GitHub Repository** | [E-Commerce-Performance-Insights](https://github.com/rahulx2001/E-Commerce-Performance-Insights) |
| 🌐 **Portfolio** | [rahulkumarsingh-portfolio.vercel.app](https://rahulkumarsingh-portfolio.vercel.app) |
| 💼 **LinkedIn** | [linkedin.com/in/rahulx2001](https://linkedin.com/in/rahulx2001) |

</div>

---

<div align="center">

## 📫 Let's Connect

Interested in discussing this project or data analysis opportunities?

[![Email](https://img.shields.io/badge/Email-rahulsinghx2001@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rahulsinghx2001@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/rahulx2001)

---

*Case Study by [Rahul Kumar Singh](https://github.com/rahulx2001) • Data Analyst*

</div>
