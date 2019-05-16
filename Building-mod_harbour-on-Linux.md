**Ubuntu**

apt install apache2-dev

```
gcc -fpic -DSHARED_MODULE -I/usr/include/apache2 -I/usr/include/apr-1.0 -I../harbour/include -c mod_harbour.so
ld -Bshareable -o mod_harbour.so mod_harbour.o
cp mod_harbour.so /usr/lib/apache2/modules/mod_harbour.so
chmod 755 /usr/lib/apache2/modules/mod_harbour.so
```
In /etc/apache2/mods-available create a harbour.load with this content:
```
LoadModule harbour_module /usr/lib/apache2/modules/mod_harbour.so
```
a2enmod harbour

html pages are placed at /var/www/html

**OpenSuse**

sudo zypper install apache2-devel