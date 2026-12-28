[← Back to Portfolio](./README.md)

# Supermarket Relational Inventory Database

## 1. Problem Statement

Every day, a supermarket must answer basic but critical questions: What is on our shelves? What is selling? What should we reorder, how much, and from whom?

The information needed to answer them is generated when goods are bought from suppliers, when customers make purchases and when stock is adjusted for reasons such as damage, expiry or counting errors. However, when these records are kept separately, they do not give management a single, reliable picture of the business. A sales record may show that a product is selling quickly without showing how much remains or who supplies it. Similarly, a stock shortfall may be noticed without a clear way to tell whether it resulted from sales, damage, loss or a recording error.

This gap has practical consequences. Popular items may run out, leading to lost sales and disappointed customers, while slow-moving goods may be overstocked, tying up money and increasing the risk of expiry and waste. Staff may also spend valuable time comparing records by hand, only to produce reports that are late or inconsistent.

The supermarket therefore needs a connected inventory system that links suppliers, products, purchases, sales and stock adjustments. This would allow management to trace the movement of each product from supplier to shelf to customer, and to make timely, well-informed decisions on purchasing and replenishment.

## 2. What I Built

To address this challenge, I designed and implemented a relational database using Microsoft SQL Server.

Rather than treating each business activity as an isolated dataset, I structured the information into eight related tables: Products, Suppliers, Opening Inventory, Sales, Purchases, Stock Adjustments, Stockout Events and Year-End Inventory.

I established relationships between the tables using Primary Keys (PK) and Foreign Keys (FK), ensuring that records belonging to the same business entities could be connected accurately.

This approach introduced referential integrity, helping to prevent invalid references between related records and establishing a structured foundation for querying, reporting and inventory analysis.

### a. Database Diagram (Inventory Management)

<p align="center">
  <img src="./Inventory Management.png" alt="Supermarket Inventory Management Database Diagram" width="90%" />
</p>

### b. Inventory Video (Database Diagram, Constraints, Primary & Foreign Keys)

<p align="center">
  <video src="https://raw.githubusercontent.com/Nchedochukwuanastaia22/Nchedochukwuanastaia22/main/Inventory_Database_Project.mp4" controls width="90%"></video>
</p>

[Open or download Inventory Video](./https://drive.google.com/file/d/1_uXAVHQS2VP8awjjkX15xcQVME8riQIX/view?usp=sharing)

## 3. SQL JOIN Operations and Their Business Applications

To demonstrate and utilise the relationships established in the database, I implemented the following SQL JOIN operations:

1. Products and Suppliers – INNER JOIN

Connects product records to their preferred suppliers, making it possible to identify who supplies each product, their location and expected delivery lead time. This supports supplier analysis and replenishment planning.

2. Sales and Products – INNER JOIN

Combines sales transactions with product information to examine sales quantities ordered and delivery status. This supports purchasing analysis and supplier monitoring.

3. Products and Stock Adjustments – INNER JOIN

Connects products to their stock adjustment records, making it possible to investigate inventory increases, decreases and the reasons behind stock corrections.

4. Products and Opening Inventory – INNER JOIN

Combines product details with opening inventory records to establish the initial stock position of each product suppliers, quantities ordered and delivery status. This supports purchasing analysis and supplier monitoring.

5. Products and Stock Adjustments – INNER JOIN

Connects products to their stock adjustment records, making it possible to investigate inventory increases, decreases and the reasons behind stock corrections.

6. Products and Opening Inventory – INNER JOIN

Combines product details with opening inventory records to establish the initial stock position of each product at the beginning of the reporting period.

7. Products and Sales – LEFT JOIN

Identifies products without matching sales records while retaining all products in the result. This helps highlight products with no recorded sales for further investigation.

### a. Screenshot of the Queries (Inventory Management)

<p align="center">
  <img src="./Inventory Mgt.png" alt="SQL JOIN Queries Screenshot" width="90%" />
</p>

### b. Queries Bearing the Insights

[View or download Inventory_Mgt_Joins](./Inventory Mgt.png)

## 4. What Changed

The implementation transformed separate, disconnected datasets into a structured relational database where information can be accessed and analysed across interconnected business activities.

It established a consistent data foundation for:

* Retrieving related business information without manually combining separate datasets.
* Improving the reliability of records through primary key and foreign key constraints.
* Analysing product, sales, supplier relationships, purchasing activities and inventory adjustments etc together.
* Identifying products without recorded sales for further investigation.
* Supporting more efficient reporting and evidence-based inventory decisions.

Most importantly, the database provides the foundation for the next phase of the project: developing an inventory intelligence and stock replenishment system that helps management determine what to reorder, when to reorder and how much to purchase.

[← Back to Portfolio](./README.md)


