mysql -u root

CREATE DATABASE dbHarbour;

USE dbHarbour;

CREATE TABLE users (name VARCHAR(30), age INT);

DESCRIBE users;

INSERT INTO users VALUES ('Homer Simpson', 52);

INSERT INTO users VALUES ('Peter Pan', 45);

SELECT * FROM users;

GRANT ALL PRIVILEGES ON dbHarbour TO 'username'@'localhost' IDENTIFIED BY 'password';

exit;

***

Check existing MySQL users:

SELECT User FROM mysql.user; 


