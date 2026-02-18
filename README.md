# 🏙 Luxury Housing Sales Analytics – Bengaluru

## 📌 Project Overview

This project presents a complete **end-to-end real estate analytics solution** built using:

* 🐍 Python (Data Cleaning & Feature Engineering)
* 🗄 MySQL (RDBMS Data Storage)
* 📊 Power BI (Interactive Dashboard & Business Intelligence)

The objective is to analyze luxury housing sales data in Bengaluru and derive meaningful business insights for developers, investors, and sales teams.

---

# 🎯 Business Objective

To answer key real estate business questions:

* How do bookings trend across quarters?
* Which micro-markets drive the highest revenue?
* Which builders dominate the luxury segment?
* What configurations are most in demand?
* Does amenity score impact booking success?
* What factors influence booking conversion?

---

# 🧱 Project Architecture

```
Raw CSV
   ↓
Python (Data Cleaning + EDA + Feature Engineering)
   ↓
Cleaned CSV
   ↓
MySQL Database (luxury_housing table)
   ↓
Power BI (Direct SQL Connection)
   ↓
Interactive Dashboard + KPIs
```

---

# 🐍 Step 1: Data Cleaning & Preprocessing (Python)

## 🔹 Libraries Used

* pandas
* numpy
* matplotlib
* seaborn
* sqlalchemy
* pymysql

---

## 🔹 Data Cleaning Steps

✔ Removed duplicate Property_ID
✔ Cleaned inconsistent formats in Ticket_Price_Cr
✔ Removed negative placeholder values (-1 → NaN)
✔ Standardized text columns (Developer_Name, Micro_Market, Configuration)
✔ Converted Purchase_Quarter to datetime
✔ Created Quarter_Number column
✔ Created Booking_Flag from Possession_Status
✔ Engineered Price_per_Sqft feature

---

## 🔹 Missing Value Handling

| Column          | Strategy Used                                 |
| --------------- | --------------------------------------------- |
| Amenity_Score   | Median Imputation                             |
| Buyer_Comments  | Filled with "No Comment"                      |
| Ticket_Price_Cr | Grouped Median (Micro_Market + Configuration) |
| Unit_Size_Sqft  | Grouped Median                                |

This ensures:

* No artificial distortion
* Preserves distribution shape
* Maintains business realism

---

## 🔹 Outlier Treatment

Used IQR (Interquartile Range) method to cap extreme values.

Result:

* Reduced skewness
* Stabilized distributions
* Improved modeling reliability

---

## 🔹 Correlation Insights

| Relationship                      | Correlation |
| --------------------------------- | ----------- |
| Price_per_Sqft vs Unit_Size_Sqft  | -0.73       |
| Price_per_Sqft vs Ticket_Price_Cr | +0.62       |
| Unit_Size_Sqft vs Ticket_Price_Cr | ~0          |

### Key Insight:

> Location and pricing strategy dominate size in luxury housing.

---

# 🗄 Step 2: SQL – Load into MySQL

## 🔹 Database Creation

```python
CREATE DATABASE IF NOT EXISTS real_estate_db;
```

## 🔹 Table Creation

Table Name: `luxury_housing`

Loaded using:

```python
df.to_sql("luxury_housing", con=engine, if_exists="replace", index=False)
```

---

## 🔹 SQL Validation Queries

### Total Rows

```sql
SELECT COUNT(*) FROM luxury_housing;
```

### Booking Distribution

```sql
SELECT Booking_Flag, COUNT(*)
FROM luxury_housing
GROUP BY Booking_Flag;
```

### Average Ticket Price per Developer

```sql
SELECT Developer_Name, AVG(Ticket_Price_Cr)
FROM luxury_housing
GROUP BY Developer_Name
ORDER BY AVG(Ticket_Price_Cr) DESC;
```

---

# 📊 Step 3: Power BI Dashboard

Connected Power BI directly to MySQL database.

## 🔹 Dashboard Features

✔ Quarterly Booking Trends
✔ Builder Revenue Ranking
✔ Amenity Score vs Booking Success
✔ Booking Conversion Rate by Micro Market
✔ Configuration Demand Analysis
✔ Sales Channel Efficiency
✔ Top 5 Builders KPI Cards
✔ Geographical Insights

---

# 📈 Key Business Insights

### 🏙 Location Impact

Micro-market strongly influences pricing and booking behavior.

### 💰 Premium Buyers

Higher ticket prices do not reduce booking likelihood in luxury segment.

### 🏢 Builder Performance

Revenue leadership varies by quarter.

### 🏠 Configuration Demand

3BHK & 4BHK show stronger absorption rates than 5BHK+.

### 🛣 Connectivity & Amenities

High amenity score correlates with stronger booking success.

---

# 🧠 Tools & Technologies

| Tool       | Purpose                  |
| ---------- | ------------------------ |
| Python     | Data Cleaning & Analysis |
| Pandas     | Data Manipulation        |
| Seaborn    | Visualization            |
| MySQL      | Data Storage             |
| SQLAlchemy | Python–SQL Integration   |
| Power BI   | Dashboard & Reporting    |

---

# 📂 Project Structure

```
Luxury-Housing-Analytics/
│
├── Luxury_Housing_Bangalore.csv
├── clean_real_estate_data.csv
├── real_estate_analysis.ipynb
├── README.md
```

---



Tell me what you want next.

