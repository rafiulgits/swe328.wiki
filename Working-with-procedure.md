### Default Table

| salary | uid |
| --- | --- |
| 900 | 1 |
| 1000 | 2 |
| 1100 | 3 |

***

### Load variable from a function call and update a table

```sql
CREATE OR REPLACE PROCEDURE update_salary()
LANGUAGE plpgsql AS
$$
DECLARE
	_temp INT := 100; 
BEGIN
	SELECT grade() INTO _temp;
	UPDATE profile SET salary = salary + (_temp*10);
	RAISE NOTICE 'salary updated %', _temp;
END;
$$
```

```sql
CALL update_salary();
```

***

