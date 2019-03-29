### Create 2 relational table

```sql
CREATE TABLE IF NOT EXISTS profile(
	uid serial NOT NULL UNIQUE PRIMARY KEY,
	username varchar(30) NOT NULL UNIQUE,
	phone varchar(11) NOT NULL UNIQUE,
	age smallint CHECK(age>12),
	address text NULL
);
```

```sql
CREATE TABLE IF NOT EXISTS post (
	uid UUID NOT NULL PRIMARY KEY DEFAULT uuid_generate_v4(),
	title varchar(30) NOT NULL,
	body text NOT NULL,
	profile_uid int NULL REFERENCES profile(uid)
);
```

***



### Create 2 procedure to insert items into these tables

```sql
CREATE OR REPLACE PROCEDURE new_profile(_username varchar(30), _phone varchar(13), _age int)
LANGUAGE plpgsql AS
$$
BEGIN
	INSERT INTO profile(username, phone, age) VALUES(_username, _phone, _age);
END;
$$;
```

```sql
CREATE OR REPLACE PROCEDURE new_post(_title varchar(30), _body text, _profile_uid int)
LANGUAGE plpgsql AS 
$$
BEGIN
	INSERT INTO post(title, body, profile_uid) VALUES (_title, _body, _profile_uid);
	RAISE NOTICE 'new post created';
END;
$$;
```

***



### Insert items into profile table

```sql
CALL new_profile('Rafiul', '01X', 22);
CALL new_profile('Anik', '01XX',22);
CALL new_profile('Abir', '01XY', 22);
CALL new_profile('Nizam', '01YY', 22);
```

| uid  | username | phone | age  | address |
| ---- | -------- | ----- | ---- | ------- |
| 1    | Rafiul   | 01X   | 22   | null    |
| 2    | Anik     | 01XX  | 22   | null    |
| 3    | Abir     | 01XY  | 22   | null    |
| 4    | Nizam    | 01YY  | 22   | null    |

***



### Insert items into post table

```sql
call new_post('title-1', 'body-1', 1);
call new_post('title-2', 'body-2', NULL);
call new_post('title-3', 'body-3', 4);
```

| uid                                  | title   | body   | profile_uid |
| ------------------------------------ | ------- | ------ | ----------- |
| 4ceed91f-1d8d-4c4a-bd64-772d27c67aeb | title-1 | body-1 | 1           |
| 4a433c61-8868-415b-93d9-d5a83b6dd7b4 | title-2 | body-2 | null        |
| 4cfe66c7-7b02-4681-a657-017590263e8c | title-3 | body-3 | 4           |

***





## Query Structure

```
SELECT table_name.column_name, table_name.column_name or * for all
FROM table_name : this table will be act as left table
INNER/LEFT/RIGHT/FULL JOIN table_name : this table will be act as right table
ON relation
WHERE condition
```

***





### Query with Inner join will return all the common relational items from both table

```sql
SELECT post.uid, profile.username
FROM post
INNER JOIN profile ON post.profile_uid=profile.uid;
```

| post.uid                             | profile.username |
| ------------------------------------ | ---------------- |
| 4ceed91f-1d8d-4c4a-bd64-772d27c67aeb | Rafiul           |
| 4cfe66c7-7b02-4681-a657-017590263e8c | Nizam            |

***





### Query with left join will return  all left table items + relational items from right table

```sql
SELECT post.uid, profile.username
FROM post
LEFT JOIN profile ON post.profile_uid=profile.uid;
```


| post.uid                             | profile.username |
| ------------------------------------ | ---------------- |
| 4ceed91f-1d8d-4c4a-bd64-772d27c67aeb | Rafiul           |
| 4a433c61-8868-415b-93d9-d5a83b6dd7b4 | null             |
| 4cfe66c7-7b02-4681-a657-017590263e8c | Nizam            |

***





### Query with right join will return all right table items + relational items from left table

```sql
SELECT post.uid, profile.username
FROM post
RIGHT JOIN profile ON post.profile_uid=profile.uid;
```

| post.uid                             | profile.username |
| ------------------------------------ | ---------------- |
| 4ceed91f-1d8d-4c4a-bd64-772d27c67aeb | Rafiul           |
| 4cfe66c7-7b02-4681-a657-017590263e8c | Nizam            |
| null                                 | Anik             |
| null                                 | Abir             |

***





### Full join will return all items from both left and right table

```sql
SELECT post.uid, profile.username
FROM post
FULL JOIN profile ON post.profile_uid=profile.uid;
```

| post.uid                             | profile.username |
| ------------------------------------ | ---------------- |
| 4ceed91f-1d8d-4c4a-bd64-772d27c67aeb | Rafiul           |
| 4cfe66c7-7b02-4681-a657-017590263e8c | Nizam            |
| 4cfe66c7-7b02-4681-a657-017590263e8c | null             |
| null                                 | Anik             |
| null                                 | Abir             |

***

