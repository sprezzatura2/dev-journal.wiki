## Android SDK Installation on Ubuntu 16.04

Open sources.list

`sudo gedit /etc/apt/sources.list`

If universe is not included then modify the file so that it does.

`deb http://us.archive.ubuntu.com/ubuntu xenial main universe`

After any changes you should run this command to update your system.

`sudo apt-get update`

Install the Android SDK.

`sudo apt-get install android-sdk`

### Reference:

http://installion.co.uk/ubuntu/xenial/universe/a/android-sdk/install/index.html