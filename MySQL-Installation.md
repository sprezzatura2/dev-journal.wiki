### MySQL Server

    sudo apt-get update
    sudo apt-get install mysql-server
    sudo mysql_secure_installation

### MySQL Client
    
    sudo apt-get install mysql-client

* Installing mysql client will allow you to use `mysql.server` commands, etc.

### Create a new user and grant permissions

    CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
    GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';

### Create database

    CREATE DATABASE dbname CHARACTER SET utf8;

* This will allow you to use longer keys. Otherwise, this error will occur if keys are too long:
    
    `key was too long; max key length is 767 bytes`

**References:**

* https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-16-04
* https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql