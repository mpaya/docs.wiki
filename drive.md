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
Here, symlinks can be used to indicate what files or directories to upload.
```
ln -s ../software .
drive push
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

2. Excluding and Including Objects

`drive` allows you to specify a '.driveignore' file similar to your .gitignore, in the root directory of the mounted drive.
```
cat << $ >> .driveignore
# My drive ignore file
\.gd$
\.so$
\.swp$
$
```
Cases can be specified to override the ignore action.
```
cat << $ >> .driveignore
^\.
!^\.bashrc # .bashrc files won't be ignored
_export$ # _export files are to be ignored
!must_export$ # the exception to the clause anything with "must_export"$ won't be ignored
$
```

3. Pulling

The `pull` command downloads data that does not exist locally but does remotely on Google drive, and may delete local data that is not present on Google Drive. 
```
## pull all files from current path
drive pull

## pull and decrypt your data that is stored encrypted
drive pull -decryption-password '$JiME5Umf' influx.txt

## Pulling by matches
cd ~/myDrive/content/2015
drive pull -matches vines doc

## force download from paths with no changes
drive pull -force

## pull specific files or directories
drive pull photos/img001.png docs

## pull content up to a desired depth
drive pull -depth 2 heavy-files summaries

## Traverse deep to infinity and beyond
drive pull -depth -1 all-my-files
```
Other options include `-id`, `-starred`, `-files`, `-directories`, `-ignore-checksum`, `-piped`, etc. For Google Docs documents, `-export pdf,rtf,docx,txt` can specify the format of the exported file; `-explicitly-export` can be used instead of `-force`. The default export directory is `\_exports`, and can be changed with `-exports-dir` and all files into a same folder with `-same-exports-dir`. Many formats are supported.

4. Pushing

The `push` command uploads data to Google Drive to mirror data stored locally. It has similar options as `pull` to specify depth or paths to upload. Traversing symlinks has been added for consistency with Drive.
```
##  push all of the files from the current path
drive push

## push specific files or directories
drive push software/ igv/

## select where some path will be stored in Drive
drive push -destination Desktop/UPM commands.txt galaxy/

## enable checksum verification during a push
drive push -ignore-checksum=false

## encrypt data remotely
drive push -encryption-password '$JiME5Umf' influx.txt

## piped backup of the current working directory
tar czf - . | drive push -piped backup-$(date +"%m-%d-%Y-"%T"").tar.gz
```
Other options are `-fix-clashes` to allow auto-renaming, `-ignore-name-clashes` to prevent aborting by clashes, `-ignore-conflict` to disable safety warning if data could be lost, `-no-clobber` to get changes that won't overwrite anything, `-quiet` or `-no-prompt` to push without user input. `-convert` to convert a file to Google Docs format, etc.

### Working with restricted folders

`drive` does not work with `sudo`, so logging as root would do the trick.
```
cd ~/gdrive
sudo su   # type password

## The environment has to be loaded manually. 
# On .profile, an absolute path is specified, it can be sourced
source ../.profile
# On .bash_rc, the path is relative to $HOME, which has changed
export GOPATH=../software/go
export PATH=$GOPATH:$GOPATH/bin:$PATH
```

### De Initializing.

On the opposite, credentials and configuration can be removed.
```
drive deinit [-no-prompt]
```
