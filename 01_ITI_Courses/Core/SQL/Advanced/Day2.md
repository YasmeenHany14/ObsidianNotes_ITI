## Variables
![[Pasted image 20261122124044.png]]
### Local variables
* Cannot assign values using = operator, use set or select only

``` sql
-- declaration
DECLARE @x int

--- how to assign value
--1
SELECT @x = 7 // set
--2
SELECT @x = age FROM student WHERE id = 4
--3
UPDATE student
	SET name = 'ahmed', @x = age
WHERE id = 1
--4
SET @x = 10
```


## Global variable
* Cant declare
* Cant assign
* Used to store system variables for display only
* Value changes automatically with queries that's why it is not constant
* Starts with `@@`
``` SQL
-- declaration
DECLARE @@servername varchar(20) -- NOOOO
SET @sernvername = 'ITI' -- NO
SET @name = @@servername -- works, we can hold global var value in a local value
```

#### Global variables
``` SQL
@@servername -- default or named instance

@@version    -- version/edition

@@rowcount   -- holds how many rows the last executed statement affected
	-- always affected by every statement thats executed even select statement
	
@@error -- 0 or number, 0 = no errors, number = the error code that's returned with the query

@@identit -- null or number, null => last query ran is insert on table with no identity
	-- number is the identity value of the last insert statement that ran on a table with identity
	
```


## Control of flow statements
* if, begin end, if exists, if not exists, while, continue break, case iif, choose, waitfor

``` SQL
```


## Functions
* All functions should return a value
* Execute and DML queries are not allowed in functions
### User Defined Functions
#### Scaler function 
* Return 1 value
#### Inline table valued function
* Return table
* Contains only select statements
* Can call anywhere in code (2:26)
#### Multi_Statment valued function
* Return table
* Contains select + declare/if/while/..
* Insert based on select
### Built-in Functions
* ![[Pasted image 20261122142754.png|251]]

