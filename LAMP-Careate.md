# env_install
```
#! /bin/bash

sudo apt-get update
sudo apt-get upgrade

sudo apt-get install apache2
sudo apt-get install php7.0
sudo apt-get install libapache2-mod-php7.0

whiptail --title "notic" --msgbox "Place set mysql's password is:'123456' during follow mysql installation process!" 10 60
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
cd libzip-1.2.0
sudo mv header.c header2.c
sudo touch header.c
sudo echo 'char encrypt_file_header_sign[] = { 0x77,0x12,0x78,0x11,0x22,0x66,0x1d,0x65 };'>>header.c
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

# The follow Vars can be modiy if necessary!
Host="my.local"
PublicRoot="/var/www/api/pulbic"
ApiPort="8090"
wwwPort="80"
wwwPublicRoot="/var/www/ui"
#==============================================


# === apache2 configure ===
echo "#1 Start configuring apache2..."
sudo touch /etc/apache2/sites-available/you.apache.conf
sudo echo > /etc/apache2/sites-available/you.apache.conf
sudo cat>>/etc/apache2/sites-available/you.apache.conf<<EOF
<VirtualHost *:${ApiPort}>
	#ServerName www.example.com
	ServerAdmin webmaster@localhost
	DocumentRoot ${PublicRoot}
	DirectoryIndex index.php default.php index.html
	<Directory "${PublicRoot}/">
		Options FollowSymLinks
		AllowOverride All
		Require all Granted
	</Directory>
	ErrorLog \${APACHE_LOG_DIR}/error.log
	CustomLog \${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
EOF
sudo rm -rf /etc/apache2/sites-enabled/*
sudo ln -s /etc/apache2/sites-available/you.apache.conf /etc/apache2/sites-enabled/you.apache.conf

sudo a2enmod rewrite

# ====== php configure ======
sudo sed -i 's/^;extension=php_curl\.dll$/extension=php_curl.dll/g' /etc/php/7.0/apache2/php.ini
sudo sed -i 's/^;extension=php_gd2\.dll$/extension=php_gd2.dll/g' /etc/php/7.0/apache2/php.ini
sudo sed -i 's/^;extension=php_mbstring\.dll$/extension=php_mbstring.dll/g' /etc/php/7.0/apache2/php.ini
sudo sed -i 's/^extension=zip.so$//g' /etc/php/7.0/apache2/php.ini
sudo sed -i 's/^extension=beast.so$//g' /etc/php/7.0/apache2/php.ini
sudo sed -i '3i\extension=zip.so' /etc/php/7.0/apache2/php.ini
sudo sed -i '3i\extension=beast.so' /etc/php/7.0/apache2/php.ini

sudo sed -i 's/^upload_max_filesize = .\{1,5\}M$/upload_max_filesize = 128M/g' /etc/php/7.0/apache2/php.ini
sudo sed -i 's/^post_max_size = .\{1,5\}M$/post_max_size = 128M/g' /etc/php/7.0/apache2/php.ini

# === nginx configure ===
sudo touch /etc/nginx/sites-available/you.nginx.conf
sudo echo > /etc/nginx/sites-available/you.nginx.conf
sudo cat>>/etc/nginx/sites-available/you.nginx.conf<<EOF
client_max_body_size 128M;
server {
	listen ${wwwPort} default_server;
	listen [::]:${wwwPort} default_server;
	root ${wwwPublicRoot};
	index index.html index.htm;
	server_name _;
	location / {
		root ${wwwPublicRoot}/;
		index index.html;
	}
	location /api/ {
		proxy_pass http://127.0.0.1:${apiPort}/api/;
		index index.php;
	}
}
EOF

sudo rm -rf /etc/nginx/sites-enabled/*
sudo ln -s /etc/nginx/sites-available/you.nginx.conf /etc/nginx/sites-enabled/you.nginx.conf


# ====== phpmyadmin configure ======
sudo mkdir -p ${PublicRoot}
sudo rm -rf ${PublicRoot}/phpmyadmin
sudo ln -s /usr/share/phpmyadmin ${PublicRoot}/

# ===== mysql create user&db ======
mysql -uroot -p123456<<EOF
create user if not exists 'you_accout'@'localhost' identified by 'pwd123';
create schema if not exists you_db default character set utf8 collate utf8_general_ci;
grant all on you_db.* to 'you_accout'@'localhost';
flush  privileges;
exit
EOF

# ===== host configure =====
sudo sed -i "s/^127\.0\.0\.1.*${Host}$//g" /etc/hosts
sudo sed -i "1i\127.0.0.1 	${Host}" /etc/hosts
sudo sed -i 's/^www-data.*$//g' /etc/sudoers
sudo sed -i '1i\www-data ALL=(ALL:ALL) NOPASSWD:ALL' /etc/sudoers

sudo service apache2 restart
sudo service nginx restart

```