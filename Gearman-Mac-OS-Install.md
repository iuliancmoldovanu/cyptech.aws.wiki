# INSTALL GEARMAN EXTENSION - tested on PHP v7.2:
### Important !!! 
#### Before running the command bellow make sure the PHP version is the same on CLI and APACHE 

-- Check PHP version running --
 - CLI:
``` php -v ```
 - Apache :
``` <?php phpinfo(); ?> ```

### If PHP version is not the same, you may follow these steps "[PHP-Install-Mac-OS](https://github.com/BoomerangMessaging/boommessaging.com/wiki/PHP-Install-Mac-OS)" to fix it.

#### Run these commands to install gearman
```
brew install gearman
cd /Users/userXXX/Downloads
git clone https://github.com/wcgallego/pecl-gearman.git
cd pecl-gearman/
phpize
./configure
make
make install
```

#### Test gearman install
```
make test
```

### Add the gearman extension to the php.ini
#### Find Loaded Configuration File the php.ini path to update
Example:  Loaded Configuration File: /usr/local/etc/php/7.2/php.ini

phpinfo() and search for "Loaded Configuration File"

CLI:
```
php --ini
```

### Update php.ini:
```
sudo nano /usr/local/etc/php/7.2/php.ini
```
### Add this line into the extensions section in "php.ini"
extension=gearman.so

```
sudo /usr/sbin/apachectl restart
```

Verify if Gearman is added by searching in to <?php phpinfo(); ?> for gearman.

# THIS IS IT !!!
Note: any questions, ask Iulian

