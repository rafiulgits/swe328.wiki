###  [Cluster and Non Cluster indexing](<https://stackoverflow.com/questions/1251636/what-do-clustered-and-non-clustered-index-actually-mean>)

***

## Cluster Indexing

A cluster index means telling the database to store the close values actually close to one another on the disk. They can uniquely identify the rows in the SQL table. Every table can have exactly one one clustered index. A cluster index can covers more than one column. By default, a column with a primary key already has a clustered index.

![dictionary](<http://irelandtodaynews.com/wp-content/uploads/2016/09/dictionary-390055_640.jpg>)

### A dictionary itself a table with clustered index. Because all the data physically stored in alphabetical order.

***

## Non Cluster Indexing

Non clustered indexing are like simple indexing of a book. They are just used for fast retrieval of data. Not sure to have unique data.  A non clustered index contains the non clustered index keys and each keys contains the data location pointer. Just a book content index contains the key of a topic or chapter and the page location of that.

![book content index](<https://www.pdfindexgenerator.com/wp-content/uploads/2016/10/toc_sample.jpg>)

### A book content table just remember the content name and its page location.  It is not sure that the data is unique. Because same paragraph or text line or word can be placed many times.

***

### PostgreSQL Indexing

PostgreSQL automatically create indexes for `PRIMARY KEY`  and every `UNIQUE` constraints of a table. Login to a database in PostgreSQL terminal and type  `\d table_name`. All stored indexes will be visualized. If there exist the a clustered index that will also be identified.

#### Creating a table

```sql
CREATE TABLE IF NOT EXISTS profile(
	uid serial NOT NULL UNIQUE PRIMARY KEY,
	username varchar(30) NOT NULL UNIQUE,
	phone varchar(11) NOT NULL UNIQUE,
	age smallint CHECK(age>12),
	address text NULL
);
```

#### 3 index will be created automatically. All these indexes are non clustered 

```
"profile_pkey" PRIMARY KEY, btree (uid)
"profile_phone_key" UNIQUE CONSTRAINT, btree (phone)
"profile_username_key" UNIQUE CONSTRAINT, btree (username)
```

#### Create our own index with uid and username

```sql
CREATE INDEX profile_index ON profile(uid, username);
```

> This is actually a non cluster index. Now make it to the cluster index

#### Making a non cluster index to a cluster one

```sql
ALTER TABLE profile CLUSTER ON profile_index;
```

> check the table `\d profile`. it will show like this
>
> ```
>                                      Table "public.profile"
>   Column  |         Type          | Collation | Nullable |               Default
> ----------+-----------------------+-----------+----------+--------------------------------------
>  uid      | integer               |           | not null | nextval('profile_uid_seq'::regclass)
>  username | character varying(30) |           | not null |
>  phone    | character varying(11) |           | not null |
>  age      | smallint              |           |          |
>  address  | text                  |           |          |
> Indexes:
>     "profile_pkey" PRIMARY KEY, btree (uid)
>     "profile_phone_key" UNIQUE CONSTRAINT, btree (phone)
>     "profile_username_key" UNIQUE CONSTRAINT, btree (username)
>     "profile_index" btree (uid, username) CLUSTER
> Check constraints:
>     "profile_age_check" CHECK (age > 12)
> ```
>
> See, profile_index now CLUSTER

#### Now, re-cluster the table so that the table can follow the cluster index role

```sql
CLUSTER profile;
```

***

