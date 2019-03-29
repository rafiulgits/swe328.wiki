## Checkout joining

***

## View allow us to retrieve some particular column from tables.

```sql
CREATE OR REPLACE VIEW post_list AS
	SELECT post.title, post.body, profile.username
	FROM post
	INNER JOIN profile ON profile.uid=post.profile_uid;
```

```sql
SELECT * FROM post_list;
```
