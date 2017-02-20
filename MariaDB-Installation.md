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
    


**References:**

* http://idroot.net/linux/install-mariadb-ubuntu-16-04/