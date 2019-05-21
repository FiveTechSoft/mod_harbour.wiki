**sudo apt-get update**

**sudo apt-get install mysql-server**

sudo service mysql start

sudo mysql -uroot -p

mysql> show databases;

mysql> exit;

**sudo apt-get install libmysqlclient-dev**

***

If the mysql-server installation stops with this error:

Cannot stat file /proc/1/fd/5: Operation not permitted

then, **close the bash, reopen it and do this**:

sudo service mysql start 

sudo dpkg --configure -a

https://stackoverflow.com/questions/54835516/windows-subsystem-install-mysql-server

***

**location for client lib: /usr/lib/x86_64-linux-gnu/libmysqlclient.so**