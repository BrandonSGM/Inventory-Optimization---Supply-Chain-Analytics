# 📦 Inventory Optimization & Supply Chain Analytics

## 🧠 Business Understanding

### 🏢 Context

This project analyzes the inventory performance of a retail company managing multiple product categories and warehouses. The company faces inefficiencies in inventory management, including overstock, slow-moving products, and capital tied up in unsold goods.

---

### ⚠️ Business Problems

* Excess inventory in low-demand products
* Lack of visibility into aging and dead stock
* Capital tied up in non-performing inventory
* Risk of stockouts in high-demand products
* Inefficient replenishment decisions

---

### ❓ Key Business Questions

* Which products are overstocked?
* Which items have low inventory turnover?
* How much capital is tied up in inventory?
* Which products are at risk of stockout?
* What items require immediate replenishment?

---

### 📊 KPIs

* Inventory Value
* Inventory Turnover
* Days of Inventory (DOH)
* Aging Inventory (%)
* Slow-moving Products

---

### 🧠 Hypothesis

* A small percentage of products accounts for most of the inventory value (Pareto principle)
* A significant portion of inventory has not moved in over 90 days
* Some categories are overstocked while others are understocked

---

## 🧹 Data Cleaning

The dataset was cleaned and validated using Power Query:

* Ensured correct data types across all tables
* Removed null and duplicate values
* Validated key calculations (Revenue, Inventory Value)
* Standardized categorical fields
* Verified referential integrity between tables

Additional derived columns were created to support analysis, such as:

* Year-Month for time-based aggregation
* Inventory status classification

This step ensures data reliability for downstream analysis.

---

## 🧱 Data Model

A star schema was implemented to ensure efficient and scalable analysis.

### Fact Tables

* Sales: transactional data of product sales
* Inventory: daily stock levels and inventory value

### Dimension Tables

* Products: product attributes (category, subcategory)
* Suppliers: supplier information and lead time
* DateTable: calendar table for time-based analysis

### Relationships

* Sales and Inventory are connected to Products via product_id
* DateTable is connected to both Sales and Inventory via date
* All relationships follow a Many-to-One (*:1) structure

This design enables consistent filtering, optimized DAX calculations, and clear business logic.

---
## 📊 Key Metrics

The following core KPIs were developed using DAX:

* **Total Revenue**: Total sales value generated
* **Total Units Sold**: Number of units sold
* **Inventory Value**: Total monetary value of inventory
* **Inventory Value (Lastes)**: Total monetary value of inventory on last date
* **Stock Units (Lastest)**: Total units available in inventory on last date
* **Average Inventory**: Average inventory value over time on context of date 

These metrics serve as the foundation for advanced calculations such as inventory turnover and days of inventory.

Dado que el inventario es un snapshot temporal, implementé medidas que capturan el valor en la última fecha disponible en el contexto de análisis, evitando la sobreestimación causada por la agregación histórica.

## Advance Metrics 

Inventory Turnover
Cuántas veces vendes tu inventario en un periodo

Days of Inventory (DOH)
Cuántos días puedes operar con el inventario actual

Inventory to Sales Ratio

El inventory turnover global de 2.14 indica que el inventario se renovó aproximadamente dos veces durante el periodo de análisis de seis meses, lo que equivale a una baja rotación mensual.

El DOH de 170 días refuerza este hallazgo, mostrando que la empresa puede operar cerca de 5.6 meses con el inventario actual, evidenciando un exceso de stock y capital inmovilizado.

A nivel de producto, se identifican ítems con turnover menor a 1 y altos niveles de inventario, lo que indica slow-moving o dead stock, representando oportunidades claras de optimización mediante reducción de compras o estrategias de liquidación.

Por otro lado, existen productos con alta rotación y bajo nivel de stock, lo que sugiere riesgo de quiebre y potencial pérdida de ingresos, siendo candidatos prioritarios para reposición.

Finalmente, aunque el inventory-to-sales ratio de 0.33 no sugiere un exceso crítico en términos absolutos, su combinación con un alto DOH indica ineficiencia en la gestión del inventario más que un problema de volumen total.
