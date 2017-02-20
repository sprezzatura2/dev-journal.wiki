# Using Intellij in Ubuntu

* Download and unpack the .tar.gz archive into any directory within your home directory.
* Run idea.sh from the `bin` directory: `./idea.sh`
* When starting Intellij for the first time, it will ask you to:
  * Create a desktop shortcut or application launcher
  * Remove the built-in plugins
  * Add new plugins like a plugin for Scala support
* Before you can import a Scala project, `Configure -> Project Defaults -> Project Structure` and assign the JDK


**References:**

* https://www.jetbrains.com/help/idea/2016.2/installing-and-launching.html#d1877703e43
* http://stackoverflow.com/questions/25201365/whats-the-reason-for-errorcannot-determine-java-vm-executable-in-selected-jdk