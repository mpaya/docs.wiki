## Google Drive

There's no official Google Drive Desktop app for Ubuntu. There are multiple options, like Online Accounts on Gnome control center and activating files, or paid options, and `drive`, which reminds me of `git`. I'll try this latest option. 

Official `drive` repo on https://github.com/odeke-em/drive.

### Go language
The Go programming language 1.7.X or higher is required.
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

## add it to PATH on /etc/profile or $HOME/.profile. $GOROOT will be /usr/local/go
echo -e '\n# Go tools\nexport PATH=$PATH:/usr/local/go/bin' >> ~/.profile
source ~/.profile
```
To remove a Go installation, just delete the go directory and the `bin` directory from PATH. 

### Installation of drive
Create installation folder and install `drive` from google
```
## Create directory and set GOPATH to store the code (defaults to $HOME/go)
mkdir $HOME/software/go
cat << ! >> ~/.bashrc

# Directory for Google software
export GOPATH=$HOME/software/go
export PATH=\$GOPATH:\$GOPATH/bin:\$PATH
!
source ~/.bashrc

## Install the latest drive source
go get -u github.com/odeke-em/drive/cmd/drive

```

### Platform-specific packages and automation scripts

Info can be found in [Platform Packages](https://github.com/odeke-em/drive/blob/master/platform_packages.md) and [Scripts for Google Drive](https://git.sdxlive.com/Drive/about/)

### Initializing Google Drive

First, a Google Drive directory needs to be mounted. The first time, authorization from the connecting account will be required.
```
## OAuth2.0 credentials
drive init ~/gdrive
Visit this URL to get an authorization code
https://accounts.google.com/o/oauth2/...
Paste the authorization code: 

cd ~/gdrive
```
### Settings
1. Resource configuration files (.driverc)

They contain arguments to one or more commands of `drive`. They can be set either globally (in your home directory, ~/.driverc) or locally (in the mounted drive dir, ~/my-drive/.driverc).
```
cat << ! >> ~/.driverc
# My global .driverc file
export=doc,pdf
depth=100
no-prompt=true

# For lists
[list]
depth=2
long=true

# For pushes
[push]
verbose=false

# For pulls and pushes
[pull/push]
no-clobber=true
!
```

2. 


### De Initializing.

On the opposite, credentials and configuration can be removed.
```
drive deinit [-no-prompt]
```

