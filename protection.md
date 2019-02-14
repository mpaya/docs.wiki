
## Installation of ClamAV
https://www.clamav.net/

This antivirus tool seems to be a popular option for Linux systems.
### Installation
```
## If installing from source
wget https://www.clamav.net/downloads/production/clamav-0.101.1.tar.gz
tar xzvf clamav-0.101.1.tar.gz
cd clamav-0.101.1

# Installation w/o privileges
./configure --prefix=~/software/clamav --disable-clamav
make; make install

# Installation w/ privileges
# First, set up environment
sudo apt-get install build-essential
sudo apt-get install openssl libssl-dev libcurl4-openssl-dev zlib1g-dev libpng-dev libxml2-dev libjson-c-dev libbz2-dev libpcre3-dev ncurses-dev
sudo apt-get install libmilter1.0.1 libmilter-dev  # to use clamav-milter 
sudo apt-get valgrind check  # unit testing dependencies

# Installation can be either w/ or w/o privileges
./configure --prefix=`pwd`/install
./configure --prefix=$HOME/clamav --disable-clamav --with-systemdsystemunitdir=no

make -j2
make check
make install

## Preferred option, use system-specific packages
sudo apt-get update
sudo apt-get install clamav
```
Note: using `apt-get`, the Daemon (`clamd`) seems to be excluded from installation.

### Configuration
If installed from source, and before running, clamav should be configured. There are two configuration files, one for `clamscan` and another for `clamd`. A sample is provided.
* Remove the `Example` line
* Uncomment the options to have them enabled
```
cp /usr/local/etc/freshclam.conf.sample /usr/local/etc/freshclam.conf
cp /usr/local/etc/clamd.conf.sample /usr/local/etc/clamd.conf

## after apt-get installation, only freshclam is found
less /usr/share/doc/clamav-freshclam/examples/freshclam.conf.sample
```
* `freschclam.conf` - for configuring the behaviour of the signature database update tool, `freshclam`

For manual installation, they also recommend to create a `clamav` group and user.
```
groupadd clamav
useradd -g clamav -s /bin/false -c "Clam Antivirus" clamav
```
And set user ownership of the database directory.
```
sudo chown -R clamav:clamav /usr/local/share/clamav
```

### Update the database
Before running a scan, the databases have to be downloaded.
* Check if clamav is already running
```
sudo lsof /var/log/clamav/freshclam.log
```
* Option to stop the daemon to run it manually
```
sudo systemctl stop clamav-freshclam.service
```
* Run `freshclam` manually
```
sudo freshclam
```

### Usage
ClamAV provides a simple Scanner, `clamscan`. Here is an example.
```
## General usage
clamscan [options] [file/directory/-]

## example
cd
clamscan \
--recursive=yes \
--infected \
--log=scan.log \
--max-filesize=1048M 
```

To test and manage signatures, the tools `clambc`, `sigtool` and `freshclam` may be used.

