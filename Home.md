#Setup AWS EC2 Instance Ubuntu 20.04 \
SSH, HTTP and MYSQL
\
#Connect SSH command\
$ `chmod 400 **path/to/xxx.pem**`\
$ `ssh -i **path/to/xxx.pem** ubuntu@**ecX-XX-XX-XX-XX.xxxxxx.compute.amazonaws.com**`\
\
#Install Apache\
$ `sudo apt-get update`\
$ `sudo apt-get -y install apache2`\
#Check your Web Server\
$ `sudo systemctl status apache2`\
\
#Paste your IP address in the browser and you should see "Apache2 Ubuntu Default Page"\
\
Installing MySQL\
$ `sudo apt-get update`\
$ `sudo apt-get install mysql-server`\
$ `sudo mysql`\
$ `SELECT user,authentication_string,plugin,host FROM mysql.user;`\
$ `ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '**password**';`\
$ `ALTER USER 'iulian'@'localhost' IDENTIFIED WITH mysql_native_password BY '**password**';`\
\
Install phpMyAdmin\
$ `sudo apt-get update`\
\
Warning: When the first prompt appears, apache2 is highlighted, but not selected. If you do not hit Space to select Apache, the installer will not move the necessary files during installation. Hit Space, Tab, and then Enter to select Apache.\
\
$ `sudo apt-get install phpmyadmin php-mbstring`\
\
#Paste your IP address in the browser xx.xxx.xxx.xxx/phpmyadmin and you should Login for PhpMyAdmin\
\
Installing PHP and Extensions\
$ `sudo apt-get upgrade`\
$ `sudo add-apt-repository ppa:ondrej/php`\
$ `sudo apt-get install php7.1 php7.1-fpm`\
$ `sudo apt-get update`\
$ `sudo apt-get -y install php7.1 php7.1-xml php7.1-gd php7.1-opcache php7.1-mbstring php7.1-mysql php7.1-dev zip unzip php7.1-zip php7.1-intl php-pear gcc make autoconf libc-dev pkg-config libmcrypt-dev`\
$ `sudo pecl install mcrypt-1.0.0`\
$ `sudo apt-get install libapache2-mod-php7.1`\
\
$ `sudo nano /etc/php/7.1/apache2/php.ini`\
And add "extension=mcrypt.so" to php.ini\
\
ISSUES:\
increase upload mysql file\
$ `sudo nano /etc/php/7.1/apache2/php.ini`\
\
memory_limit = 1500M\
post_max_size = 1500M\
upload_max_filesize = 1500M\
\
#Setup Virtual Server\
$ `cd /etc/apache2/sites-available`\
$`sudo nano **filename.conf**`\
$ `sudo a2dissite 000-default.conf`\
$ `sudo a2ensite **filename.conf**`\
$ `sudo a2enmod rewrite`\
$ `sudo service apache2 restart`\
\
Install Git\
$ `sudo apt-get install git`\
$ `git clone **https://github.com/xxxxxxxx**`\
$ `mkdir storage storage/logs storage/frameworks storage/frameworks/views storage/frameworks/sessions storage/frameworks/cache`\
$ `touch storage/logs/laravel.log`\
$ `sudo chmod -R 777 storage`\
\
Installing Composer\
$ `sudo curl -s https://getcomposer.org/installer | php`\
$ `sudo mv composer.phar /usr/local/bin/composer`\
$ `composer install`\

1) Creating 1gb memory swapfile when runout of memory:\
$ `sudo fallocate -l 1G /swapfile`\
\
$ `sudo dd if=/dev/zero of=/swapfile bs=1024 count=1048576`\
#This command created the /swapfile file with 1GB in size.\
\
2) Configuring file to swap:\
\
$ `sudo chmod 600 /swapfile`\
$ `sudo mkswap /swapfile`\
3) Enable swap:\
\
$ `sudo swapon /swapfile`\
#To see result you can run free -m or see on htop\
#Example: $ sudo free -m


