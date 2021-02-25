> # Installing on Ubuntu 20.04

> ## Installing Dependencies

### Installing MYSQL 8
If you have not installed MYSQL 9 yet please follow below instructions. If you have already installed MYSQL 8 please skip to setting up MYSQL 8

1. We need to install wget by running

`sudo apt-get wget`

2. Now we need to pull MYSQL by running 

`wget https://dev.mysql.com/get/mysql-apt-config_0.8.16-1_all.deb`

3. Now we need to install MYSQL 8

`sudo dpkg -i mysql-apt-config_0.8.16-1_all.deb`

4. You should be brought up with a windows showing a GUI installer. Click on the default MYSQL 8 and hit ok or return

5. Then select MYSQL 8

6. You will be brough to a window that will say pick Secure Password (recommmneded) retain old.


**VERY IMPORTANT:**
**DO NOT SELECT THE RECOMMENDED (I WAS TRYING TO FIGURE OUT FOR OVER 3 DAYS WHY MYSQL 8 WAS NOT WORKING CORRECTLY)**
**SELECT RETAIN OLD MYDQL 5.X OR YOU WONT BE ABLE TO LOGIN TO MYSQL8 UNDER ANY USER.**)


7. Next update the repos.
 
`sudo apt-get update`

8. Now you have to make sure everything matches up.

`sudo apt-cache policy mysql-server`

It should look like this

```
mysql-server:
  Installed: (none)
  Candidate: 8.0.23-1ubuntu20.04
  Version table:
     8.0.23-1ubuntu20.04 500
        500 http://repo.mysql.com/apt/ubuntu focal/mysql-8.0 amd64 Packages
     8.0.23-0ubuntu0.20.04.1 500
        500 http://archive.ubuntu.com/ubuntu focal-updates/main amd64 Packages
        500 http://archive.ubuntu.com/ubuntu focal-updates/main i386 Packages
        500 http://security.ubuntu.com/ubuntu focal-security/main amd64 Packages
        500 http://security.ubuntu.com/ubuntu focal-security/main i386 Packages
        500 http://mirror.hetzner.de/ubuntu/packages focal-updates/main amd64 Packages
        500 http://mirror.hetzner.de/ubuntu/packages focal-updates/main i386 Packages
        500 http://mirror.hetzner.de/ubuntu/packages focal-security/main amd64 Packages
        500 http://mirror.hetzner.de/ubuntu/packages focal-security/main i386 Packages
     8.0.19-0ubuntu5 500
        500 http://archive.ubuntu.com/ubuntu focal/main amd64 Packages
        500 http://archive.ubuntu.com/ubuntu focal/main i386 Packages
        500 http://mirror.hetzner.de/ubuntu/packages focal/main amd64 Packages
        500 http://mirror.hetzner.de/ubuntu/packages focal/main i386 Packages
```

9. Now install MYSQL 8
`sudo apt install mysql-client mysql-community-server mysql-server`
10. Type Y for all the prompts and type whatever password you would like and will remember for your mysql root user
11. Now setup your root user and password.

`sudo mysql_secure_installation`

Follow the below prompts exactly:

```
Enter current password for root (enter for none): <Enter password>
VALIDATE PASSWORD PLUGIN can be used to test passwords 
and improve security. It checks the strength of password 
and allows the users to set only those passwords which are 
secure enough. Would you like to setup VALIDATE PASSWORD plugin? 

Press y|Y for Yes, any other key for No: Y 
```
```
There are three levels of password validation policy: 

LOW    Length >= 8 
MEDIUM Length >= 8, numeric, mixed case, and special characters 
STRONG Length >= 8, numeric, mixed case, special characters and dictionary                  file 

Please enter 0 = LOW, 1 = MEDIUM and 2 = STRONG: 1 
ENTER: 0
password: <Your-Password>
```
```
Estimated strength of the password: 25  
Change the password for root ? ((Press y|Y for Yes, any other key for No) : d
```
```
Remove anonymous users? [Y/n] Y `
Disallow root login remotely? [Y/n] Y 
Remove test database and access to it? [Y/n] Y 
Reload privilege tables now? [Y/n] Y 
Thanks for using MariaDB!
```
12. Now clear the old session by

`clear`

13. Login to MYSQL

`mysql -u root -p`

14. Check the version

`SELECT VERSION();`

```
+-----------+
| VERSION() |
+-----------+
| 8.0.23    |
+-----------+
1 row in set (0.00 sec)
```

> ## Configuring MYSQL 8


> ### Setting up MYSQL 8 Database and Users

1. Create your user for localhost

**IMPORTANT: DO NOT USE !,?.#$%^&*`**

`CREATE USER 'demonwarrior'@'%' IDENTIFIED BY 'Passsword';`

2. Next we need to grant all privelages on the new user.

`GRANT ALL PRIVILEGES ON * . * TO 'demonwarrior'@'%';`

3. Now flush the privelaged

`FLUSH PRIVILEGES;`

4. Exit MYSQL8

`exit`

> ### Creating and Setting Up Database
1. Connect to MYSQL 8
`mysql -u root -p`
Enter password:
2. Create MYSQL 8 Database
`CREATE DATABASE photoview;`
3. Now check to make sure it is correctly installed.
`SHOW DATABASES;`
4. Granting Permissions of MYSQL Database
`GRANT ALL PRIVILEGES ON photoview.* TO 'demonwarrior'@'localhost';`
5. Exit out of MYSQL
`EXIT;`

All Done Now go to Installing and Setting up Photoview Document
