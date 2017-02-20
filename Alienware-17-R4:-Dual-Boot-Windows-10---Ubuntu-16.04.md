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

**References and Credits:**

https://www.reddit.com/r/Alienware/comments/5h81q6/dual_boot_windows_10_and_ubuntu_1404_with_cuda_on/
https://github.com/awesomebytes/alienware15r3_ubuntu14