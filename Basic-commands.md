* General system information
```bash
## print hardware, drivers, Xorg, desktop environment, kernel, GCC, processes, memory, etc.
inxi -F

## computer and kernel name or CPU info
uname -a
```

* See info of the installed distro
```bash
## One way is
lsb_release -a

## or
cat /etc/lsb-release 

## More detailed info on
cat /etc/linuxmint/info
```

* See running version of Ubuntu
```bash
cat /etc/upstream-release/lsb-release

## For sub-release, or kernel, use
uname -r
```

* Change basic permissions of files and folders created

There is a process flag in Unix/Linux called `umask`, interpreted as an octal number it says which permissions to take off a newly created file (i.e., `umask 022` subtracts the specified permissions from full `666`, leaving `644` on the new file). This value can be modified on `/etc/profile` or added to `~/.bashrc`.
 ```bash
umask 022
```
It can also be done with POSIX ACLs, using the Default ACL functionality to get and set file access control lists. These services may or may not be activated, which can be done in advance. ACL's and `umask` interact in a way so `umask` will modify permissions on files/folders after creation with applied ACL.
```bash
## see current ACL permissions
getfacl --all-effective /path

## enable ACL support (if not using ext4)
cat /etc/fstab
# root   /    ext3    errors=remount-ro,acl   0  1
mount -oremount /

## set default ACL on selected folder
setfacl -dm u::rwx,g::rwx,o::r /path_to/shared_dir
```

* System update, upgrade and clean all-in-one
```bash
sudo bash -c 'for i in update {,dist-}upgrade auto{remove,clean}; do apt-get $i -y; done'
```

* Modify the shell prompt
```bash
echo -e '\n# Custom shell prompt (default \s-\v\$)\nexport PS1="[\h \W]\$ "' >> ~/.bashrc 
source ~/.bashrc
```