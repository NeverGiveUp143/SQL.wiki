# What is SQL?
SQL is a Structured query language,(RDMS) use SQL as their standard database language. SQL is the quality language for handling Relational Databases. SQL used to insert, search, update and delete database records. SQL can do many other operations like optimizing and maintenance of databases.

# Categories of SQL
SQL functions fit into five broad categories:

1. Data definition language (DDL) deals with database schemas and descriptions. It includes different commands like create, alter, drop, truncate, comment, rename, etc.
2. Data Manipulation Language (DML) deals with data manipulation. It includes different commands like select, insert, update, delete, merge, etc.
3. Data Control Language (DCL) deals with the rights and permissions of the database system. It includes commands like grant and revoke.
4.TCL (3 commands- commit, rollback, savepoint) stands for Transaction Control Languages. These commands are used for maintaining consistency of the database and for the management of transactions made by the DML commands.
5.DCL (2 commands- Grant, Revoke)stands for Data Control Language in Structured Query Language (SQL).DCL command is a statement that is used to perform the work related to the rights, permissions, and other control of the database system.

# What are Data-Types in SQL Server?
In SQL Server Data Types are the attribute that specifies what types of data entered by the user such as integer, character, decimal, date time, etc. In SQL Server Database, each column of a table, all the local variables, and parameters must have a data type. The SQL Server supports the following data types

1. Integer data types
2. Decimal data types
3. Money / currency data types
4. Date and Time data types
5. Character data types
6. Binary data types
7. Special data types

### Integer Data Types in SQL Server:
![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/a27a09c6-dc61-4583-a3e0-3f7917246dc7)

### Decimal Data Types in SQL Server:
These data types are allowed decimal point values only. The Decimal Data Type contains two types those are.
1. Decimal (P, S)
2. Numeric (P, S)
But both are the same. Here P represents precision and S represents Scale and the default value of the Decimal data type is Decimal (18, 0) and also for Numeric (18, 0).

### Precision (P):
The Precision is nothing but the maximum number of digits that we can store both to the left side and right side of the decimal point. Precision should have a value from 1 to 38. That is the minimum value is 1 and the maximum value is 38. The default value of precision is 18.

Example: 285.21 here the precision is 5

### Scale (S):
The scale is nothing but it just indicates the maximum number of decimal digits that we can store to the right of the decimal point. The scale must have a value from 0 through p (i.e. precision). We can specify the scale only if the precision is specified. The default scale is 0.

Example: 786.321 Here the scale is 3 as we have three digits that are present at the right side of the decimal point.

### Price Decimal(6,2) 
Here the Precision is 6 so we can store a maximum of 6 digits. The scale is 2 so we can store a maximum of 2 digits at the right side of the decimal points. Please have a look at the below table where you will see which values are accepted and which are rejected.

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/ac468160-0608-4e00-926d-0ce312dc2988)

### Decimal Data Type Size in SQL Server:

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/ad5f7a93-6a28-49ef-b1a5-d880088420e9)

Common Error : 
link : https://github.com/NeverGiveUp143/SQL/wiki/Error-Page

