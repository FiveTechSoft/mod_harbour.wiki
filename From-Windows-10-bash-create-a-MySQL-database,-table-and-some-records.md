From Linux or OSX:
```   
sudo mysql -u root -p 
```

from Windows:
```   
c:\Program Files\MySQL\MySQL Server 8.0\bin>mysql -u harbour -p  
```

CREATE DATABASE dbHarbour;

USE dbHarbour;

CREATE TABLE users (name VARCHAR(30), age INT);

DESCRIBE users;

INSERT INTO users VALUES ('Homer Simpson', 52);

INSERT INTO users VALUES ('Peter Pan', 45);

SELECT * FROM users;



GRANT ALL PRIVILEGES ON dbHarbour TO 'harbour'@'localhost' IDENTIFIED BY 'password';

***

Create a user named 'harbour':
```
mysql> CREATE USER 'harbour'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
```
```
mysql> GRANT ALL PRIVILEGES ON database_name.* TO'foo'@'localhost';
```

```
GRANT SELECT ON *.* TO 'harbour'@'localhost';
```
***

Check existing MySQL users:

SELECT User FROM mysql.user; 


