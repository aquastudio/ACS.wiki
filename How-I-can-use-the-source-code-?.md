# How ?

If you want use this script for your Communication System, you just have to
* Replace `$host = ""; $user = ""; $pass = ""; $base = "";` in connection_db.php by the host, the user, the password and the name of BDD

The script should be like this `$host = "localhost"; $user = "Fromage"; $pass = "Baguette"; $base = "GaletteSaucisse";`

You don't how create a database ? Not a problem, the script will create one database with `$user, $pass and $base` 

IMPORTANT :
$base is the name of the table
If $pass is empty, the script will create a database with _**no password**_

***
KuriPV on Febuary, 1st 2019