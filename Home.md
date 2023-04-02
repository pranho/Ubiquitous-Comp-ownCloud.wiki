Welcome to the Ubiquitous-Comp-ownCloud wiki!

# Lab-1: Implementasi dan pemanfaatan infrastruktur perangkat keras menggunakan ownCloud pada Sistem operasi linux Ubuntu 18.04 server

###  Perkenalan
Owncloud adalah sebuah platform file sharing yang bersifat open-source dan berbagai
gabungan atau kolaborasi yang dapat menyimpan, memanage personal content kita,
seperti dokumen dan gambar pada lokasi yang terpusat. Implementasi dari ownCloud
merupakan hal yang serupa pada aplikasi dropbox, dengan fitur online storage yang
dapat kita create sesuai dengan resource pada server atau komputer kita. 
 
## Langkah 1 - Instalasi Ubuntu Server. 
Pertama kali, kita harus mendownload file .iso linux ubuntu server pada link berikut
https://ubuntu.com/download/server 

![image](https://user-images.githubusercontent.com/129521574/229349355-0ca6bad6-ceab-4df0-bf6c-04d16c3c2780.png)

Lakukan instalasi di komputer yang tersedia, ataupun jalankan menggunakan software
virtualisasi seperti virtualbox (https://www.virtualbox.org/wiki/Downloads) ataupun 
opsitional menggunakan VM-ware player
(https://www.vmware.com/go/downloadworkstationplayer). Untuk tutorial tata cara
proses instalasi ubuntu server pada aplikasi virtualisasi akan dilewatkan. 
*Catatan: pastikan alamat IP pada virtualbox terpasang dan dalam network yang
sama. 
 
* Buat Virtual Machine baru dengan nama yang diinginkan  
* Sesuaikan spesifikasi yang diinginkan.

![image](https://user-images.githubusercontent.com/129521574/229349425-610dddbf-ac1c-4f52-b1ed-0a53d4356700.png)
![image](https://user-images.githubusercontent.com/129521574/229349435-2a9f6a9f-a04a-4a43-bfe0-f903e569de10.png)

* Tunggu hingga proses konfigurasi selesai. 
 
 
## Langkah 2 - Instalasi ownCloud 
Sebelum melakukan instalasi, pastikan semua package yang akan digunakan sudah
up-to-date. 
`apt update && \`
`apt upgrade -y `

![image](https://user-images.githubusercontent.com/129521574/229349488-da7be37b-da1e-4dc7-bceb-5b5811038656.png)

Buat occ Helper Script untuk memudahkan command yang akan menjalankan file occ. 

`FILE="/usr/local/bin/occ"`
`cat <<EOM >$FILE`
`#! /bin/bash`
`cd /var/www/owncloud`
`sudo -E -u www-data /usr/bin/php /var/www/owncloud/occ "\$@"`
`EOM `
 
Kode dibawah ini digunakan untuk membuat script nya executable 
 
`chmod +x $FILE `

![image](https://user-images.githubusercontent.com/129521574/229349510-c0761fe9-6b33-4f23-972d-7bf3713c94b5.png)

Install paket yang dibutuhkan. 

`apt install -y \
apache2 libapache2-mod-php \
mariadb-server openssl redis-server wget php-imagick \
php-common php-curl php-gd php-gmp php-bcmath php-imap \
php-intl php-json php-mbstring php-mysql php-ssh2 php-xml \
php-zip php-apcu php-redis php-ldap php-phpseclib` 

![image](https://user-images.githubusercontent.com/129521574/229349594-77992a84-fa56-4474-ba63-f726d325a81d.png)

Install smbclient php Module untuk menyambungkan external storage via SMB 
Pertama, install package smbclient yang dibutuhkan 
`apt-get install -y libsmbclient-dev php-dev php-pear `
 
Lalu install smbclient php module menggunakan pecl

`pecl channel-update pecl.php.net
mkdir -p /tmp/pear/cache
pecl install smbclient-stable
echo "extension=smbclient.so" >
/etc/php/7.4/mods-available/smbclient.ini
phpenmod smbclient
systemctl restart apache2 `

Cek hasil instalasi menggunakan kode dibawah ini 
`php -m | grep smbclient`

![image](https://user-images.githubusercontent.com/129521574/229349725-3f514bd5-aed7-475f-a62d-89b1c4854d0a.png)

Install pakcage yang dapat membantu proses debugging 

`apt install -y \
unzip bzip2 rsync curl jq \
inetutils-ping ldap-utils \
smbclient `

![image](https://user-images.githubusercontent.com/129521574/229349739-62fd29a6-5b38-4385-869c-9defd5498d33.png)

### Konfigurasi Apache
Buat Konfigurasi Virtual Host 

`FILE="/etc/apache2/sites-available/owncloud.conf"
cat <<EOM >$FILE
<VirtualHost *:80>
#ServerName $my_domain
DirectoryIndex index.php index.html
DocumentRoot /var/www/owncloud
<Directory /var/www/owncloud>
Options +FollowSymlinks -Indexes
AllowOverride All
Require all granted
<IfModule mod_dav.c>
Dav off
</IfModule>
SetEnv HOME /var/www/owncloud
SetEnv HTTP_HOME /var/www/owncloud
</Directory>
</VirtualHost>
EOM`

![image](https://user-images.githubusercontent.com/129521574/229349787-a93f8ae3-8e55-495a-9381-f1191be70678.png)

Jalankan VirtualHost configuration

`a2dissite 000-default
a2ensite owncloud.conf` 
 
Buat Database Owncloud

`sudo mysql -u root -p`
 
`CREATE DATABASE owncloud;`

Buat user database dengan nama password yang diinginkan 

`CREATE USER 'ibnuKUP'@'localhost' IDENTIFIED BY 'password';`

Berikan akses penuh pada user yang baru saja dibuat

`GRANT ALL ON owncloud.* TO 'ibnuKUP'@'localhost' IDENTIFIED BY
'password' WITH GRANT OPTION;`

Flush dan exit.

`FLUSH PRIVILEGES;
EXIT;` 

![image](https://user-images.githubusercontent.com/129521574/229349871-c0a8cc84-42e9-4f65-b26c-d945cfd84599.png)

Jalankan module Apache 
`a2enmod dir env headers mime rewrite setenvif`
`systemctl restart apache2`
 
### Download ownCloud 
`cd /var/www/
wget
https://download.owncloud.com/server/stable/owncloud-complete-lat
est.tar.bz2 && \
tar -xjf owncloud-complete-latest.tar.bz2 && \
chown -R www-data. owncloud`

![image](https://user-images.githubusercontent.com/129521574/229350054-e98ea942-5140-4554-9553-e3cdf1b43c4e.png)

### Install ownCloud

`occ maintenance:install \
--database "mysql" \
--database-name "owncloud" \
--database-user "owncloud" \
--database-pass "sec_db_pwd" \
--data-dir "/var/www/owncloud/data" \
--admin-user "admin" \
--admin-pass "sec_admin_pwd"`

Konfigurasi domain terpercaya ownCloud

`my_ip=$(hostname -I|cut -f1 -d ' ')
occ config:system:set trusted_domains 1 --value="$my_ip"
occ config:system:set trusted_domains 2 --value="$my_domain"`

Buka localhost domain pada web browser dan masukkan username dan password
yang sebelumnya telah di-set pada laman ownCloud. 

![image](https://user-images.githubusercontent.com/129521574/229350071-057edc64-c0b1-4f8c-a012-8f471159edac.png)

Berikut ini merupakan tampilan dari ownCloud yang sudah dapat digunakan
 