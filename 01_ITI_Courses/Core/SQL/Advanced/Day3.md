# Indexes
* A table scan is done without an index
* A way to decrease data retrieval time consumption
* There are two types of indexes
* Each index at the leaf nodes are the actual data (see image below for more info)
* Unique constraint => Non clustered index
* Primary key constraint => clustered index
#### Clustered index
* Only one clustered index can exist for table
* Location is stored in index rows, which is key=>page, value=>pk
* Defines the physical order of rows of table, by rearranging the actual data rows to match index order
* It is created only when both the following conditions are satisfied:
	- The data can be stored in a sequential or sorted manner.
	- The column used as the key must contain unique values.
- Indexes are represented in a tree data structure, like B+ tree
	* 3 is always a 3 level tree
		* First level is root containing each first id of each child in order
		* second level contains children ids partitioned and sorted by the id into root children, can be 2 or more
		* Third level are actual data partitioned into pages
#### Non clustered index
* Storing row locators (basically pointers to actual rows) separately from the actual table
* Contains a copy of the indexed column(s) and a pointer to the actual data row.
* Can create more than one but at the risk of increasing storage consumption
* Indexes here are still represented in a tree data structure, the same as clustered but the third level contains row locators(pointer to target) instead of the actual target data or it's id

![[Pasted image 20260913141312.png]]
![[Pasted image 20261123121353.png|274]]


## Execution plan terms
* Table scan => scan the whole table
* Clustered index seek => use clustered index to scan

# Group by extensions
[When to use GROUPING SETS, CUBE and ROLLUP](https://stackoverflow.com/questions/25274879/when-to-use-grouping-sets-cube-and-rollup)

[Microsoft learn: Using GROUP BY with ROLLUP, CUBE, and GROUPING SETS](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2008-r2/bb522495(v=sql.105))
## Grouping
* GROUPING is used to distinguish the null values that are returned by ROLLUP, CUBE or GROUPING SETS from standard null values.
* The NULL returned as the result of a ROLLUP, CUBE or GROUPING SETS operation is a special use of NULL. This acts as a column placeholder in the result set and means all.
> [!NOTE]
> Example on how to use it is included in roll up code examples

## Rollup
* Written in group by clause
- Adds additional rows, performing the aggregate not just in each group but at higher levels too, ending with the whole set (grand total)
	- With 1 col: normal groups + 1 grand total row
	- With 2 or more cols: works hierarchically, right to left
	    - `rollup(a, b)` gives groups of `(a, b)`, then group `(a)` subtotals, then `()` grand total
	    - Order of cols matters, `rollup(a, b)` != `rollup(b, a)`
* To get every possible combo, we use `CUBE`
	- `cube(a, b)` gives `(a, b)`, `(a)`, `(b)` and `()`
	- The extra one vs rollup is `(b)`, subtotal per b across all a
	- Order of cols doesn't matter in cube
		* Generates each possible group by combination for passed cols and executes them
* Results obtained with SQL ROLLUP are unsorted
* Subtotal rows show `NULL` in the rolled up col
	- Use `GROUPING(col)` to tell them apart from real NULLs (returns 1 if col is rolled up in that row) or put a specific string if it's rolled up

``` SQL
select salesmanname, sum(quantity)
from
group by salesmanname
union all
select 'total vals', sum(quantity)
from 

-- same as saying
select salesmanname, sum(quantity)
from
group by rollup(salesmanname)

-- detail rows + subtotal per salesman + grand total
select salesmanname, sum(quantity)
from
group by rollup(salesmanname, product_id)

-- detail rows + subtotal per salesman + subtotal per product + grand total
select salesmanname, sum(quantity)
from
group by cube(salesmanname, product_id)

--how to use grouping example
select 
	case when grouping(salesmanname) = 1 
		then 'ALL SALESMEN' 
		else salesmanname end as salesmanname,
    case when grouping(product_id) = 1 
	    then 'ALL PRODUCTS' 
	    else cast(product_id as varchar) end as product,
    sum(quantity) as total_qty
from sales
group by rollup(salesmanname, product_id)
```

## Grouping sets
* Defines multiple grouping sets in the same query, unioned together (`union all`)
* Can take two or more grouping sets
* Rollup and cube are just shortcuts for common grouping sets patterns
	- `rollup(a, b)` = `grouping sets((a, b), (a), ())`
	- `cube(a, b)` = `grouping sets((a, b), (a), (b), ())`
[# SQL Server GROUPING SETS](https://www.sqlservertutorial.net/sql-server-basics/sql-server-grouping-sets/)
``` SQL
-- syntax
SELECT column1, column2, aggregate_function (column3)
FROM table_name
GROUP BY GROUPING SETS ( (column1, column2), (column1), (column2), () );

select product_id, salesmanname, sum(quantity)
from sales
group by grouping sets(salesmanname, product_id)


-- (a, b) as one set groups by the combo, not each col separately
select salesmanname, product_id, sum(quantity)
from sales
group by grouping sets((salesmanname, product_id), salesmanname)
```

# Pivot and Unpivot
## Pivot
* Transforms data into a wide format (along the x axis)
* Group by with two cols + rotational (x, y, z)
* Pivot is the same as group by and used with aggregate function as the z axis
* Viewing query output as a matrix, specify x axis, y axis, and cell value which here in this example will be the sum output

https://www.sqlservertutorial.net/sql-server-basics/sql-server-pivot/
``` SQL
select product_id, salesmanname, sum(quantity)
from sales
group by salesmanname, product_id

```

## Unpivot
* Transforms data into a long format (along the y axis)
* https://www.geeksforgeeks.org/sql-server/unpivot-in-sql-server/
# System databases
* `master`
	* All server configuration
	* Metadata about server, without it server won't function
* `model`
	* Template database that any newly created database starts with image of
	* Contains built in functions and stuff
* `msdb`
	* Management studio database
	* Responsible for managing jobs, backups, and any admin task and regular jobs
* `tempdb`
	* Server uses it
		* For example saving inner query output until outer query execution (runtime queries) 
	* Developer uses it
		* Create objects that are created and disposed of in runtime
		* Local tables

# Types of tables
## Physical table
* Table created in hard disk
``` SQL
create table exam (
	eid int ,
	edesc varchar(20),
	edate date
)
insert into exam
values(1,'C#','1/1/2027')

select * from exam

drop table exam
```

# Table variable
* Variable holding a table in memory
* Scoped in code/batch it belongs to
``` SQL
declare @exam table (
	eid int ,
	edesc varchar(20),
	edate date
)

insert into @exam
values(1,'C#','1/1/2027')

select * from @exam
```

## Local table
* Session based table
* Created in the `tempdb` with an `ID` to differentiate between tables of the same name but different connections
* Unique per connection and session, can duplicate across different ones
* Only visible in the scope it was created in
``` SQL
	  CREATE TABLE #exam (
		  id INT,
		  grade VARCHAR(20)
	  )
	  INSERT INTO #exam
		Values(1, '');
```

# Global table
* Shared table
* Starts with `##` and stored in `tempdb`
* Shared between connections that exists while table is alive
* Dropped automatically when the creating session ends and no other session is still referencing it
* Created with only name no `ID`
```SQL
CREATE TABLE ##exam (
    id INT,
    grade VARCHAR(20)
)

-- usable from any other connection
select * from ##exam

-- manual cleanup
drop table ##exam
```

# Views
* ![[Pasted image 20261123140519.png]]
* We can insert data into views under conditions
	* View should not have null values
	* Select should not have distinct keyword
	* The view should be created from a single table. If the view is created using multiple tables
		* Insert/Update statements should only affect one table
			* Other cols should
				1. Allow null
				2. Identity
				3. Computed
				4. Has default value
			* This is needed to make it possible for update statement to update only one table of the two
		* Cannot delete from the view
* To put some constraints on the data thats allowed to be inserted in the view, we use the `WITH CHECK OPTION` which checks if data inserted/updated/deleted adhere to the `WHERE` condition
* ![[Pasted image 20261123143423.png|360]]


https://learn.microsoft.com/en-us/sql/relational-databases/views/views?view=sql-server-ver17
## Standard view
* Virtual, view query runs every time it's called
	* Can be slow for complex foins and aggregations
* Copy of original data

## Partitioned view
* Does not store a separate copy of the combined data itself; combines horizontally partitioned member tables (often via `UNION ALL`) across one database instance (local) or multiple servers (distributed).

## Indexed view / Materialized view
* Data stored physically on disk or as an indexed object
* Data updates on demand, as query is not executed automatically each time the view is used
* Fast reads because expensive calculations are precomputed
* Writes add storage and performance overhead

## Encrypted views
* 

# Merge statement
* `;` is mandatory at the end of the statement
* Used when needs to do different actions based on whether data exists in the two tables or not 
* Merge can be used with:
	* 2 tables
	* 1 table and 1 subquery output
	* Adding condition when if matched or not matched
* First table is target table, and the other is source table
![[Pasted image 20261123144441.png|416]]
![[Pasted image 20261123145129.png|420]]
