* generake key pair using AWS
* load that inpto putty 
* create private file 
* tranfer pem file to Unix 


* ssh-keygen -y
* Enter file in which the key is (/home/rushi/.ssh/id_rsa): /home/ubuntu/rushi.pem
* ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCMGISKQpMAG+WfOX7nJcNfpPD4WA/A0Nb9TrUGfYK9QsUhD/dNCc3W+Bm/DuO9LKZrskdB2YXDY/K5cCbokm6fxPkxzePMWQd9FkrKthh1M6W4Ys67WPN1JJdHpLAfzvVh8sUSat0WItmofW/NyvYBJ2Vu1GcsLY7FuyzngWDR9J7J3v/R99z0fiMkUE3f2FiaIhrx6qH4UIAVYsYQrIknQP2aZiWEOOHaxPpctlg8QpIeDlZJHK0SJirOJod5EptVJyDN6hswj6o6KukX2SEqfDSgnxGNMfr7WUr/wAuCKpneeX/nfkxNgn3Cus5vZ4zr7241CE7DTi+6tcvBlBWN
* rushi@ip-172-31-8-165:~/.ssh$ ssh-keygen -y
* Enter file in which the key is (/home/rushi/.ssh/id_rsa):  /home/ubuntu/rushi.pem ^C
* rushi@ip-172-31-8-165:~/.ssh$ vui authorized_keys
* No command 'vui' found, did you mean:
*  Command 'vi' from package 'vim-gtk' (universe)
*  Command 'vi' from package 'vim-gnome' (main)
*  Command 'vi' from package 'vile' (universe)
*  Command 'vi' from package 'vim-tiny' (main)
*  Command 'vi' from package 'vim-nox' (universe)
*  Command 'vi' from package 'e3' (universe)
*  Command 'vi' from package 'vim' (main)
*  Command 'vi' from package 'vim-athena' (universe)
*  Command 'vi' from package 'levee' (universe)
*  Command 'vi' from package 'elvis-tiny' (universe)
*  Command 'vi' from package 'nvi' (universe)
*  Command 'vi' from package 'jvim-canna' (universe)
*  Command 'ui' from package 'userinfo' (universe)
* vui: command not found
* rushi@ip-172-31-8-165:~/.ssh$ i authorized_keys
* The program 'i' is currently not installed. To run 'i' please ask your administrator to install the package 'iprint'
* rushi@ip-172-31-8-165:~/.ssh$ vi authorized_keys
* rushi@ip-172-31-8-165:~/.ssh$ ls -lrt
* total 4
* -rw-rw-r-- 1 rushi rushi 381 Apr  9 15:26 authorized_keys






* drwxrwxrwx 6 root   root       4096 Dec  9  2016 sellerhub.merzido.sg
* drwxrwxrwx 5 root   root       4096 Jan 23  2017 merzidoadmin.merzido.sg
* -rw-rw-r-- 1 ubuntu ubuntu 30614536 Oct  3  2017 merzido_front.zip
* -rw-rw-r-- 1 ubuntu ubuntu 60004485 Oct  3  2017 merzidoseller.zip
* -rw-r--r-- 1 root   root   59990859 Feb  3 04:42 sellerhub.zip
* -rw-r--r-- 1 root   root   13983352 Mar  1 06:48 merzidoadmin.zip
* -rw-r--r-- 1 root   root   43495352 Mar  8 09:06 merzido_mar08.zip
* drwxrwxrwx 9 root   root       4096 Mar  8 13:04 merzido.sg
* -rw-r--r-- 1 root   root   62072659 Apr  2 06:50 sellerhub_apr2.zip
* drwxrwxrwx 5 root   root       4096 Apr  4 12:27 html



* http://sellerhub.merzido.sg/product/delete/80
* To access database
* http://54.149.10.224/dbpanel/
* Username: root
* Password: ***

* http://sellerhub.merzido.sg/product/status_change/81/30/1
* http://sellerhub.merzido.sg/product/status_change/82/18/2


*  
*  
*  
* libapache-mod-php
* ======================
*  Magento
* ======================
* sudo apt-get update
* sudo  apt-get install apache2 php libapache2-mod-php mysql-server php-mysql php-dom php-simplexml php-curl php-intl php-xsl php-mbstring php-zip php-xml composer 
*  
*  
* sudo apt-get install php7.0-gd
* sudo apt-get install   php7.0-mcrypt

* 	
* service apache2 restart

*  
* cd /etc/apache2
*  vi apache2.conf
*  existing 
*  AllowOverride None
*  change to 
*  AllowOverride all
*  
*  

* sudo   systemctl restart apache2.service
* cd /var/www/html/
* sudo  git clone https://github.com/magento/magento2.git

* cd magento2
* sudo composer install
*   
*   if above command fails do follos
* sudo apt-get install php7.0-soap
* sudo apt install php5.6-bcmath
* sudo apt install php7.0-bcmath
* sudo apt install php-bcmath



* ubuntu@ip-172-31-26-31:/var/www/html/magento2$ sudo chmod -R  755 /var/www/html/magento2/
* ubuntu@ip-172-31-26-31:/var/www/html/magento2$ sudo chmod -R  755 /var/www/html/magento2/var/
* ubuntu@ip-172-31-26-31:/var/www/html/magento2$ sudo chmod -R  755 /var/www/html/magento2/pub/
* ubuntu@ip-172-31-26-31:/var/www/html/magento2$ sudo chmod -R  777 /var/www/html/magento2/var/
* ubuntu@ip-172-31-26-31:/var/www/html/magento2$ sudo chmod -R  777 /var/www/html/magento2/pub/
* ubuntu@ip-172-31-26-31:/var/www/html/magento2$ sudo chmod -R  777 /var/www/html/magento2/app/etc/
* ubuntu@ip-172-31-26-31:/var/www/html/magento2$ sudo chmod -R  777 /var/www/html/magento2/generated/
* ubuntu@ip-172-31-26-31:/var/www/html/magento2$


* http://ec2-13-250-104-69.ap-southeast-1.compute.amazonaws.com/magento2/setup

* Your HTTPS Store address:
* https://ec2-13-250-104-69.ap-southeast-1.compute.amazonaws.com/magento2/







* You would get Admin URL not fond 
* Please do as follows 
* f You are using Linux Ubuntu open the following file

* /etc/apache2/sites-enabled/000-default.conf
* add the following code at the top of the file

* <Directory /var/www/>
*     Options Indexes FollowSymLinks MultiViews
*     AllowOverride All
*     Order allow,deny
*     allow from all
* </Directory> 
* restart the apache server by using the following command

* sudo service apache2 restart

* Details 
* https://magento.stackexchange.com/questions/135824/magento-the-requested-url-admin-was-not-found-on-this-server-error








*  Success
* Please keep this information for your records:

* Magento Admin Info:

* Username:
* root
* Email:
* rushikeshnakhate@gmail.com
* Password:
* ******
* Your Store Address:
* http://13.229.249.52/magento2/
* Magento Admin Address:
* http://13.229.249.52/magento2/admin_1hoklu/
* Be sure to bookmark your unique URL and record it offline.
* Encryption Key:
* d31322db5328ce61cdecf9d314ee9447
* Database Info:

* Database Name:
* magento
* Username:
* root
* Password:
* ******
* For security, remove write permissions from these directories: '/var/www/html/magento2/app/etc'

* Launch Magento Admin



























* ========
* http://demo.themefisher.com/themefisher/fame/
* =-======