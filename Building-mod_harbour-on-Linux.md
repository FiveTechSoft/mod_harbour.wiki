**Ubuntu**

apt install apache2-dev

gcc -DSHARED_MODULE -I/usr/include/apache2 -I/usr/include/apr-1.0 -I../harbour/include mod_harbour.c


**OpenSuse**

sudo zypper install apache2-devel