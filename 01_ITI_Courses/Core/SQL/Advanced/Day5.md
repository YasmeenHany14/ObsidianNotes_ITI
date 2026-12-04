# Cursor
* A pointer to make a for loop on a select statement
* Close saves pointer location
	* We close the pointer when we wanna pause looping, but can come back again
	* Open cursor again to continue looping
	* If we wont loop again we deallocate the cursor
![[Pasted image 20261125120931.png]]

## Code
``` SQL
DECLARE c1 CURSOR
FOR SELECT st_id, st_fname
FROM Student
WHERE st_address = 'cairo'
-- FOR READ if not specified, cursor can modify data

DECALRE @id INT, @name VARCHAR(20)
OPEN c1
FETCH c1 INTO @id, @name -- counter++
WHILE @@FETCH_STATUS = 0
	BEGIN
		SELECT @id, @name
		FETCH c1 INTO @id, @name -- counter++
	END
CLOSE c1
DEALLOCATE c1

-- FOR READ ONLY
DECLARE CURSOR c2
FOR SELECT DISTINCT st_fname FROM Student WHERE st_fname
FOR READ ONLY

DECLARE @name VARCHAR(20), @all_names VARCHAR(200) = ''
OPEN c2
FETCH c2 INTO @name
WHILE @@FETCH_STATUS = 0
	BEGIN
		SET @all_names = CONCAT(@all_names, ', ', @name)
		FETCH c2 INTO @name
	END
CLOSE c2
DEALLOCATE c2

SELECT @all_names

-- FOR UPDATE
DECLARE CURSOR c3
FOR SELECT salary FROM instructor
FOR UPDATE

DECLARE @sal INT
OPEN c3
FETCH c3 INTO @sal
WHILE @@FETCH_STATUS = 0
	BEGIN
		IF @sal >= 5000
			UPDATE Instructor
			SET Salary = @sal * 1.2
			WHERE CURRENT OF c3
		ELSE IF @sal < 5000
			UPDATE Instructor
			SET Salary = @sal *1.1
			WHERE CURRENT OF C3
		ELSE
			DELETE FROM Instructor
			WHERE CURRENT OF C3
		FETCH c3 INTO @sal
	END
CLOSE c3
DEALLOCATE c3

-- Another example
DECLARE CURSOR c4
FOR SELECT st_fname, LEAD(st_fname OVER(ORDER BY st_id)
FROM Student
FOR READ ONLY

DECLARE @name1 VARCHAR(20), @name2 VARCHAR(20), @Counter INT
OPEN c4
FETCH c4 INTO @name1, @name2

WHILE @@FETCH_STATUS = 0
	BEGIN
		IF @name1 = 'Ahmed' AND @name2 = 'Amr'
			SET @Counter+=1
		FETCH c4 INTO @name1, @name2
	END
CLOSE c4
DEALLOCATE c4
```

# SQLCLR
* Structured query language + Common language runtime (VS runtime engine)
* Code is NEVER translated to SQL on execution, rather it actually runs on the .net runtime environment / CLR
* Should be enables in configurations => disabled by default
* 
* ![[Pasted image 20261125124118.png|412]]
* ![[Pasted image 20261125124127.png]]
* ![[Pasted image 20261125124229.png]]

# Sequence
* Global across all tables


# DB Snapshot
* Read only image of DB
* Creates pointer to data on hard disk
* Cannot create snapshot for another server
* Cannot create snapshot if part of the data is corrupted,

``` SQL
CREATE DATABASE ITISnap
ON (
	name = 'ITI',
	filename = 's:\snapshots\snap1.ss'
)
AS SNAPSHOT OF ITI

RESTORE DATABASE ITI
FROM DATABASE_SNAPSHOT = 'ITISnap'
```


# High Availability
* Cloning database across multiple servers to ensure high availability
* Ways offered by Microsoft:
	1. Failover Clustering
	2. Peer to Peer Replication
	3. Always On
	4. DB Mirroring
	5. Ship Transaction Log

## Ship transaction log
* One to many approach => One primary server and many secondary servers
* Jobs doing
	* Backup job => Primary server backup into shared folder that all secondary servers can read
	* Copy job => Secondary servers copy from the shared folder into local folder
	* Restore job => Secondary server reads backup from local folder and restores it
* Restore types:
	* Restore with recovery
	* Restore with standby
	* Restore with non recovery
* This model secondary server restore types are either standby/non recovery, and the primary server is recovery type
* Reads/Writes are done on primary server ONLY, secondary exists to maintain high availability only
