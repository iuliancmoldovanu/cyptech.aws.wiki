### Install multiple php versions:

```
brew install php@7.1
brew install php@7.2
brew install php@7.3
```

### PHP CLI

#### Optional - you can EDIT bash_profile to remove old PHP version if you added previously:
```
sudo nano ~/.bash_profile
```

 - ### You can switch php version by replacing the version number 7.X
```
echo 'export PATH="/usr/local/opt/php@7.2/bin:$PATH"' >> ~/.bash_profile
echo 'export PATH="/usr/local/opt/php@7.2/sbin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
```

### Verify PHP version that is used by CLI:
```
php -v
```


### PHP APACHE
```
sudo nano /etc/apache2/httpd.conf
```

### Add new line to LoadModule section.
 - ### You can switch php version by replacing the version number after @.
```
LoadModule php7_module /usr/local/opt/php@7.2/lib/httpd/modules/libphp7.so
```
### SAVE FILE AND EXIT

```
sudo /usr/sbin/apachectl restart
```
### Verify PHP version that is used by APACHE:
```
<?php phpinfo(); ?>
```

### You should have PHP v7.2 installed if you run the commands above



https://getgrav.org/blog/macos-catalina-apache-multiple-php-versions

https://github.com/eXolnet/homebrew-deprecated/issues/24