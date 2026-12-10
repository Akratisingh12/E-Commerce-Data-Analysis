# E-Commerce Data Analysis (Python & MySQL)

An end-to-end data analytics project that automates the ingestion of Brazilian e-commerce CSV datasets into a MySQL database and performs exploratory data analysis (EDA) using SQL queries, Pandas, Matplotlib, and Seaborn.

---

## Project Overview

This project builds a complete ETL (Extract, Transform, Load) and analytics pipeline:
1. **Automated Database Ingestion:** Reads 7 relational CSV files, cleans column names, handles missing values (`NaN` to SQL `NULL`), dynamically creates MySQL tables, and loads the records.
2. **SQL-Driven Analysis:** Executes analytical SQL queries directly from Python using `mysql-connector-python`.
3. **Data Visualization:** Presents business metrics through KPI cards, bar charts, and trend lines using Matplotlib and Seaborn.

---

## Tech Stack

* **Language:** Python 3
* **Database:** MySQL
* **Libraries:** `pandas`, `numpy`, `mysql-connector-python`, `matplotlib`, `seaborn`
* **Environment:** Jupyter Notebook

---

## Dataset Schema

The project uses 7 relational CSV files loaded into the `pythonproject` MySQL database:

| Table Name | Source File | Description |
| :--- | :--- | :--- |
| `customers` | `customers.csv` | Customer IDs, zip codes, cities, and states |
| `geolocation` | `geolocation.csv` | Zip code prefixes with latitude and longitude |
| `order_items` | `order_items.csv` | Items purchased per order, product IDs, prices, and freight values |
| `orders` | `orders.csv` | Order status and purchase/approval/delivery timestamps |
| `payments` | `payments.csv` | Payment types, installments, and payment values |
| `products` | `products.csv` | Product categories, dimensions, weights, and photo counts |
| `sellers` | `sellers.csv` | Seller IDs, cities, and states |

---

## Key Analyses & Insights

1. **Geographic Reach (Unique Cities):**
   * Identified **4,119 unique cities** across Brazil where customers are located, displayed via a KPI summary card.
2. **2017 Order Volume:**
   * Calculated the total number of orders placed in 2017 using SQL date filtering and visualized it as a KPI card.
3. **Total Sales by Product Category:**
   * Joined `order_items` and `products` across **73 product categories**.
   * Top-performing categories include **Health Beauty** (`1,258,681.34`), **Watches Present** (`1,205,005.68`), **Bed Table Bath** (`1,036,988.68`), **Sport Leisure** (`988,048.97`), and **Computer Accessories** (`911,954.32`).
   * Visualized the Top 10 categories using Matplotlib and Seaborn bar charts.
4. **Installment Payment Adoption:**
   * Found that **51.46%** of all orders were paid using installments (`payment_installments > 1`).
5. **Customer Distribution by State:**
   * Aggregated customer counts across all 27 Brazilian states.
   * **São Paulo (SP)** dominates with `125,238` customers, followed by **Rio de Janeiro (RJ)** (`38,556`) and **Minas Gerais (MG)** (`34,905`).
6. **2018 Monthly Order Trend:**
   * Tracked monthly order volume from January to October 2018.
   * Order volume remained strong from January (`7,269`) through August (`6,512`), followed by a sharp drop in September (`16`) and October (`4`) where the dataset concludes.

---

## Setup & Installation

### 1. Prerequisites
* Python 3.x installed
* MySQL Server running locally on port `3306`

### 2. Clone the Repository
```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>
