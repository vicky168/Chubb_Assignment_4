# 🧩 ShopVerse Daily ETL Pipeline – Apache Airflow  
### Chubb Assignment 4 – End-to-End ETL Implementation

This project implements a fully automated **ETL pipeline** using **Apache Airflow**, **Docker**, and **PostgreSQL**.  
The objective is to simulate a real-world daily data ingestion and transformation workflow for the fictional **ShopVerse** e-commerce business.

---

## 📌 1. Project Overview

The pipeline runs every day at **01:00 AM** and processes raw data files located in a landing zone:

- `customers.csv`
- `products.csv`
- `orders.json`

These files are detected using `FileSensor`, processed into staging tables, transformed into warehouse tables, validated with data quality checks, and finally routed through branching logic.

### **ETL Flow**
```

Landing → Staging → Warehouse → Data Quality Checks → Branching → End

```

---

## 📂 2. Folder Structure

```

AIRFLOW-DOCKER/
│
├── dags/
│   └── shopverse_daily_pipeline.py       # Main DAG
│
├── data/
│   └── landing/
│        ├── customers/customers.csv
│        ├── orders/orders.json
│        └── products/products.csv
│
├── logs/
├── plugins/
│
├── docker-compose.yaml
└── .env

```

---

## ⚙️ 3. How the Pipeline Works

### 🔹 **1. File Detection (Landing Zone)**
The pipeline waits for all 3 required files:
- customers.csv  
- products.csv  
- orders.json  

Using **Airflow FileSensor**, the DAG starts only when all files are present.

---

### 🔹 **2. Staging Layer**
Raw data is extracted and loaded into staging tables:
- `stg_customers`
- `stg_products`
- `stg_orders`

Operations performed:
- Staging tables are truncated before each load
- CSVs loaded using PostgreSQL `COPY`
- JSON orders loaded row-by-row via Python

---

### 🔹 **3. Warehouse Layer**
Transformed and cleaned data is written into warehouse tables:

#### **Dimension Tables**
- `dim_customers`
- `dim_products`

Both use **upsert logic** to avoid duplicates.

#### **Fact Table**
- `fact_orders`  
Includes:
- Duplicate elimination (delete matching order_ids first)
- Currency mismatch flag
- Timestamp converted to UTC

---

### 🔹 **4. Data Quality Checks**
Two checks are performed:
1. `dim_customers` is not empty  
2. `fact_orders` contains at least one valid order  

If any check fails → DAG stops.

---

### 🔹 **5. Branching Logic**
Based on valid order volume:
- If `< threshold` → `warn_low_volume`  
- Else → `normal_completion`

Both finish at the final `end` task.

---

## 🗃️ 4. Database Schema Summary

### Staging Tables
- stg_customers
- stg_products
- stg_orders

### Warehouse Tables
- dim_customers (PK: customer_id)
- dim_products (PK: product_id)
- fact_orders (PK: order_id)

Full schema is available in:

```

sql_scripts.sql

````

---

## ▶️ 5. Running the Pipeline

### **Start Airflow**
```cmd
docker compose up -d
````

### **Place Input Files**

```
AIRFLOW-DOCKER/data/landing/customers/customers.csv
AIRFLOW-DOCKER/data/landing/products/products.csv
AIRFLOW-DOCKER/data/landing/orders/orders.json
```

### **Access Airflow UI**

```
http://localhost:8080
```

### **Trigger DAG**

Run manually or wait for scheduled time (01:00 AM).

---

## 📸 6. Screenshots Included

You can include these screenshots in your repo:

* Folder structure
* DAG graph view
* Successful DAG run
* Airflow UI overview

File names:

```
Folder Structure of DAG.jpg
Graph_after_successful_DAG_Run.jpg
OVERVIEW OF APACHE AIRFLOW.jpg
Successful_running_tasks.jpg
```

---

## 📜 7. DAG Code Location

The full DAG file is located at:

```
/dags/shopverse_daily_pipeline.py
```

It contains:

* FileSensors
* Staging tasks
* Warehouse tasks
* Data quality checks
* Branching
* End task

---

## 🛠️ 8. Technologies Used

| Technology     | Role                      |
| -------------- | ------------------------- |
| Apache Airflow | Workflow orchestration    |
| Docker Compose | Containerized environment |
| PostgreSQL     | Data warehouse            |
| Python         | ETL scripting             |
| CSV & JSON     | Input data formats        |

---


## 🎉 9. Summary

This project demonstrates your ability to build a **real-world data engineering pipeline** using Airflow, including:

* Automated scheduling
* File-based ingestion
* Staging + warehouse modeling
* Data quality enforcement
* Branching logic
* Monitoring through Airflow UI

