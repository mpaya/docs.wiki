On installation of Linux, select 4 primary partitions, 3 will be for Windows and 1 for Linux and any shared directories usable from any OS. 
```
100 Mb for Windows boot
~250 Gb for main Windows
400 Mb for Windows recovery

## The 4th primary partition is divided into logical partitions for Linux and shared Data
~500 Gb for Data shared folder
~30 Gb for root
~500 Mb for boot
~8 Gb for swap
~200 Gb for home
```

## Make bootable media
* From Windows: 
    * Install Rufus, download `.iso` images and burn bootable USB.
* From Linux:
    * Burn single image into USB through command line
    ```bash
    sudo umount /dev/sd<?><?>  
    sudo dd bs=4M if=input.iso of=/dev/sd<?> conv=fdatasync
    ```
    * Installing more than one Linux distributions on a single USB (https://itsfoss.com/multiple-linux-one-usb/). An 8 GB USB key should be enough for three or four Linux distributions. With multibootUSB, several `.iso` images can be burnt on for live sessions. Some extra space can be selected to save changes on USB.

## Installing Linux
(Partly followed https://itsfoss.com/guide-install-linux-mint-16-dual-boot-windows/)

1. Boot from live USB pressing `F10` or `F12` and select `Boot from removable disk`.
2. Start installation on general tabs 
3. Create partitions. Under `Installation type` select `something else`. 
    1. Create the 3 _primary_ **NTFS** partitions for Windows
    2. Linux. Select the remaining free space and add _logical_ partitions with `+`.
          1. `root` partition, of size 10-30 Gb, use as **Ext4** and mount `/`. 
          2. Repeat to mount `boot` on 500 Mb.  
          3. For `swap`, the same 8 Gb as RAM will be selected. 
          4. `home`, also used as **Ext4**, will be larger as needed to store files. 
          5. The remaining is formatted as **NTFS** for shared Data storage.
4. Finish installation wizard.

## Install Windows

On the NTFS partitions specifically created for this OS.

## Recover access to Ubuntu

Instructions followed from http://askubuntu.com/questions/88384/how-can-i-repair-grub-how-to-get-ubuntu-back-after-installing-windows.

1. Boot from the live USB in "Try Ubuntu" mode.
2. Determine the partition number of your main partition with `sudo fdisk -l`, `sudo blkid` or GParted.
```bash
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
```bash
sudo mkdir /mnt/mydir
sudo mount /dev/sda5 /mnt/mydir/
sudo mount /dev/sda6 /mnt/mydir/boot
```

4. Bind mount some other necessary stuff:
```bash
for i in /sys /proc /run /dev; do sudo mount --bind "$i" "/mnt/mydir$i"; done
```
5. If Ubuntu is installed in EFI mode, use `sudo fdisk -l | grep -i efi` or GParted to find your EFI partition. It will have a label of EFI. Mount this partition, replacing `sdXY` with the actual partition number for your system:
```bash
sudo mount /dev/sdXY /mnt/boot/mydir/efi
```
6. `chroot` into your Ubuntu install:
```bash
sudo chroot /mnt/mydir
```
7. reinstall grub:
```bash
grub-install /dev/sda
update-grub

Generating grub configuration file ...
Found linux image: /boot/vmlinuz-3.19.0-32-generic
Found initrd image: /boot/initrd.img-3.19.0-32-generic
Found memtest86+ image: /memtest86+.elf
Found memtest86+ image: /memtest86+.bin
  No volume groups found
Found Windows 10 (loader) on /dev/sda1
Found Windows 10 (loader) on /dev/sda2
done
```
8. If Ubuntu is installed in EFI mode, and EFI partition UUID has changed, you may need to update it in `/etc/fstab`. Compare it:
```bash
blkid | grep -i efi
grep -i efi /etc/fstab
```
If current EFI partition UUID (from `blkid`) differs from the one in `/etc/fstab`, update /etc/fstab with current UUID.

9. If no errors are reported, exit and reboot.
```bash
exit
sudo reboot
```

## Tuning

* To change options, go to `/etc/default/grub`
```
nouveau.modeset=0
GRUB_CMDLINE_LINUX_DEFAULT="nouveau.modeset=0” #change grub settings
```
```bash
sudo update-grub2 #update grub!
sudo reboot #restart
```

Other options are available here: http://ubuntuforums.org/showthread.php?t=1542338

* The default line to run is indicated here:
```
GRUB_DEFAULT=0
```

* Resolutions available to GRUB 2 can be displayed by typing `vbeinfo` in the GRUB 2 command line.
```
#GRUB_GFXMODE=640x480
```

* In `/etc/grub.d`:
    * To make the memtest86+ lines so that they do not display enter:
```bash
sudo chmod -x /etc/grub.d/20_memtest86+
```
    * To make the duplicate windows entries go away:
```bash
sudo chmod -x /etc/grub.d/30_os-prober  #it deleted all windows entries
```

* To make the font size larger and more readable. 
```bash
sudo grub-mkfont --output=/boot/grub/DejaVuSansMono.pf2 \
--size=24 /usr/share/fonts/truetype/ttf-dejavu/DejaVuSansMono.ttf  # Ignore errors

gksu gedit /etc/default/grub  #to add line 
GRUB_FONT=/boot/grub/DejaVuSansMono.pf2

sudo update-grub
```

* Customization of the menu by adding the lines with `gksu gedit /etc/grub.d/40_custom`
```
menuentry "Windows 10" --class windows --class os {
   insmod ntfs
   search --no-floppy --set=root --fs-uuid 806877AC6877A018
   ntldr /bootmgr
}
```
And update with `sudo update-grub`