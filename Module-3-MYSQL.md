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

### MYSQL Database

A database is a **structured collection** of data that is organized and stored in a specific format that allows for efficient retrieval and management of the data.

A MySQL database consists of one or more tables, each of which contains a set of related data organized into rows and columns. Each column in a table represents a specific data element, and each row represents a specific record or instance of that data element.

#### Create Database

Create database command is used to create a new database in MYSQL.

```sql
CREATE DATABASE <databasename>;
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