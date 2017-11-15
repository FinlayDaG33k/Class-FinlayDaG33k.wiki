This class contains the Database stuff that I often use.  
It's built upon `MySQLi` but can be adapted to `PDO` in the future.

## Connect(array $config)
Make a connection to the MySQL database.  
requires the following array to be passed:
```
string Host
string Username
string Password
string Database
```

Returns a fully usable MySQLi connection.

## PConnect(array $config)
Does about the same at `Connect()`, works the same as `Connect()` but instead uses a [Persistent Connection](http://php.net/manual/en/features.persistent-connections.php).  
Useful in some situations, but for most cases, `Connect()` works fine.  

## Close(mysqli $conn)
Closes the MySQLi connection for you.  
Returns `True` if this was a success, returns `False` if it failed.

# Example Usage
Below is some example usage for using the Database class:

## Making a Connection
```php
$MySQL_Config = array(
    "Host" => "127.0.0.1",
    "Username" => "FinlayDaG33k",
    "Password" => "RGlkLXlvdS1yZWFsbHktcnVuLXRoaXMtdGhyb3VnaC1hbi1lbmNvZGVyPw==", // This has to be encoded in base64!
    "Database" => "FinlayDaG33k"
);
require('FinlayDaG33k.class.php'); // Load the FinlayDaG33k Class
$conn = $FinlayDaG33k->Database::Connect($MySQL_Config); // Open up a connection
```

## Closing a Connection
This example assumes that you've used the `$conn` variable name in the `Making a Connection` Example.
```php
$FinlayDaG33k->Database::Close($conn);
```