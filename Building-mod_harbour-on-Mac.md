**Harbour must be built using this flag:**

```
export HB_USER_CFLAGS=-fPIC
make
```
**MacOSX**

The Apache HTTP Server is an open-source web server that was released in 1995.

Get the Code
Switch to /usr/local/src.

cd /usr/local/src
Download and extract the Apache HTTP Server.

curl --remote-name http://apache.mirror.iweb.ca//httpd/httpd-2.4.39.tar.gz
tar -xzvf httpd-2.4.39.tar.gz
Download and extract the Apache Portable Runtime.

curl --remote-name http://mirror.dsrg.utoronto.ca/apache/apr/apr-1.6.5.tar.gz
mkdir -p ./httpd-2.4.39/srclib/apr
tar -xzvf apr-1.6.5.tar.gz --strip 1 --directory ./httpd-2.4.39/srclib/apr
Download and extract the Apache Portable Runtime Utility.

curl --remote-name http://mirror.dsrg.utoronto.ca/apache/apr/apr-util-1.6.1.tar.gz
mkdir -p ./httpd-2.4.39/srclib/apr-util
tar -xzvf apr-util-1.6.1.tar.gz --strip 1 --directory ./httpd-2.4.39/srclib/apr-util
Move into the folder.

cd httpd-2.4.39
Compile and Install
Configure, compile and install into /usr/local/mac-dev-env/apache-2.4.39.

./configure \
  --prefix=/usr/local/mac-dev-env/apache-2.4.39 \
  --enable-so \
  --with-included-apr
make
make install
Create a symbolic link to /usr/local/apache.

sudo ln -s mac-dev-env/apache-2.4.39 /usr/local/apache
Configuration File
Edit Apache's configuration file.

/usr/local/apache/conf/httpd.conf

File: **go.sh**

```
export HRB_DIR="/Developer/harbour"
export HRB_INC="$HRB_DIR/include"
export HRB_LIB="$HRB_DIR/lib/darwin/gcc"

export APACHE="/usr/local/mac-dev-env/apache-2.4.39"

$HRB_DIR/bin/darwin/gcc/harbour -n ../main.prg

apxs -c -i -e -I$HRB_INC -L$HRB_LIB -Wl,--start-group -lhbvm -lhbrtl -lhbcplr -lhbpp -lhbcommon -lhbrdd -lrddntx -lrddfpt -lhbmacro -lhbsix -lgttrm -lm -Wl,--end-group ../mod_harbour.c ./main.c

$APACHE/bin/httpd -k restart

rm -rf .libs
rm *.c
rm *.o
rm *.lo
rm *.slo

```
html pages are placed at /usr/local/apache/htdocs
