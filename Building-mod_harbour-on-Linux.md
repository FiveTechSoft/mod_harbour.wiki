**Harbour must be built using this flag:**

```
export HB_USER_CFLAGS=-fPIC
make
```
**Ubuntu**

sudo apt-get install apache2

sudo apt-get install apache2-dev

```
sudo apxs -c -i -e -I../harbour/include -L../harbour/lib/linux/gcc -Wl,--start-group -lhbvm -lhbrtl -lhbcplr -lhbpp -lhbcommon -lhbrdd -lrddntx -lrddfpt -lhbmacro -lhbsix -lgttrm -lm -Wl,--end-group mod_harbour.c main.c

systemctl restart apache2

```
If Apache fails to restart to disable the mod do this:

sudo a2dismod harbour

to reenable it:

sudo a2enmod harbour

html pages are placed at /var/www/html

**OpenSuse**

sudo zypper install apache2-devel