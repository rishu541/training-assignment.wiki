### MYSQL

MySQL is one most popular Open Source SQL database management systems developed, distributed, and supported by Oracle Corporation.

A database is a structured collection of data. To add, access, and process data stored in a computer database, we need a database management system such as MySQL Server. Since computers are very good at handling large amounts of data, database management systems play a central role in computing, as standalone utilities, or as parts of other applications.

#### Features of MYSQL

MYSQL provides various features that make it an ideal choice for managing data. Some of these features include:

- Easy to Use: MYSQL is user-friendly and easy to use, even for non-technical users.
- Scalability: MYSQL can handle large volumes of data, making it scalable for small and large businesses.
- Security: MYSQL provides various security features like encryption and password protection to secure data.
- High Availability: MYSQL ensures high availability by providing features like replication and clustering.
- Customizability: MYSQL is highly customizable, allowing users to tailor the database to their specific needs.

Overall, MYSQL is a reliable and efficient database management system that can be used for various purposes. If you are looking for a database management system, MYSQL is definitely worth considering.

MYSQL uses SQL (Structured Query Language) to manage and operate the database.

SQL is used to do all kinds of operations on a database like create, insert, update, delete, and drop databases.

### SQL (Structured Query Language)

Structured Query Language (SQL) is a popular programming language used for managing relational databases. Testing SQL code is essential to ensure that the code functions as expected and produces accurate results.

**Types of SQL**

1. **Data Definition Language (DDL)**
- DDL changes the structure of the table like creating a table, deleting a table, altering a table, etc.
- All the command of DDL are auto-committed that means it permanently save all the changes in the database.

Commands that come under DDL:

- **CREATE**
- **ALTER**
- **DROP**
- **TRUNCATE**
2. **Data Definition Language (DDL)**
- DML commands are used to modify the database. It is responsible for all form of changes in the database.
- The command of DML is not auto-committed that means it can't permanently save all the changes in the database. They can be rollback.

Commands comes under DDL:

- **INSERT**
- **UPDATE**
- **DELETE**
3. **Data Control Language (DCL)**
   
   DCL commands are used to grant and take back authority from any database user.
   
   Here are some commands that come under DCL:
   
   - **Grant**
   
   - **Revoke**

### MYSQL Database

 A database is a **structured collection** of data that is organized and stored in a specific format that allows for efficient retrieval and management of the data.

A MySQL database consists of one or more tables, each of which contains a set of related data organized into rows and columns. Each column in a table represents a specific data element, and each row represents a specific record or instance of that data element.

#### Create Database

Create database command is used to create a new database in MYSQL.

```sql
CREATE DATABASE [IF NOT EXISTS] <databasename>;
CREATE DATABASE hotwax;
```

#### Use Database

The use database command is used to select a database to use for creating table inside it.

```sql
USE <databasenmae>;
USE hotwax;
```

#### Show Database

In SQL, the SHOW DATABASES command is used to list all the databases that exist on a server. This command is particularly useful when you want to know what databases are available to you, or if you want to verify that a database you created actually exists.

```sql
SHOW DATABASES;
SHOW DATABASES LIKE <pattern>;
SHOW DATABASES LIKE 'hotwax';
```

#### MYSQL Drop Database

The MySQL DROP DATABASE statement is used to delete a database, including all tables and data contained within it. The syntax for using the DROP DATABASE statement is as follows:

```sql
DROP DATABASE [IF NOT EXISTS] <databasename>;
DROP DATABASE hotwax;
```

The statement must be executed by a user with appropriate privileges to delete the database. Once the statement is executed, the database and all its contents are permanently deleted, and cannot be recovered.

### MYSQL Tables

Tables are a fundamental component of MySQL databases. A table comprises rows and columns, with each column representing a specific type of data, and each row representing a record or instance of that data. MySQL tables can be created, modified, and deleted using SQL queries.

#### Create Table

To create a table in MySQL, the CREATE TABLE statement is used. This statement specifies the columns and data types for the table, as well as any constraints or indexes that should be applied.

Example of `CREATE TABLE`:

```sql
CREATE TABLE emp (
  id INT NOT NULL AUTO_INCREMENT,
  first_name VARCHAR(50) NOT NULL,
  last_name VARCHAR(50) NOT NULL,
  email VARCHAR(100) NOT NULL,
  PRIMARY KEY (id)
);
```

#### Alter Table

In MySQL, the **ALTER TABLE** statement is used to modify an existing table. It can be used to add or remove columns, change column data types, add or remove indexes, and more.

Example of Alter Table **(Adding):**

```sql
ALTER TABLE employees
ADD COLUMN phone_number VARCHAR(20) AFTER email;
```

**Modify**

```sql
ALTER TABLE employees
MODIFY COLUMN hire_date DATETIME;
```
**Rename**

```sql
ALTER TABLE employees
RENAME TO employees_backup;
```
**Drop**

```sql
ALTER TABLE employees
DROP COLUMN phone_number;
```
Overall, ALTER TABLE is a powerful statement that allows developers to modify existing tables in MySQL using SQL queries.

#### Show Tables
MYSQL provides a SHOW TABLES command to list all the tables in a database. This command is particularly useful when you want to know what tables are available to you, or if you want to verify that a table you created actually exists.

```sql
SHOW TABLES;
SHOW TABLES LIKE <pattern>;
SHOW TABLES LIKE 'emp';
```
#### Descibe Table
Describe table command is used to get the structure of a table.

```sql
DESCRIBE <tablename>;
DESCRIBE emp;
```
#### Drop Table
The DROP TABLE statement is used to delete a table from a MySQL database. The syntax for using the DROP TABLE statement is as follows:

```sql
DROP TABLE [IF EXISTS] <tablename>;
DROP TABLE emp;
```
The statement must be executed by a user with appropriate privileges to delete the table. Once the statement is executed, the table and all its contents are permanently deleted, and cannot be recovered.

### MYSQL Temporary Tables
MYSQL provides a temporary table feature that allows you to create a temporary table that is only accessible to the current session. This is useful for storing intermediate results from a query, or for performing complex operations on a table without affecting the original table.

#### Create Temporary Table
To create a temporary table in MySQL, the CREATE TEMPORARY TABLE statement is used. This statement specifies the columns and data types for the table, as well as any constraints or indexes that should be applied.

```sql
CREATE TEMPORARY TABLE temp_table (
  id INT NOT NULL AUTO_INCREMENT,
  first_name VARCHAR(50) NOT NULL,
  last_name VARCHAR(50) NOT NULL,
  email VARCHAR(100) NOT NULL,
  PRIMARY KEY (id)
);
```
#### Drop Temporary Table
To drop a temporary table in MySQL, the DROP TEMPORARY TABLE statement is used. This statement specifies the name of the table to be dropped.

```sql
DROP TEMPORARY TABLE temp_table;
```
#### MYSQL SHOW COLUMNS
The SHOW COLUMNS command is used to list all the columns in a table. This command is particularly useful when you want to know what columns are available to you, or if you want to verify that a column you created actually exists.

```sql
SHOW COLUMNS FROM <tablename>;
SHOW COLUMNS FROM emp;
SELECT INFORMATION_SCHEMA.COLUMNS FROM emp;
```
### MYSQL Views
MYSQL Views are virtual tables that are created from a query. They are used to simplify complex queries, and to provide a layer of abstraction between the database and the application.
They are similar to stored procedures, but they are read-only and are not executed until they are explicitly referenced.
Views are created using the `CREATE VIEW` statement, and dropped using the `DROP VIEW` statement.
Example:
  
  ```sql
  CREATE VIEW emp_view AS
  SELECT id, first_name, last_name, email
  FROM emp;
  ```
### MYSQL Indexes
Indexes are used to improve the performance of queries in MySQL. They are created using the `CREATE INDEX` statement, and dropped using the `DROP INDEX` statement.
Example:
  
  ```sql
  CREATE INDEX idx_emp_email ON emp (email);
  ```
### MYSQL Triggers
Triggers are special stored procedures that are automatically executed when a specific event occurs in MySQL. They are used to enforce data integrity, and to automatically update data in related tables.
Triggers are created using the `CREATE TRIGGER` statement, and dropped using the `DROP TRIGGER` statement.
Example:
  
  ```sql
  CREATE TRIGGER emp_email_insert
  BEFORE INSERT ON emp
  FOR EACH ROW
  SET NEW.email = CONCAT(NEW.first_name, '.', NEW.last_name, '@example.com');
  ```
### MYSQL Stored Procedures
Stored procedures are special functions that are stored in the database and can be executed using SQL queries. They are used to encapsulate complex logic, and to improve the performance of queries.
Stored procedures are created using the `CREATE PROCEDURE` statement, and dropped using the `DROP PROCEDURE` statement.
Example:
  
  ```sql
  CREATE PROCEDURE get_emp_by_id (IN id INT)
  BEGIN
    SELECT id, first_name, last_name, email
    FROM emp
    WHERE id = id;
  END;
  ```

### MYSQL Functions
Functions are special subroutines that are stored in the database and can be executed using SQL queries. They are used to encapsulate complex logic, and to improve the performance of queries.
Functions are created using the `CREATE FUNCTION` statement, and dropped using the `DROP FUNCTION` statement.
Example:
  
  ```sql
  CREATE FUNCTION get_emp_by_id (id INT)
  RETURNS VARCHAR(100)
  BEGIN
    DECLARE result VARCHAR(100);
    SELECT CONCAT(first_name, ' ', last_name) INTO result
    FROM emp
    WHERE id = id;
    RETURN result;
  END;
  ```
### MYSQL Events
Events are special scheduled tasks that are executed automatically at a specific time or interval in MySQL. They are used to automate common tasks, and to perform maintenance operations.
Events are created using the `CREATE EVENT` statement, and dropped using the `DROP EVENT` statement.
Example:
  
  ```sql
  CREATE EVENT emp_email_update
  ON SCHEDULE EVERY 1 DAY
  DO
  UPDATE emp
  SET email = CONCAT(first_name, '.', last_name, '@example.com');
  ```
  
### MYSQL Transactions
Transactions are used to ensure that a set of SQL queries are executed as a single unit. If any of the queries fail, all of the queries are rolled back, and the database is left in the same state as before the transaction was started.
Transactions are started using the `START TRANSACTION` statement, and committed using the `COMMIT` statement. They can also be rolled back using the `ROLLBACK` statement.
Example:
  
  ```sql
  START TRANSACTION;
  UPDATE emp SET first_name = 'John' WHERE id = 1;
  UPDATE emp SET first_name = 'Jane' WHERE id = 2;
  COMMIT;
  ```
### MYSQL Constraints
Constraints are used to specify rules for the data in a table. They are used to ensure the accuracy and consistency of the data in the database.
Constraints are created using the `ALTER TABLE` statement.
Example:
  
  ```sql
  ALTER TABLE emp
  ADD CONSTRAINT emp_email_unique UNIQUE (email);
  ```
### MYSQL Joins
Joins are used to combine rows from two or more tables, based on a related column between them.
There are four types of joins in MySQL: inner join, left join, right join, and full join.
Example:
  
  ```sql
  SELECT e.id, e.first_name, e.last_name, e.email, d.name
  FROM emp e
  INNER JOIN dept d ON e.dept_id = d.id;
  ```
### MYSQL Subqueries
Subqueries are used to return data from a query that is nested inside another query. They are used to return data from multiple tables, or to return data from a query that is more complex than a single SELECT statement.
Example:
  
  ```sql
  SELECT id, first_name, last_name, email
  FROM emp
  WHERE dept_id IN (
    SELECT id
    FROM dept
    WHERE name = 'Sales'
  );
  ```
### MYSQL Unions
Unions are used to combine the results of two or more SELECT statements into a single result set. The result set consists of the columns from all the SELECT statements, and the rows from all the SELECT statements.
Example:
  
  ```sql
  SELECT id, first_name, last_name, email
  FROM emp
  WHERE dept_id = 1
  UNION
  SELECT id, first_name, last_name, email
  FROM emp
  WHERE dept_id = 2;
  ```
### MYSQL Group By
The GROUP BY clause is used to group rows that have the same values into summary rows, like "find the number of customers in each country".
Example:
  
  ```sql
  SELECT dept_id, COUNT(*)
  FROM emp
  GROUP BY dept_id;
  ```
### MYSQL Having
The HAVING clause is used to filter groups of rows that have been aggregated by a GROUP BY clause.
Example:
  
  ```sql
  SELECT dept_id, COUNT(*)
  FROM emp
  GROUP BY dept_id
  HAVING COUNT(*) > 1;
  ``` 
### MYSQL Insert
The INSERT statement is used to insert new rows into a table.
Example:
  
  ```sql
  INSERT INTO emp (first_name, last_name, email, dept_id)
  VALUES ('John', 'Doe', 'john@gmail.com', 1);
  ```
### MYSQL Update
The UPDATE statement is used to modify the existing rows in a table.
Example:
  
  ```sql
  UPDATE emp
  SET first_name = 'John', last_name = 'Doe'
  WHERE id = 1;
  ```
### MYSQL Delete
The DELETE statement is used to delete existing rows in a table.
Example:
  
  ```sql
  DELETE FROM emp
  WHERE id = 1;
  ```

### MYSQL Select
The SELECT statement is used to select data from a database.
Example:
  
  ```sql
  SELECT id, first_name, last_name, email
  FROM emp;
  ```
### MYSQL Where
The WHERE clause is used to filter records.
Example:
  
  ```sql
  SELECT id, first_name, last_name, email
  FROM emp
  WHERE dept_id = 1;
  ```
### MYSQL Order By
The ORDER BY clause is used to sort the result-set in ascending or descending order.
Example:
  
  ```sql
  SELECT id, first_name, last_name, email
  FROM emp
  ORDER BY first_name ASC, last_name DESC;
  ```
### MYSQL Limit
The LIMIT clause is used to specify the maximum number of rows the result-set will have.
Example:
  
  ```sql
  SELECT id, first_name, last_name, email
  FROM emp
  LIMIT 5;
  ```
### MYSQL Like
The LIKE operator is used in a WHERE clause to search for a specified pattern in a column.
There are two wildcards often used in conjunction with the LIKE operator:





