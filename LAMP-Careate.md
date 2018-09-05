# env_install
```
#! /bin/bash

sudo apt-get update
sudo apt-get upgrade

sudo apt-get install apache2
sudo apt-get install php7.0
sudo apt-get install libapache2-mod-php7.0

whiptail --title "KFR Install notic" --msgbox "Place set mysql's password is:'123' during follow mysql installation process!" 10 60
sudo apt-get install mysql-server
sudo apt-get install php7.0-mysql
sudo apt-get install phpmyadmin
sudo apt-get install openssl

sudo sed -i 's/^Listen 80$/Listen 8081/g' /etc/apache2/ports.conf
sudo service apache2 restart
sudo pat-get install nginx

#sudo apt-get install curl
#sudo curl -s https://getcomposer.org/installer | sudo php
#sudo sudo mv composer.phar /usr/local/bin/composer

#sudo apt-get install git

sudo apt install php7.0-dev
# ===install beast===
cd ~
wget https://github.com/liexusong/php-beast/archive/master.zip
unzip master.zip
cd php-beast-master
phpize
./configure
sudo make
sudo make install

# ===install ziplib===
cd ~
wget https://nih.at/libzip/libzip-1.2.0.tar.gz
tar -zxvf libzip-1.2.0.tar.gz
# set key[]={'d','^','&','r','~','c','m','%'}={0x64,0x5e,0x26,0x72,0x7e,0x63,0x6d,0x25}
cd libzip-1.2.0
sudo mv header.c header2.c
sudo touch header.c
sudo echo 'char encrypt_file_header_sign[] = { 0x64,0x5e,0x26,0x72,0x7e,0x63,0x6d,0x25 };'>>header.c
sudo echo 'int encrypt_file_header_length = sizeof(encrypt_file_header_sign);'>>header.c
./configure 
sudo make 
sudo make install 

# ===install ZipArchive===
cd ~
wget http://pecl.php.net/get/zip
tar -zxvf zip
cd libzip*
./configure
sudo make
sudo make install

sudo service apache2 restart
```

# env_config
```
#! /bin/bash

# === apache2 configure ===
# sudo cp kfr.local.apache.conf /etc/apache2/sites-available/
# sudo ln -s /etc/apache2/sites-available/kfr.local.apache.conf /etc/apache2/sites-enalbed/kfr.local.apache.conf
# sudo rm -rf /etc/apache2/sites-enalbed/000-default.conf
sudo sed -i 's/^<VirtualHost \*:80>$/<VirtualHost *:8081>/g' /etc/apache2/sites-available/000-default.conf

sudo a2enmod rewrite

# === php configure ===
# sudo cp php.ini /etc/php/7.0/apache2/php.ini
sudo sed -i 's/^;extension=php_curl\.dll$/extension=php_curl.dll/g' /etc/php/7.0/apache2/php.ini
sudo sed -i 's/^;extension=php_gd2\.dll$/extension=php_gd2.dll/g' /etc/php/7.0/apache2/php.ini
sudo sed -i 's/^;extension=php_mbstring\.dll$/extension=php_mbstring.dll/g' /etc/php/7.0/apache2/php.ini
sudo sed -i '3i\extension=zip.so' /etc/php/7.0/apache2/php.ini
sudo sed -i '3i\extension=beast.so' /etc/php/7.0/apache2/php.ini

# === nginx configure ===
# sudo cp kfr.local.nginx.conf /etc/nginx/sites-available/
# sudo ln -s /etc/nginx/sites-available/kfr.local.nginx.conf /etc/nginx/sites-enalbed/kfr.local.nginx.conf
# sudo rm -rf /etc/apache2/sites-enalbed/default


# === phpmyadmin configure ===
sudo ln -s /usr/share/phpmyadmin /var/www
# === mysql create user&db ===
mysql -uroot -p123
create user 'kungfu'@'localhost' identified by 'kungfu123';
create schema if not exists kfr_db default character set utf8 collate utf8_general_ci;
grant all on kfr_db.* to 'kungfu'@'localhost';
flush  privileges;
exit

# === host configure ===
sudo sed -i '1i\127.0.0.1 	kfr.local' /etc/hosts
sudo sed -i '3i\www-data ALL=(ALL:ALL) NOPASSWD:ALL' /etc/sudoers

```