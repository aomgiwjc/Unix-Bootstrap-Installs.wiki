Installing Ubuntu/Debian from Debootstrap for a Basic Install
Initially: May 17, 2021
Latest update: May 31, 2022

Getting Started:
Boot a Debian or Ubuntu live CD.
Type “lsblk” to find your drives and figure out which device you’ll be using Ubuntu on.
Do a ‘sudo apt update’ and ‘sudo apt upgrade’ to be sure you’re in good shape for software.
Hypothetically, everything will be on /dev/sda for our efforts.

Partitioning:
Login to the root live environment command line.
Find your disk targets with lsblk and blkid.
Go into each with fdisk /dev/sdX. (We will use sda for the remainder of the breakdown)
Create three partitions:
A 512M partition with the EFI label.
A 32G (or whatever you feel size it should be) swap partition with the Linux swap label (19).
A third partition taking up the remaining space with a Linux label.
Write the disk with w.
Make the file systems.
mkfs.vfat /dev/sda1.
mkswap /dev/sda2
mkfs.xfs /dev/sda3 (or whatever other disk type you like)
Mount this new environment
mount /dev/sda3 /mnt
mkdir -p /mnt/boot/efi
mount /dev/sda1 /mnt/boot/efi

Installation:
Install debootstrap
apt install debootstrap
Run debootstrap (here, we’re assuming we’re installing Ubuntu 21.04, Hirsute Hippo).
debootstrap hirsute /mnt
Copy the apt sources list.
cp /etc/apt/sources.list /mnt/etc/apt
Edit the apt sources list on /mnt and flag (using #) out the CD-rom entry. Add universe, too, if you’re running Ubuntu.
If the list is too short because you’re on Debian or something, visit the list for Debian [here](https://wiki.debian.org/SourcesList).
Mount the pseudo-filesystems
for dir in sys dev proc; do mount --rbind /$dir /mnt/$dir && mount --make-rslave /mnt/$dir ; done
Note: The long version of this is:
mount --rbind /sys /mnt/sys && mount --make-rslave /mnt/sys
mount --rbind /dev /mnt/dev && mount --make-rslave /mnt/dev
mount --rbind /proc /mnt/proc && mount --make-rslave /mnt/proc
cp /etc/resolv.conf /mnt/etc/
Time to chroot.
chroot /mnt /bin/bash

Getting the System Running
* Update apt. NOTE: Make sure you have the right distro installed. Change ‘bullseye’ to ‘sid’ in /etc/apt/sources.list, for example.
> apt update
* If you used any file system but ext4, install appropriate packages.
* xfs = apt install xfsprogs
* btrfs = apt install btrfs-progs
* Reconfigure the region.
* apt install locales
* dpkg-reconfigure locales
*  Pick our region (en_US.UTF-8 UTF-8)
* Set the root password.
* passwd
* Install a kernel and important software plus important microcode.
* DEBIAN: apt install linux-image-amd64 sudo ntp dhcpcd5 vim intel-microcode mdadm
* UBUNTU: apt install linux-image-generic sudo dhcpcd5 vim intel-microcode build-essential gdm3 gnome-shell-common gnome-terminal human-theme
* Set up fstab
* cp /proc/mounts /etc/fstab
* Remove lines in /etc/fstab that refer to proc, sys, devtmpfs and pts.
* Replace references to /dev/sdXX, /dev/nvmeXnYpZ, etc. with their respective UUID, which can be found by running blkid. [NOTE: PARTUUID is nice, but doesn’t work with Btrfs.]
* Example: UUID=ffe9419a-500c-9c49-816f-41aebf92b55e
* Change the last number in each line to 1 for the / and 2 for the /boot/efi.
* Add ‘tmpfs           /tmp        tmpfs   defaults,nosuid,nodev   0 0’
* Set up hostname
* Set the hostname.
* vi /etc/hostname
* Type the hostname you choose for the box. For this example, we’ll use and type:
* debstrap
* vi /etc/hosts
* Add a new line at the end. Type:
* 127.0.0.1(TAB)localhost
* ::1(TAB)(TAB)localhost
* 127.0.1.1(TAB)debstrap.localdomain(TAB)debstrap
* Set the timezone.
* dpkg-reconfigure tzdata
* Add your main user. VERY IMPORTANT FOR UBUNTU
* useradd -mG sudo aaron
* passwd aaron
* Installing Grub
* Install via apt first.
* apt install grub-efi-amd64
* Install grub now.
* grub-install /dev/sda
* Make sure grub has a source list.
* update-grub
* Enable networking on boot.
* systemctl enable dhcpcd

You are done! Restart!

Now you just need to install X, a login manager, and a DE/WM. If you set up Btrfs, here’s your chance to configure it to work. Continue if you’d like. Don’t forget to systemctl enable --now dhcpcd.


Configuring inside the installed environment
Install xorg and, optionally, nvidia-driver.
Install a login manager and start the service with systemctl. Below, we use sddm.
systemctl enable sddm
If you’re using a DE, install the DE. These usually include their own login managers.
IF DUAL BOOTING: Set Linux’s clock so it uses local time like Windows.
timedatectl set-local-rtc 1 --adjust-system-clock
Use nmtui to manage wifi from the command line.