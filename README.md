# 📚 Online Bookstore SQL Project

## 📌 Project Overview
This project focuses on managing and analyzing an Online Bookstore database using PostgreSQL. It contains information about books, customers, and orders.

The objective is to practice SQL queries and analyze bookstore data to generate useful business insights.

## 🛠️ Technologies Used
- PostgreSQL
- pgAdmin 4
- SQL

## 🗂️ Database Structure

The database consists of three main tables:

### 1. Books
Contains information about books.
- Book_ID
- Title
- Author
- Genre
- Published_Year
- Price
- Stock

### 2. Customers
Contains customer information.
- Customer_ID
- Name
- Email
- Phone
- City
- Country

### 3. Orders
Contains customer order information.
- Order_ID
- Customer_ID
- Book_ID
- Order_Date
- Quantity
- Total_Amount

## 📊 SQL Concepts Covered
- Database and Table Creation
- Data Import using CSV
- SELECT and WHERE
- ORDER BY and LIMIT
- Aggregate Functions (SUM, AVG, COUNT)
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- DISTINCT
- COALESCE
- Subqueries

## 📁 Project Files

| File | Description |
|---|---|
| online_bookstore.sql | SQL queries and database structure |
| Books.csv | Books dataset |
| Customers.csv | Customers dataset |
| Orders.csv | Orders dataset |

## 🎯 Project Analysis
This project answers questions such as:
- Which books belong to the Fiction genre?
- What is the total stock available?
- Which books are the most expensive?
- What is the total revenue generated?
- Which customers have placed multiple orders?
- Which authors have sold the most books?
- Who are the top spending customers?

## 🚀 How to Run the Project
1. Install PostgreSQL and pgAdmin 4.
2. Create the OnlineBookstore database.
3. Open the SQL file in pgAdmin 4.
4. Import the Books, Customers, and Orders CSV datasets.
5. Execute the SQL queries to explore the data.

## 👨‍💻 Author
Purva Bhurke

GitHub: [Omallikatti](https://github.com/Omallikatti)

