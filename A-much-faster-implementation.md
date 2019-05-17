**1. First we create a standard example using APXS:**

apxs -g -n harbour

**2. We build it and test it:**

make all

sudo make install

sudo make test

**If Apache fails, then do:**

sudo apachectl restart

**then try again:**

sudo make test