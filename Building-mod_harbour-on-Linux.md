**Harbour must be built using this flag:**

```
export HB_USER_CFLAGS=-fPIC
make
```
**Ubuntu**

apt install apache2-dev

```
apxs -c -i -e -I../harbour/include -L../harbour/lib/linux/gcc -lhbvm -lhbrtl -lhbcommon -lh
brdd -lrddntx -lrddfpt -lhbcplr -lhbpp -lhbmacro -lhbsix -lgttrm -lm mod_harbour.c main.c 

```
In /etc/apache2/mods-available create a harbour.load with this content:
```
LoadModule harbour_module /usr/lib/apache2/modules/mod_harbour.so
```
a2enmod harbour

html pages are placed at /var/www/html

**OpenSuse**

sudo zypper install apache2-devel