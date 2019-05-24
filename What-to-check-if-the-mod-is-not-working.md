1. Check that you have this in /etc/apache2/apache2.conf

```
<FilesMatch "\.(prg)$">
   SetHandler harbour
</FilesMatch>
```

2. Restart apache doing this:

sudo apachectl restart