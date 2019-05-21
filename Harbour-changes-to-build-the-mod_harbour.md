Instead of modifying Harbour sources for yourself, please use our Harbour fork with all these changes already included into it:

https://github.com/FiveTechSoft/harbour_for_modHarbour

git clone https://github.com/FiveTechSoft/harbour_for_modHarbour harbour

***

**In case that you want to build it from scratch:**

In both **config/dyn.mk** and **config/lib.mk** HB_DYN_LIBS add hbcplr \

In **src/Makefile** DYNDIRLIST_BASE add src/compiler \

In **src/harbour.def** add HB_FUN_COMPILEFROMBUF

Copy **apache.prg** to src/rtl and modify Makefile to add it in PRG_SOURCES section

***

If you want to have sources line numbers do this before calling make:

**export HB_USER_PRGFLAGS=-l-**

To avoid building the contrib libs and reduce building time:

**export HB_BUILD_CONTRIBS=no**

***

sudo apt-get install gcc

sudo apt-get install make

cd harbour

make

***

Correct libharbour.so.3.2.0 size should be around 6.262.832