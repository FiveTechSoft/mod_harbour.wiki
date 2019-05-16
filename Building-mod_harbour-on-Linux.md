**Ubuntu**

apt install apache2-dev

gcc -fpic -DSHARED_MODULE -I/usr/include/apache2 -I/usr/include/apr-1.0 -I../harbour/include -c mod_harbour.c


**OpenSuse**

sudo zypper install apache2-devel