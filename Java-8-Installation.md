## Java 8 JDK Installation

* As root, go to this folder: `/etc/apt/sources.list.d`
* Locate this file: `webupd8team-java.list` and delete it.
* Execute `sudo apt-get update` for the system to remove any reference to that update server.
* Execute `add-apt-repository ppa:webupd8team/java` to add the correct ppa to your system.
* Execute `sudo apt-get update` again and you should be able to install everything correctly.
* Execute `sudo apt-get install oracle-java8-set-default`


**References:**

* http://askubuntu.com/questions/790671/oracle-java8-installer-no-installation-candidate