## Remote Access

https://www.linuxhelp.com/how-to-setup-vnc-server-on-linux-mint-20

https://www.youtube.com/watch?v=qGa94_dUi9I

## Virtual Machines

### VMware - ssh and copy from vm to host:


https://superuser.com/questions/226689/how-can-i-connect-via-ssh-putty-to-my-vmware-machine-ubuntu

```


        In the terminal use command: sudo apt-get install openssh-server

        Switch to bridged networking mode, make that change in the Virtual Machine Control Panel (Edit > Virtual Machine Settings)

        reboot the VM

        Run "ifconfig" command in terminal & get "inet addr" of "eth0"


```

### VMWare (Windows)

https://medium.com/@buildsometech/how-to-install-macos-on-vmware-in-windows-pc-mojave-a79329e057db

Have not tried

### Virtual Box (Windows)

Setup

Get OS: https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/

The password to your VM is "Passw0rd!"

### Linux Mint:

#### HP i3 + W7 VM:

1. Needed to switch off secure boot
2. Needed to fix broken install of virtual box as `sudo modprobe vboxdrv` was not there:
sudo apt-install --reinstall virtualbox-dkms
sudo apt --fix-broken install
- not it still showed LBS server not running but that could be because of secure boot
sudo reboot
3. Needed to switch graphics controller to VBoxSVGA
4. Installed guest CD 
- added it as a optical drive
- added a shared folder that auto-mounted
- that worked easy
5. I tried the `sudo apt-get install mokutil` - asked for pwd and then in reboot also but pwd was not correct?

!!! Make sure usb drive is FAT32 !!!
- use Universal USB Installer or rufus

https://itsfoss.com/guide-install-linux-mint-16-dual-boot-windows/
- quickest setup using  imgburn
https://www.tecmint.com/install-linux-mint-alongside-windows-dual-boot-uefi-mode/
- showed what to do to setup linux/ubuntu

https://fossbytes.com/dual-boot-linux-mint-windows/
- showed bios features

https://itsfoss.com/install-linux-mint-in-virtualbox/

### Ubuntu Virtual Machine:

Shared folder on Windows OS on Ubuntu/Mint OS VM:

Worked on ubuntu machine:
`sudo mount -t vboxsf Vm_Share ~/Desktop/Vm_Share`

https://gist.github.com/estorgio/0c76e29c0439e683caca694f338d4003

Only did the first few steps until 
```
sudo mkdir /media/cdrom
sudo mount -t iso9660 /dev/cdrom /media/cdrom
```
- the last sudo command gave permission error, so I restarted and followed Youtube instructions below:

https://www.youtube.com/watch?v=9-teQnZ8LEY

Other References:
Sharing folder: https://askubuntu.com/questions/890729/this-location-could-not-be-displayed-you-do-not-have-the-permissions-necessary
```
You have to add yourself to the shared folders group in the Ubuntu guest.

sudo adduser $USER vboxsf

Guest OS needs to be restarted after this.
```
https://www.howtogeek.com/189974/how-to-share-your-computers-files-with-a-virtual-machine/

https://helpdeskgeek.com/virtualization/virtualbox-share-folder-host-guest/

### Mount Guest Additions
https://www.youtube.com/watch?v=_GC9gyP_nP4

### Create Shared folder and copy clipboard:
https://www.youtube.com/watch?v=fmjwM2P2cjs


Windows Generic Product Key:

https://winaero.com/generic-key-to-install-windows/

Git Repo:

https://gist.github.com/JayHoltslander/e7de2c19a37b6783b8d9

### Windows 8.1

Product key: https://winaero.com/generic-key-to-install-windows/

Windows 8.1 standard/non-Pro edition:

334NH-RXG76-64THK-C7CKG-D3VPT


### Windows Xp:

https://www.how2shout.com/how-to/how-to-install-windows-xp-iso-on-windows-10-virtualbox.html

Serial: MRX3F-47B9T-2487J-KWKMF-RPWBY

### MacOs: (Worked)

https://www.makeuseof.com/tag/macos-windows-10-virtual-machine/

The first time it run it didnt work, the second time it did

User: macuser

Pwd: user

### Linux Images:

https://techloudgeek.com/download/image/?link=https://dl531.linuxvmimages.com/VirtualBox/U/20.04/Ubuntu_20.04_VB.zip (works, note: pwd = ubuntu, internet 

didnt work - issue with network card)

https://www.osboxes.org/virtualbox-images/ (didnt work)


### Getting Windows 10 OS

https://superuser.com/questions/961322/find-a-windows-10-iso-to-install-it-in-a-virtual-machine

https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/

