# Stored procedures
	Query => parsing (syntax) => optimize(metadata) => query tree(where to get data and indexes to use) => execution plan
* Stored proc first call goes through all the steps, but once its executed, it's cached up to query tree step = faster execution
* Cannot be called from anywhere in the query, unlick functions
	* Can call a stored proc inside another one
* Black box in debugging
* Executes DML
* Returns a result set
## Code
### Syntax and calling
``` SQL
CREATE PROC InsertSt @id INT, @name VARCHAR(20)
AS
	INSERT INTO STUDENT
	VALUES(@id, @name)
	
-- calling
InsertSt params
EXECUTE InsertSt params
EXEC InsertSt params
InsertSt 1, 'name' -- order is important
InsertSt @name = 'name', @id = 1 -- order not important

ALTER PROC ..
DROP PROC InsertSt

ALTER SCHEMA HR TRANSFER InsertSt

-- giving default values
CREATE PROC InsertSt @id INT = 10, @name VARCHAR(20) = 'name'
AS
	INSERT INTO STUDENT
	VALUES(@id, @name)
	
-- rules about prog functions default params applies here
```

### Return values
* Return is optional
* Can only return int data type
* Can return ONE value only
``` SQL
-- Return value
CREATE PROC InsertSt @id INT = 10, @name VARCHAR(20) = 'name'
AS
	INSERT INTO STUDENT
	VALUES(@id, @name)
InsertSt params -- output value immediatly

-- insert based on execute = insert based on insert but for stored proc
DECLARE @t Table(x INT, y, VARCHAR(20))
	INSERT INTO @t
	EXECUTE InsertSt
	
-- explicit return (optional)
CREATE PROC getData @id INT
AS
	DECLARE @age INT
		SELECT @age = st_age FROM Student
		WHERE st_id = @id
	RETURN @age

DECLARE @x INT
	EXECUTE @x = getData 5
```

### Output params
* Output params are usually used to return query behavior not query output
	* Like retuning -1 if delete is not sucessfull
``` SQL
-- output param
CREATE PROC getData @id INT, @age INT OUTPUT
AS
		SELECT @age = st_age FROM Student
		WHERE st_id = @id
		
DECLARE @x INT
	EXECUTE geData 3, OUTPUT @x
	
-- INPUT OUTPUT PARAM
CREATE PROC getData @age INT OUTPUT
WITH ENCRYPTION --optional to encrypt code
AS
		SELECT @age = st_age FROM Student
		WHERE st_id = @age
		
DECLARE @x INT
	EXECUTE getData @x, OUTPUT @x
```

### Dynamic queries
``` SQL
-- DYNAMIC QUERY
CREATE PROC getValues @col VARCHAR(20), @t VARCHAR(20)
AS
	EXECUTE('SELECT ' + @col + ' FROM ' + @t)

getValues 'crs_duration', 'course'
```

![[Pasted image 20261124125907.png]]
## Usages
1. Hiding business logic
2. Creating custom constraints (business constraints)
3. Writing dynamic queries using `EXECUTE`
	* Doesn't work in function
4. Prevent SQL injection (self study)
5. Hides tables metadata and the query executed






## Types of SP
1. User defined SP
2. Built-in SP
	![[Pasted image 20261124132935.png]]
3. Triggers

# Triggers
* Special type of stored proc listening to action on specific tables
	* Automatic firing according to action
* Cannot call it
* Cannot take params
* Implicit code
* There are
	* Server triggers
	* Table triggers
	* Database triggers
* Trigger inherits it's parent table schema
## Code
``` SQL
CREATE TRIGGER tr_2
ON Student
FOR UPDATE
AS
	SELECT GETDATE(), SUSER_NAME(), DB_NAME(), HOST_NAME()

-- blocking a specific action
CREATE TRIGGER tr_3
ON Student
INSTEAD OF DELETE
AS
	Select 'Not allowed'

-- for multiple actions
CREATE TRIGGER tr_4
ON Department
INSTEAD OF INSERT, UPDATE, DELETE
AS
	SELECT 'Not allowed for user ' + SUSER_NAME()
	
-- disable trigger without deleting it
ALTER TABLE Department DISABLE TRIGGER tr_4
ALTER TABLE Department ENABLE TRIGGER tr_4

CREATE TRIGGER tr_5
ON Course
AFTER UPDATE
AS
	IF UPDATE(crs_name)
		SELECT 'data is updated'
		
UPDATE Course SET Crs_name = 'html'
WHERE Crs_Id = 200
-- Trigger is fired and outs data is updated

UPDATE Course SET Crs_Duration = 100
WHERE Crs_Id = 200
-- trigger is fired but condition not met, no out

```

### Inserted, Deleted
* Tables created automatically in any database
* Cannot access them directly using DQL
* Tables created in runtime at every trigger execution, and removed in runtime
* IF
	1. Trigger on create
		* inserted is populated, deleted is empty
	2. Trigger on update 
		* inserted is populated with data after update
		* deleted is populated with data before update
	3. Trigger on delete
		* deleted is populated, inserted is empty
``` SQL
-- inserted
CREATE TRIGGER t_10
ON Course
AFTER UPDATE
AS
	SELECT * FROM INSERTED
	SELECT * FROM DELETED

UPDATE Course
SET Crs_name = 'sw'

CREATE TRIGGER t_11
ON Course
INSTEAD OF DELETE
AS
	SELECT 'No allowed to delete ' + (SELECT crs_name FROM deleted)

DELETE FROM Course WHERE Crs_id = 1000

CREATE TRIGGER t_12
ON Student
INSTEAD OF INSERT
	IF(DATENAME(weekday, GETDATE()) == 'Friday')
		SELECT 'No allowed'
	ELSE
		INSERT INTO Student
			SELECT * FROM inserted
```

#### Manual replacement for inserted/deleted
* Security and auditing reasons
``` SQL
CREATE TABLE history_Audit (
	_user VARCHAR(100),
	_date
)
```


1:33 important

# Batch / Script / Transaction
## Batch
* Set of independent queries
* Cannot execute more than one DDL query in the same patch

## Script
* Set of batches separated by `GO`

## Transactions
* Set of dependent queries, running together as a single unit of work
* If one query fails, the whole patch fails and is rolled back
* Transaction should be ACID (self study)

> [!NOTE]
> * Truncate is logged ONLY if written in an explicit transaction

![[Pasted image 20261124145407.png]]

# Types of backups
## Full backup
* Full backup of everything in database

## Differential backup
* Backup of difference between now and the last full backup

## Transaction log backup
* Very short duration intervals
* Backup transactions in log file
* 