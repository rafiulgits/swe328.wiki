### to setup PHP for postgresql checkout the repository readme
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