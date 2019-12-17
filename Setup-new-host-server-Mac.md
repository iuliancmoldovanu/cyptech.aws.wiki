```
sudo nano /etc/apache2/extra/httpd-vhosts.conf
```

**Update the code bellow and add it httpd-vhosts.conf:**
```
<VirtualHost *:80>
    ServerAdmin webmaster@dummy-host.example.com
    DocumentRoot "/usr/docs/dummy-host.example.com"
    ServerName dummy-host.example.com
    ServerAlias www.dummy-host.example.com
    ErrorLog "/private/var/log/apache2/dummy-host.example.com-error_log"
    CustomLog "/private/var/log/apache2/dummy-host.example.com-access_log" common
    <Directory /usr/docs/dummy-host.example.com/>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

```
sudo nano /etc/hosts
```

Paste the new url:
```
127.0.0.1 dummy-host.example.com
```

Restart server:
```
sudo apachectl restart
```
or 
```
sudo /usr/sbin/apachectl restart
```