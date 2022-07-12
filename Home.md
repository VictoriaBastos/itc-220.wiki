```sudo su`
`yum install phpmyadmin mysql httpd php mariadb-server`
`systemctl enable mariadb`
`systemctl enable httpd`
`systemctl start mariadb`
`systemctl start httpd`

`sed -i 's/Require ip 127.0.0.1/Require all granted/' /etc/httpd/conf.d/phpMyAdmin.conf`
`sed -i 's/Allow from 127.0.0.1/Allow from All/' /etc/httpd/conf.d/phpMyAdmin.conf`
`sed -i '/Allow from ::1/d' /etc/httpd/conf.d/phpMyAdmin.conf`
`sed -i '/Require ip ::1/d' /etc/httpd/conf.d/phpMyAdmin.conf`
`systemctl restart httpd`
`mysqladmin -u root password 'banco12345'```


`CREATE TABLE myDabatase;`
`USE myDatabase;`
`CREATE TABLE students (`
    `studentID int NOT NULL AUTO_INCREMENT,`
    `studentName varchar(255),`
    `studentOS varchar(255),`
    `PRIMARY KEY(studentId)`
`);`

`Import foreign key:`
`CREATE TABLE enrollments (`
    `enrollmentID int NOT NULL AUTO_INCREMENT,`
    `grade double,`
    `classID int, //same type of data int`
    `studentID int, //same type of data int`
    `FOREIGN KEY(classID) REFERENCES classes(classID),`
    `FOREIGN KEY(studentsID) REFERENCES students(studentID),`
    `PRIMARY KEY(enrollmentID)`
`);`

`[INSERT](http://34.71.6.178/phpmyadmin/url.php?url=http://dev.mysql.com/doc/refman/5.5/en/insert.html) INTO `simpleDB`.`classes` (`classID`, `className`, `teacherName`, `roomNumber`) [VALUES](http://34.71.6.178/phpmyadmin/url.php?url=http://dev.mysql.com/doc/refman/5.5/en/miscellaneous-functions.html#function_values) (NULL, 'Chemistry', 'Bob', 'IE 222'), (NULL, 'Foreign Affairs', 'Jenny', 'IT 333'), (NULL, 'IT-120', 'Nicole', 'Online'), (NULL, 'History', 'Jim', 'Online'), (NULL, 'Networking', 'Deborah', 'Online');`


`INSERT INTO `simpleDB`.`students` (`studentID`, `studentName`, `studentOS`) VALUES (NULL, 'Cindy', 'Linux'), (NULL, 'Tom', 'Windows'), (NULL, 'Martha', 'Linux'), (NULL, 'Chris', 'Windows'), (NULL, 'Bob', 'Mas OS');`

`[INSERT](http://34.71.6.178/phpmyadmin/url.php?url=http://dev.mysql.com/doc/refman/5.5/en/insert.html) INTO `simpleDB`.`enrollments` (`enrollmentID`, `grade`, `classID`, `studentID`) [VALUES](http://34.71.6.178/phpmyadmin/url.php?url=http://dev.mysql.com/doc/refman/5.5/en/miscellaneous-functions.html#function_values) (NULL, '4.0', '1', '1'), (NULL, '4.0', '1', '2'), (NULL, '4.0', '3', '4'), (NULL, '4.0', '1', '3'), (NULL, '4.0', '2', '3');`

Mission Statement, Mission Objectives

A part of the DB documentationt that tells what the database is suposed to do. Short and straight to the point. 

Lucid Charts Account 

