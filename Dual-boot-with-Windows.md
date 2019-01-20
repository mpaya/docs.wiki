On installation of Linux, select 4 primary partitions, 3 will be for Windows and 1 for Linux and any shared directories usable from any OS. 
```
100 Mb for Windows boot
~250 Gb for main Windows
400 Mb for Windows recovery

## The rest is divided in logical units for Linux and shared Data
500 Gb for Data shared folder
30 Gb for root
8 Gb for swap
200 Gb for home
```


## Installing Linux
1. Boot from live USB pressing `F10` or `F12` and select `Boot from removable disk`.
2. Start installation on general tabs 
3. Create partitions. Under `Installation type` select `something else`. Selected the free space, add with `+` a `root` logical partition, of size 10-30 Gb, use as Ext4 and mount `/`. 

## Recover access to Ubuntu

Instructions followed from http://askubuntu.com/questions/88384/how-can-i-repair-grub-how-to-get-ubuntu-back-after-installing-windows.

1. Boot from the live USB in "Try Ubuntu" mode.
2. Determine the partition number of your main partition with `sudo fdisk -l`, `sudo blkid` or GParted.
```
sudo fdisk -l
Disk /dev/sda: 931.5 GiB, 1000204886016 bytes, 1953525168 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: dos
Disk identifier: 0x60e0cd16

Device     Boot     Start        End    Sectors   Size Id Type
/dev/sda1  *         2048     206847     204800   100M  7 HPFS/NTFS/exFAT
/dev/sda2          206848  457076735  456869888 217.9G  7 HPFS/NTFS/exFAT
/dev/sda3       457076736  457998335     921600   450M  7 HPFS/NTFS/exFAT
/dev/sda4       457998336 1953523711 1495525376 713.1G  f W95 Ext'd (LBA)
/dev/sda5       458000384  516591615   58591232    28G 83 Linux
/dev/sda6       516593664  517568511     974848   476M 83 Linux
/dev/sda7       517570560  533192703   15622144   7.5G 82 Linux swap / Solaris
/dev/sda8       533194752  923817983  390623232 186.3G 83 Linux
/dev/sda9       923820032 1953521663 1029701632   491G  7 HPFS/NTFS/exFAT
```

3. Mount your partition. If you have a separate `/boot`, `/var` or `/usr` partitions, repeat `mount`.
```
sudo mkdir /mnt/mydir
sudo mount /dev/sda5 /mnt/mydir/
sudo mount /dev/sda6 /mnt/mydir/boot
```

mint@mint ~ $ for i in /sys /proc /run /dev; do sudo mount --bind "$i" "/mnt/mydir$i"; done
mint@mint ~ $ sudo chroot /mnt/mydir
mint / # grub-install /dev/sda
Installing for i386-pc platform.
Installation finished. No error reported.
mint / # update-grub
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-3.19.0-32-generic
Found initrd image: /boot/initrd.img-3.19.0-32-generic
Found memtest86+ image: /memtest86+.elf
Found memtest86+ image: /memtest86+.bin
  No volume groups found
Found Windows 10 (loader) on /dev/sda1
Found Windows 10 (loader) on /dev/sda2
done
mint / # exit
exit
mint@mint ~ $ sudo reboot

to change options, go to /etc/default/grub
nouveau.modeset=0
GRUB_CMDLINE_LINUX_DEFAULT="nouveau.modeset=0” #change grub settings
sudo update-grub2 #update grub!
sudo reboot #restart

Other options are available here:
http://ubuntuforums.org/showthread.php?t=1542338

The default line to run is indicated here:
GRUB_DEFAULT=0

Resolutions available to GRUB 2 can be displayed by typing vbeinfo in the GRUB 2 command line.
#GRUB_GFXMODE=640x480

In /etc/grub.d:
To make the memtest86+ lines so that they do not display enter:
sudo chmod -x /etc/grub.d/20_memtest86+
To make the duplicate windows entries go away:
sudo chmod -x /etc/grub.d/30_os-prober  #it deleted all windows entries

To make the font larger and more readable. 
sudo grub-mkfont --output=/boot/grub/DejaVuSansMono.pf2 \
--size=24 /usr/share/fonts/truetype/ttf-dejavu/DejaVuSansMono.ttf  # Ignore errors
gksu gedit /etc/default/grub  #to add line 
GRUB_FONT=/boot/grub/DejaVuSansMono.pf2
sudo update-grub

I'm going to try to customize the menu by editing 40_custom
gksu gedit /etc/grub.d/40_custom
Then adding lines:

menuentry "Windows 10" --class windows --class os {
   insmod ntfs
   search --no-floppy --set=root --fs-uuid 806877AC6877A018
   ntldr /bootmgr
}

sudo update-grub