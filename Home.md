``sudo su
yum install phpmyadmin mysql httpd php mariadb-server
systemctl enable mariadb
systemctl enable httpd
systemctl start mariadb
systemctl start httpd

sed -i 's/Require ip 127.0.0.1/Require all granted/' /etc/httpd/conf.d/phpMyAdmin.conf
sed -i 's/Allow from 127.0.0.1/Allow from All/' /etc/httpd/conf.d/phpMyAdmin.conf
sed -i '/Allow from ::1/d' /etc/httpd/conf.d/phpMyAdmin.conf
sed -i '/Require ip ::1/d' /etc/httpd/conf.d/phpMyAdmin.conf
systemctl restart httpd
mysqladmin -u root password 'banco12345'``