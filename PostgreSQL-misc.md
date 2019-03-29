### UUID
Check all available extensions for PostgreSQL in your system 

```sql
SELECT * FROM pg_available_extensions;
```

Install UUID generator extension if it is available for current PostgreSQL

```sql
CREATE EXTENSION IF NOT EXISTS 'uuid_ossp';
```

Verify by checking installed extensions

```sql
SELECT * FROM pg_extension;
```

To generate UUID4 use the function

```sql
uuid_generate_v4()
```

***

### LOG Notice

```sql
RAISE NOTICE 'Here your counter %', _counter;
```
***

