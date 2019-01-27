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
	echo "<br>";

	$con = pg_connect("host=$host dbname=$dbname port=$port 
		user=$user password=$password") or die("unable to connect with database");

	if ($con){
		echo "database connected";
	} else{
		echo "unable to connect with database";
	}
 ?>
```

`pg_connect(..)` function will take the necessary arguments to connect with a database and return true or false as value.
`true` means script successfully connect with the database and `false` means the connection or the parameters are not valid. 