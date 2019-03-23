### Store Procedure:
A subroutine available to applications that access a relational database management system.

##### `How to work`
> account table

| phone char(12) | name char(30) | address char(30) |
| --- | --- | --- |
01XXXXXXXXXX | 'Rafiul Islam' | 'Sylhet' |

> SQL command for create procedure
```sql
CREATE OR REPLACE PROCEDURE addAccount(username varchar(30), phone varchar(30), address varchar(30))
LANGUAGE SQL
AS $$
    INSERT INTO account values(phone, username, address);
$$ 
```
> executing a stored procedure
```sql
CALL addAccount('Partha', '01XXXXXXXXXX', 'Sylhet');
```

##### Benefits of Store Procedure:
 * `Network Traffic`: Work directly within the database =.
 * `Encapsulation`: Storing business logic as an API in the database.
 * `Security`: Access rights can be granted to functions/procedures.
 * `Injection Attack`: Can offer protection.

***
### User Defined Function:
A user defined function provides a mechanism for extending the functionality of the database server by adding function.

##### `How to work`:
> SQL command for creating a user defined function
```sql
CREATE OR REPLACE FUNCTION total()
RETURNS SETOF account

AS $$
BEGIN
	RETURN QUERY select * from account;
END;
$$ LANGUAGE plpgsql;
```
> calling the function
```sql
SELECT * FROM total();
```


***
#### `Difference between Store Procedure and User Defined Function`


| Storage Procedure (SP) | User Defined Function (UDF) |
--- | --- |
 SP doesn't return any values | Return scalar or result set.
Transaction can use in SP | Transaction can't use in UDF
SP have input/output parameter | UDF only have input parameter
Function can call from SP | SP can't call from UDF
Can only be used by `CALL` | UDF can use in `WHERE` `SELECT` `HAVING` or any `DML`
try-catch block can use in SP | Can't use try-catch block in UDF
