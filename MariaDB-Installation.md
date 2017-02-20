### Maria DB Server

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install mariadb-server

### Maria DB 10.x

    sudo apt-get install software-properties-common
    sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8
    sudo add-apt-repository 'deb [arch=amd64,i386,ppc64el] http://ftp.utexas.edu/mariadb/repo/10.1/ubuntu xenial main'
    sudo apt-get update
    sudo apt-get install mariadb-server
    sudo systemctl start mariadb
    sudo systemctl status mariadb
    sudo mysql_secure_installation
    
### Maria DB 10.x: Fixing mysql "ERROR 1524 (HY000): Plugin 'unix_socket' is not loaded"

The "unix_socket" has been called by mysql authentication process (maybe related to a partial migration of database to mariadb, now removed). To get all stuff back working go su:

    sudo su

then follow:

    /etc/init.d/mysql stop
    mysqld_safe --skip-grant-tables &
    mysql -uroot

This will completely stop mysql, bypass user authentication (no password needed) and connect to mysql with user "root".

Now, in mysql console, go using mysql administrative db:

    use mysql;

To reset root password to mynewpassword (change it at your wish), just to be sure of it:

    update user set password=PASSWORD("mynewpassword") where User='root';

And this one will overwrite authentication method, remove the unix_socket request (and everything else), restoring a normal and working password method:

    update user set plugin="mysql_native_password";

Exit mysql console:

    quit;

Stop and start everything related to mysql:

    /etc/init.d/mysql stop
    kill -9 $(pgrep mysql)
    /etc/init.d/mysql start

Don't forget to exit the su mode.

Now mySQL server is up and running. You can login it with root:

    mysql -u root -p

**References:**

* http://idroot.net/linux/install-mariadb-ubuntu-16-04/
* http://askubuntu.com/questions/705458/ubuntu-15-10-mysql-error-1524-unix-socket