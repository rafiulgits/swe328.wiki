### to setup PHP for postgresql checkout the repository README
***
```php
<?php 
	
	$host = "localhost";
	$port = "5432";
	$user = "anonymous";
	$password = "pass1234";
	$dbname = "projectdb";

	echo "Hello I am connected";
	echo "<br>"; // next line

	$con = pg_connect("host=$host dbname=$dbname port=$port 
		user=$user password=$password") or die("unable to connect with database");


	if ($con){
		echo "database connected";
		echo "<br>"; //next line

		$sql ="CREATE TABLE  IF NOT EXISTS account (
			id serial PRIMARY KEY NOT NULL,
			email VARCHAR (50) UNIQUE,
			first_name VARCHAR(50) NOT NULL,
			last_name varchar(50) NOT NULL,
			age int)";



		$res = pg_query($con, $sql);
		echo "Table created successfully";

		pg_close($con); // close the connection

	} else{
		echo "unable to connect with database";
	}

?>
```

`pg_connect(..)` function will take the necessary arguments to connect with a database and return true or false as value.
`true` means script successfully connect with the database and `false` means the connection or the parameters are not valid. 

When the connection established then an `SQL` command write for create a table in connected database. `pg_query($connection, $sql_command)` is stand for generate a query on database and return the response.

SQL commands are not case sensitive, so it doesn't matter `int` or `INT`
```php
// same command for 100 length string
varchar(100);
CHAR(100);
VARCHAR(100);

// same command for integer
int
INT

```

`pg_close($connection)` is for close the database connection at the end.