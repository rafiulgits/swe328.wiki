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
