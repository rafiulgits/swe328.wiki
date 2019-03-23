### SQL language:
 * This is a pure SQL only
 * SQL language executes an arbitrary list of SQL statement and returning the result of the last query in the list.
 * SQL provides a very simple scalar query and it is not supported any query cache or query plan mechanism.
 * It is portable and easy to learn.
 * Can't use any transaction command `COMMIT` `ROLLBACK`.
 * It doesn't support local variables, loops, conditions.
 * Can't use any prepared statements in SQL function.

> SQL language function
```sql
CREATE OR REPLACE FUNCTION update_account()
RETURNS VOID
AS $$
	update account set name='Rafiul Islam' where name='Admin';
$$
LANGUAGE SQL;
```
> execute the function
```sql
select update_account();
```
***
### PL/pgSQL language:
 * PL/pgSQL is a procedural language, we can execute a block of statement inside the database server.
   > A block: 
   ```plpgsql
   BEGIN
      statements
      ...
   END;
   ```
 * Features: dynamic queries, local variable, loops, conditions, transaction commands and many more.
 * All query plans can be cached and we can use as a prepared statement.
    > PL/pgSQL language function
    ```plpgsql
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
 