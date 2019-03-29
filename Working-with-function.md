### Default Table

| salary | uid |
| --- | --- |
| 900 | 1 |
| 1000 | 2 |
| 1100 | 3 |

***

### void function with int parameter in SQL language

```sql
CREATE OR REPLACE FUNCTION renew(_tk int)
RETURNS VOID
LANGUAGE SQL AS
$$

	UPDATE profile SET salary=1000 WHERE salary>_tk;

$$;
```

```sql
SELECT renew(1000);
```

***

### int return type function with int parameter

```SQl
CREATE OR REPLACE FUNCTION renew(_tk int)
RETURNS INT
LANGUAGE plpgsql AS
$$
DECLARE 
	_temp INT := 123;
BEGIN
	
	UPDATE profile SET salary=1000 WHERE salary>_tk;
	
	RETURN _temp;
	
END;
$$;
```

```sql
SELECT renew(1000);
```

***

### int return type function with no parameter. IF condition applied.

```sql
CREATE OR REPLACE FUNCTION grade()
RETURNS INT
LANGUAGE plpgsql AS
$$
DECLARE
	_temp INT;
	_grade INT;
BEGIN
	
	SELECT AVG(salary) INTO _temp FROM profile;
	
	IF _temp <=900 THEN
		_grade := 1;
	
	ELSIF _temp >900 AND _temp <=1000 THEN
		_grade := 2;
	
	ELSE
		_grade := 3;
		
	END IF;
	
	RETURN _grade;
	
END;
$$;
```

```sql
SELECT grade();
```

***

### text return type function with no parameter. CASE condition applied.

```sql 
CREATE OR REPLACE FUNCTION grade()
RETURNS TEXT
LANGUAGE plpgsql AS
$$
DECLARE
	_temp INT;
BEGIN
	
	SELECT AVG(salary) INTO _temp FROM profile;
	
	CASE _temp
		WHEN 1000 THEN 
			RETURN 'One';
		WHEN 1100 THEN
			RETURN 'Two';
		ELSE
			RETURN 'Three';
	END CASE;
	
END;
$$;
```

```sql
SELECT grade();
```

***

### int return type function with no parameter. WHILE loop applied.
```sql
CREATE OR REPLACE FUNCTION grade()
RETURNS INT
LANGUAGE plpgsql AS
$$
DECLARE
	_counter INT := 0;
	_range INT := 10;
BEGIN
	
	WHILE _counter < _range LOOP
		_counter := _counter + 1;
	END LOOP;
	
	RETURN _counter;
	
END;
$$;
```

```sql
SELECT grade();
```

***

### int return type function with no parameter. FOR loop applied with LOG message.

```sql
CREATE OR REPLACE FUNCTION grade()
RETURNS INT
LANGUAGE plpgsql AS
$$
DECLARE
	_counter INT := 0;
	_range INT := 10;
BEGIN
	
	FOR _counter IN 5.._range BY 2 LOOP
		_counter := _counter + 1;
		RAISE NOTICE 'Counter %', _counter;
	END LOOP;
	
	RETURN _counter;
	
END;
$$;
```

```sql 
SELECT grade();
```

***

