# Database Commands

Create Database command

Create database database-Name 

ex : create database practice

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/39e106d7-8662-4c1f-acda-a64c695c682e)

Command to get list of database names created in SSMS

ex : SELECT name FROM sys. databases

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/61e6c172-bb3e-4d28-8976-357626b4e948)

Command to select a database in SSMS 

USE database-name

ex : USE practice

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/0ca6b4a4-fde4-4dc2-88b0-4452415d0052)

Command to drop a database

drop database database-name

ex : drop database practice1

before executing the command

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/1cd99861-455c-421e-b6bf-b051164a0baf)

After executing the command

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/9a2e491e-f29f-4f2f-9799-199d7d02a092)

# Table Commands

create table command

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/0a4768bb-3f15-49d6-96e0-df9a9c9e63ca)

ex: 
CREATE TABLE employee 
( 
    empid INT, 
    ename  VARCHAR(max), 
    salary DECIMAL(6, 2) 
) 

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/62c1051a-794c-4c5f-9162-ee3b45dc4cb9)

create table from the existing table command and copy no data 

select * into new-table-name from existing-table-name where id_column = 0

Ex: select * into employee_copy from employee where empid = 0

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/a01cbded-7b5f-433e-8cb8-ec0c70e6c74c)

create table from the existing table command and copy data 

select * into new-table-name from existing-table-name

Ex: select * into employee_copy from employee 

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/52078b5f-5137-4fe6-bb2e-70c9bb5be46c)


Command to fetch table schema info :

SELECT COLUMN_NAME, DATA_TYPE, IS_NULLABLE, COLUMN_DEFAULT FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = 'Employee'

![image](https://github.com/user-attachments/assets/183813d5-2a2c-4334-b45e-6067bf152348)

