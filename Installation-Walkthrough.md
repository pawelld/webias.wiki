**Download WeBIAS from the Python Package Index**

```
$ sudo easy_install webias
Searching for webias
Best match: WeBIAS 1.0.0
Processing WeBIAS-1.0.0-py2.7.egg
Adding WeBIAS 1.0.0 to easy-install.pth file
Installing webias-createsource script to /usr/local/bin
Installing webias-createdir script to /usr/local/bin
Installing webiasd script to /usr/local/bin
Installing webiasschedd script to /usr/local/bin

Using /usr/local/lib/python2.7/dist-packages/WeBIAS-1.0.0-py2.7.egg
Processing dependencies for webias
Finished processing dependencies for webias
```

**Connect to MySQL server**

```
$ sudo mysql -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 40
Server version: 5.5.44-0ubuntu0.14.04.1 (Ubuntu)

Copyright (c) 2000, 2015, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 
```
Type the following commands into the mysql command line to create WeBIAS database and user:
```
mysql> CREATE DATABASE WeBIAS; 
Query OK, 1 row affected (0.78 sec) 

mysql> CREATE USER WeBIAS@localhost; 
Query OK, 0 rows affected (0.00 sec) 

mysql> GRANT ALL PRIVILEGES ON WeBIAS.* TO WeBIAS@localhost; 
Query OK, 0 rows affected (0.01 sec) 

mysql> SET PASSWORD FOR WeBIAS@localhost = PASSWORD('XXX'); 
Query OK, 0 rows affected (0.00 sec)
```

Exit mysql commandline

```
mysql> exit;
Bye
```
Create WeBIAS server directory using `webias-createdir` command.

```
$ sudo webias-createdir /var/webias/my_server
```

Change into conf subdirectory in the created WeBIAS directory and use your preferred editor (e.g. VIM) to edit `config.ini` configuration file.

```
$ cd /var/webias/my_server/conf/
$ sudo vim config.ini
```
