# 📊 Seller Dashboard Overview

## 1. Purpose

The **Seller Dashboard** provides sellers with a centralized, visual interface to monitor sales, orders, and product performance.
It enables data-driven decisions, operational insights, and performance tracking across various timeframes.

The dashboard is designed to be simple, accessible, and visually engaging, while also providing transparency for small producers and established vendors alike.

---

## 2. Objectives

* Give sellers a **real-time view of business performance**.
* Offer **interactive charts and visual summaries**.
* Allow easy navigation to **detailed product reports and orders**.
* Ensure **data accuracy** through API integration with Jumpseller.
* Maintain **accessibility and usability** across devices.

---

## 3. User Roles

| Role       | Responsibilities                                       |
| ---------- | ------------------------------------------------------ |
| **Seller** | Views and analyzes dashboard data                      |
| **Admin**  | Monitors overall system metrics (optional)             |
| **System** | Aggregates and refreshes sales/order data periodically |

---

## 4. User Flow Diagram

```text
┌──────────────────────────────┐
│ Seller logs into dashboard   │
└──────────────┬───────────────┘
               ↓
 System fetches metrics via API
               ↓
┌──────────────────────────────┐
│ Seller Dashboard displays:   │
│  - Total Sales               │
│  - Orders                    │
│  - Top Products              │
│  - Sales Trends              │
└──────────────┬───────────────┘
               ↓
Seller interacts (date range filter, refresh, view details)
               ↓
 Data refresh → Dashboard updates live
```

---

## 5. Dashboard Components

| Component                  | Description                                          |
| -------------------------- | ---------------------------------------------------- |
| **DashboardHeader.tsx**    | Displays summary metrics (Total Sales, Orders)       |
| **SalesChart.tsx**         | Visualizes sales over time (line or bar chart)       |
| **RecentOrders.tsx**       | Shows latest orders with quick actions               |
| **TopProducts.tsx**        | Ranks top-selling items                              |
| **QuickActions.tsx**       | Shortcuts to reports, products, and promotions       |
| **PerformanceFilters.tsx** | Allows selecting timeframes (daily, weekly, monthly) |

---

## 6. Data Flow Diagram

```text
[Frontend React Dashboard]
        │
        ▼
Fetch metrics → /api/dashboard
        │
        ▼
[FastAPI Backend Service]
        │
        ▼
Calls → Jumpseller API (orders, products, sales)
        │
        ▼
Aggregates + formats data
        │
        ▼
Returns JSON → Frontend
        │
        ▼
Charts & summaries update dynamically
```

---

## 7. Dashboard Metrics

| Metric                        | Description                              | Example                  |
| ----------------------------- | ---------------------------------------- | ------------------------ |
| **Total Sales**               | Revenue for selected timeframe           | $12,430                  |
| **Orders**                    | Number of completed orders               | 246                      |
| **Top Products**              | Ranked by sales volume                   | “Fairtrade Coffee Beans” |
| **Conversion Rate**           | % of site visits that became sales       | 3.4%                     |
| **Average Order Value (AOV)** | Average total per order                  | $50.52                   |
| **Performance Trend**         | Time-based visualization of sales/orders | Graph                    |

---

## 8. Design Principles

* **Data clarity:** Highlight key insights, not overload.
* **Visual hierarchy:** Metrics -> Charts -> Detailed tables.
* **Consistency:** Same layout structure across all vendor tools.
* **Transparency:** Sellers can always trace data back to real orders.

