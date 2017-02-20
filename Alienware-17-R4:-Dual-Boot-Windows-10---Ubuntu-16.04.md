### Setup

* My setup involves 2 separate NVME SSDs for Windows 10 and Ubuntu 16.04.
* Windows 10 is already installed in nvme1.
* nvme0 is an empty NVME SSD and will be dedicated for the Ubuntu installation.

### Prepare the Ubuntu Installer

* Download the latest Ubuntu 16.04 ISO (disk image) here: https://www.ubuntu.com/download/desktop
* I used this utility to create a bootable USB flash drive using the Ubuntu ISO image: https://rufus.akeo.ie/
* At least 2GB storage is required for the bootable USB flash drive.

### Set Boot Mode to AHCI

Default boot mode is RAID. Directly setting boot mode to AHCI in the BIOS will result in Windows 10 boot failure. Follow the steps below to boot in AHCI successfully.

1. Run Command Prompt as Admin.
2. Invoke a Safe Mode boot with the command: `bcdedit /set {current} safeboot minimal`.
3. Restart the PC and enter your BIOS during bootup (F2 key).
4. In tab Advanced change option `SATA Operation` from `RAID` on to `AHCI` mode then go to Exit tab and use Save Changes and Reset.
5. Windows 10 will launch in Safe Mode.
6. Right click the Window icon and select to run the Command Prompt in Admin mode from among the various options.
7. Cancel Safe Mode booting with the command: `bcdedit /deletevalue {current} safeboot`.
8. Restart your PC once more and this time it will boot up normally but with `AHCI` mode activated.

### Disable Secure boot

You need to disable secure boot in order to boot any other OS.

* Enter your BIOS (F2 key on boot)
* Go to Boot tab and change `Secure Boot` option to `Disabled`

### Boot from the USB flash drive with Ubuntu

* Insert the USB flash drive with the Ubuntu ISO.
* Restart your computer and press `F12` to enter boot options.
* Select the USB flash drive and boot from it.
* Ubuntu OS will start. 
* Double check the target drive/SSD where you will be installing Ubuntu. Use the `Search Your Computer` button/icon at the top left corner and type `Disks`. It will show you the available drives. Make sure you know the name of the empty drive where you want to install Ubuntu.

### Install Ubuntu

* Click the `Install Ubuntu` icon on the desktop.
* Do not connect to the internet yet. Do not check the `Download Updates` option.
* Select `Something Else` from the different installation options.
* You should see some partitions like `/dev/nvme0n1`
* Select the empty SSD from the list of drives.
* **DO NOT ACCIDENTALLY SELECT THE SSD WHERE YOU HAVE YOUR WINDOWS 10 INSTALLED. THIS CANNOT BE UNDONE.**
* Click `New Partition Table`
* Select the free space partition which was freshly created and press `+`. Or just double click the `free space`.
* We will allocate at least the amount of RAM (I have 16 GB) of space for a second partition to be used as a `swap`. It is required if you want to be able to suspend Ubuntu.
* My SSD has 256060 MB available. I allocated 237568 on the first partition which leaves about 18000 MB for the `swap` partition. (Doesn't need to be exact)
* Put your amount of MB for it (237568) in Size. Choose `Logical` as Type. Leave Location as `Beginning of this space`. Use as `Ext4`. Mount point as `/`.
* On the left free space, repeat the process but make it of type `swap`.
* You may need to change the Device for boot loader installation to `/dev/nvme0n1`. This will allow you to select an OS to boot from whenever you power on your computer using Ubuntu's boot loader rather than Windows'. You may need to reorder drives in the boot options. I didn't have to do this step since mine was already configured correctly.
* Now you can click `Install Now`.
* Congratulations. You have successfully installed Ubuntu 16.04.

### Notes

* Unlike 14.04, Ubuntu 16.04 already have gparted 0.25 which will allow Ubuntu to detect NVME SSDs.
* Ubuntu 16.04 also has the drivers for WIFI and Ethernet so you're ready to go after installation. No need to install anything else to get the basics running. I did need to fix something about `apt-get`. I will compile all fixes/updates I've done here: https://github.com/stormhart/dev-journal/wiki/Ubuntu-Initial-Setup

**References and Credits:**

* https://www.reddit.com/r/Alienware/comments/5h81q6/dual_boot_windows_10_and_ubuntu_1404_with_cuda_on/
* https://github.com/awesomebytes/alienware15r3_ubuntu14