# Solutions and Errors

### ERROR : **Arithmetic overflow error converting numeric to data type numeric.**

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/076925d1-9b69-4f4c-9250-64af73776665)

**Scenario 1**

**Error Cause**:

this type of error occurred for me as I am trying to insert the value to the table 'employee' with the below query

SQL Query : insert into employee values (2, 'Ashura', 30000000000000)

and below is the table schema

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/a44187cf-a44e-4838-9793-ea6f3603c15c)

as I exceeded the Precision to insert the value for salary column 

**Solution**

1.if you entered wrong data for the salary column you can update the SQL query based on Precision

Updated SQL Query : insert into employee values (2, 'Ashura', 30000000).

2.you can use alter command in SQL to increase the precision for the salary column.

Alter SQL Query : ALTER TABLE employee ALTER COLUMN salary decimal(16,2)

schema after alter command

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/c2aac0ac-8968-4fa7-95f4-27c846b1af27)

now the run query insert into employee values (2, 'Ashura', 30000000000000) and query executes successfully.

this error also occurs when you try to alter the column size with the below command

Alter SQL Query : ALTER TABLE employee ALTER COLUMN salary decimal(10,2)

**Scenario 2**

**Error Cause** :
Here you can see we have values that exceeds the precision defined in the above alter command

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/650836ae-1500-4538-bc14-1004e2624f0f)

**Solution** :

1.you can use UPDATE statement in SQL query to update the column values 

update SQL query : UPDATE employee SET salary = 30000 WHERE empid in (2,3);

2.you can delete the two rows with DELETE statement

delete SQL query : DELETE FROM employee WHERE empid in (2,3)

now you can run the alter command to resize the salary column and it updates successfully

![image](https://github.com/NeverGiveUp143/SQL/assets/112794374/f9f90b85-e3cc-402c-9fcb-0e5b45cb09d1))
