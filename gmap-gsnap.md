
Download and extract
```bash
vers="2019-03-04"
cd ~/software && wget http://research-pub.gene.com/gmap/src/gmap-gsnap-"$vers".tar.gz
tar xzf gmap-gsnap-"$vers".tar.gz
cd gmap-"$vers"/
```
Install
```bash
## short command
./configure && make && make install

## customized
./configure --prefix=~/software/gmap-2019-03-04
make
make check  # optional
make install
```

Cleanup
```bash
## remove the program binaries and object files
make clean

## also remove files created by ./configure
make distclean

## remove the installed files (not on all software)
make uninstall
```
