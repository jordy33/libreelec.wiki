Welcome to the libreelec wiki!
Update the OS
```
sudo apt update && sudo apt upgrade
```
Install basic dependencies
```
sudo apt install gcc make git unzip wget xz-utils
```
Configure git
```
git config --global user.email "your@email.com"
git config --global user.name "yourusername"
```
Clone the LibreELEC build system
```
cd ~
git clone https://github.com/LibreELEC/LibreELEC.tv.git
```
This creates a new LibreELEC.tv folder in your home folder. The LibreELEC.tv folder is the root folder of the build system. Switch to this folder:
```
cd ~/LibreELEC.tv
```

Set the LibreELEC version to compile
```
git checkout 9.0.2
```
Choose the PROJECT and ARCH to compile for raspberry pi3
```
PROJECT=RPi DEVICE=RPi2 ARCH=arm
```
Download package source code
```
PROJECT=Generic ARCH=x86_64 tools/download-tool
```
Build Kernel & compile
```
PROJECT=RPi DEVICE=RPi2 ARCH=arm ./scripts/build linux
PROJECT=RPi DEVICE=RPi2 ARCH=arm make
```
Replace stv0900.ko with modified file
```
find . -name "*.ko"
find . -name "stv*.ko"

```
Start compiling
Run this section as a normal user (not as root user or with using sudo)

In the example below we are compiling the Generic PROJECT for the x86_64 ARCH. Appending “make image” will generate an .img.gz file that can be written to USB/SD card media to create a new installation, and a .tar file for updating an existing installation.
```
PROJECT=RPi DEVICE=RPi2 ARCH=arm make image
```
