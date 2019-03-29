### SQL constraints are used to maintain the integrity of data in database table. There are two types of constraints.

* #### Column level

  used to provide the rules for data in column.

* #### Table level

  used to provide the rules for data in table.

***

#### Column level constraints

* NOT NULL or NULL

```sql
first_name varchar(20) NOT NULL,
address varchar(30) NULL,
```

* UNIQUE 

```sql
phone varchar(12) NOT NULL UNIQUE,
```

* CHECK

```sql
age INT CHECK (age >= 18),
```

* PRIMARY KEY

```sql
uid int NOT NULL UNIQUE,
PRIMARY KEY(uid),
```

* FOREIGN KEY

```sql
trip_id varchar(6) NOT NULL,
FOREIGN KEY(trip_id) REFERENCES trip(id),
```

***

#### Table level constraints 

Table level constraints also include `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `CHECK`. Because those keywords also define a table rules.

* INDEX

Indexing is used for serialize the data in a table to optimize searching performance.

```sql
CREATE INDEX account_index ON account(uid, phone);
```

***

