# Welcome to my DB class wiki!
DB class is a simple query builder class in PHP to increase your productivity, you can't imagine how much time you're gonna save if you're using this class! .
## Features
* Totally Secured :
This DB class use PDO prepared statements to provide highly levels of protection against SQL Injection attacks
* Easy Usage :
The syntax is really simple, and there are many ways to do the same query, so you can use the way you like ;)
* Well Documented :
Everything you wanna know about this class is here and organized very well, so you can find it easily.

## Usage
After downloading the class extract it into your root directory and then open it to adjust the default settings like Host, DB name, DB user and DB password.
```php
	const HOST = 'localhost';
	const USER = 'root';
	const PASSWORD = '';
	const DB = 'mydb';
```
To use the class, just include it into your project files like this
```php
include 'DB.php';
```
Then you have to instantiate the class like this
```php
$db = DB::getInstance();
```
Now, `$db` object is a new instance of DB class, we're gonna use this object to deal with our database, and you can create many objects as you want (don't worry about connections because i'm using Singleton design pattern so whatever you create new objects it returns the same connection) . 