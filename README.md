# **🌟 DATA DIGGER – SQL DATABASE MANAGEMENT PROJECT 🌟**


## **📌 1. Project Introduction**

**Data Digger** is a SQL-based database management project developed using **MySQL**. The main purpose of this project is to understand how databases are created, managed, updated, and analyzed using SQL queries.

This project focuses on managing customer details, orders, products, and order details through relational database tables.

It demonstrates the practical implementation of SQL commands and database concepts used in real-world applications.

## **🎯 2. Project Objectives**

The main objectives of this project are:

- 📂 To create and manage database tables using SQL.
- 👥 To store and manage customer information.
- 🛒 To maintain product and order information.
- 🔗 To understand primary keys and foreign keys.
- ➕ To insert new records into database tables.
- 🔍 To retrieve specific information using SELECT queries.
- ✏️ To update existing records.
- ❌ To delete unwanted records.
- 📊 To perform calculations using aggregate functions.
- 📈 To understand sorting, filtering, and grouping operations.

## **🛠️ 3. Technologies Used**

| Technology          | Description                     |
| ------------------- | ------------------------------- |
| 🐬 MySQL            | Database Management System      |
| 💻 SQL              | Structured Query Language       |
| 🖥️ MySQL Workbench | SQL query execution environment |

## **🗂️ 4. Database Structure**

This project consists of **4 main tables**:

### **👥 1. Customers Table**

This table stores customer information.

| Column Name | Description                    |
| ----------- | ------------------------------ |
| Customer_ID | Unique customer identification |
| Name        | Customer name                  |
| Email       | Customer email address         |
| Address     | Customer residential address   |

### **🛍️ 2. Orders Table**

This table stores customer order information.

| Column Name  | Description                 |
| ------------ | --------------------------- |
| Order_id     | Unique order identification |
| Customer_id  | Customer reference ID       |
| Order_date   | Date of order               |
| Total_amount | Total order amount          |

### **📦 3. Products Table**

This table maintains product information and stock availability.

| Column Name  | Description                |
| ------------ | -------------------------- |
| Product_id   | Unique product ID          |
| Product_Name | Product name               |
| Price        | Product price              |
| Stock        | Available product quantity |

### **🧾 4. OrderDetails Table**

This table stores detailed information about products included in orders.

| Column Name    | Description            |
| -------------- | ---------------------- |
| OrderDetail_ID | Unique order detail ID |
| Order_id       | Order reference ID     |
| Product_id     | Product reference ID   |
| Quantity       | Number of products     |
| Sub_Total      | Subtotal amount        |

## **🔗 5. Database Relationships**

The project uses primary keys and foreign keys to establish relationships between tables.

**Relationships:**

- 👥 One customer can place multiple orders.
- 🛒 Each order belongs to a customer.
- 🧾 One order can have multiple order details.
- 📦 Each order detail refers to a product.

**Database Relationship Diagram:**

```
       👥 CUSTOMERS
             |
             | Customer_ID
             |
             ▼
         🛒 ORDERS
             |
             | Order_id
             |
             ▼
       🧾 ORDERDETAILS
             ▲
             |
             | Product_id
             |
         📦 PRODUCTS
```

## **💡 6. SQL Concepts Used**

The following SQL commands and concepts are implemented in this project:

| SQL Command  | Purpose                       |
| ------------ | ----------------------------- |
| CREATE TABLE | Creates database tables       |
| INSERT INTO  | Inserts records               |
| SELECT       | Displays records              |
| UPDATE       | Modifies existing records     |
| DELETE       | Deletes records               |
| WHERE        | Filters records               |
| ORDER BY     | Sorts records                 |
| BETWEEN      | Selects values within a range |
| MAX()        | Finds maximum value           |
| MIN()        | Finds minimum value           |
| AVG()        | Calculates average            |
| SUM()        | Calculates total              |
| COUNT()      | Counts records                |
| GROUP BY     | Groups similar records        |
| LIMIT        | Restricts output records      |
| PRIMARY KEY  | Uniquely identifies records   |
| FOREIGN KEY  | Connects related tables       |

## **⚙️ 7. Project Execution Steps**

Follow these steps to execute the project:

1. 🖥️ Open MySQL Workbench.
2. 🔌 Connect to your MySQL server.
3. 📄 Open the `data_digger_pr1.sql` file.
4. 🔍 Review the SQL queries.
5. ▶️ Execute the CREATE TABLE statements.
6. ➕ Insert sample records into the tables.
7. 🔎 Execute SELECT queries to display records.
8. ✏️ Test UPDATE and DELETE operations.
9. 📊 Execute aggregate functions and filtering queries.
10. ✅ Verify the final database results.

## **📚 8. Learning Outcomes**

By completing this project, I learned:

- How to create relational database tables.
- How to insert, update, delete, and retrieve data.
- How primary keys and foreign keys work.
- How to establish relationships between tables.
- How to use SQL aggregate functions.
- How to filter and sort database records.
- How to group data and perform basic database analysis.
- How to execute SQL queries using MySQL Workbench.

## **🚀 9. Future Scope**

This project can be improved by adding the following features:

- 🔐 User login and authentication system.
- 📊 Advanced sales reports and analysis.
- 🛍️ Product category management.
- 💳 Payment details management.
- 📈 Monthly and yearly sales reports.
- 🔎 Advanced queries using JOIN operations.
- ⚡ Database optimization using indexes.
- 📑 Views and stored procedures.

## **🏆 10. Conclusion**

**Data Digger** is a practical SQL database management project that helps understand the fundamentals of relational databases and SQL operations.

Through this project, I gained practical knowledge of creating tables, managing records, establishing relationships, and performing data analysis using SQL.

This project improved my understanding of database management systems and provided a strong foundation for learning advanced SQL concepts.

## **👨‍💻 11. Project Information**

| Details            | Information             |
| ------------------ | ----------------------- |
| 📌 Project Name    | Data Digger             |
| 💻 Project Type    | SQL Database Management |
| 🐬 Database        | MySQL                   |
| 🛠️ Language       | SQL                     |
| 📂 Main File       | `data_digger_pr1.sql`   |
| 🎓 Project Purpose | Academic Submission     |

## **✨ THANK YOU ✨**


Correct these errors and test the complete SQL script before submitting. A README alone cannot guarantee 10/10, but this format gives your submission a professional structure.
