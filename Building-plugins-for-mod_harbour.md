The new and mush easier way to do it is:

**samples/plugin.prg**

***

old way:

0. cd ~

1. git clone https://github.com/fivetechsoft/harbour_for_modharbour

2. cd harbour_for_modharbour

3. export HB_USER_PRGFLAGS=-l-

4. export HB_BUILD_CONTRIBS=no

5. make

6. cd ~/harbour_for_modharbour/bin/linux/gcc

7. nano test.prg

```
function Test()

return 123
```

8. **./hbmk2 -hbdyn test.prg -lhbmaindllp -omyplugin**

9. sudo cp ./libmyplugin.so /var/www/html

10. edit samples/plugin.prg and replace your plugin name there