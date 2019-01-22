## Google Drive

There's no official Google Drive Desktop app for Ubuntu. There are multiple options, like Online Accounts on Gnome control center and activating files, or paid options, and `drive`, which reminds me of `git`. I'll try this latest option. 

Official `drive` repo on https://github.com/odeke-em/drive.

1. The Go programming language 1.7.X or higher is required.
Either a binary release or source code can be downloaded (https://golang.org/dl/). They prepared binaries for different architectures. 
```
## check my architecture
uname -m
x86_64

## download the corresponding binary
my_go="go1.11.4.linux-amd64.tar.gz"
cd ~/software/
wget https://dl.google.com/go/$my_go

## verify data integrity
echo "fb26c30e6a04ad937bbc657a1b5bba92f80096af1e8ee6da6430c045a8db3a5b $my_go" | sha256sum --check -
go1.11.4.linux-amd64.tar.gz: OK
```

Following instructions, it is installed in `/usr/local` to create a go tree (run as root or add `sudo`). However, I would have left it on software (computer not shared).
```
## extract the archive
tar -C /usr/local -xzf $my_go

## add it to PATH on /etc/profile or $HOME/.profile
echo -e '\n# Go tools\nexport PATH=$PATH:/usr/local/go/bin' >> ~/.profile
source ~/.profile
```
To remove a Go installation, just delete the go directory and the `bin` directory from PATH. 


