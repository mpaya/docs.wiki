http://meme-suite.org/doc/install.html?man_type=web

## Download
```bash
## download tarball
cd ~/software
wget http://meme-suite.org/meme-software/5.1.1/meme-5.1.1.tar.gz

## decompress
tar zxf meme-5.1.1.tar.gz
cd meme-5.1.1
```

## Prerequisites
http://meme-suite.org/doc/install.html?man_type=web#prerequisite

### Perl
Check and install missing dependencies.
```bash
## Check
cd scripts
perl dependencies.pl
        
## install as needed
sudo cpan File::Which
```

### Python (version 2.7.x or 3.x)
Check the installation.

### zlib
```bash
sudo apt-get install zlib1g-dev
```

### Ghostscript
Just in case, reinstall with shared library ([source](http://www.linuxfromscratch.org/blfs/view/svn/pst/gs.html)).
```bash
https://github.com/ArtifexSoftware/ghostpdl-downloads/releases/download/gs950/ghostscript-9.50.tar.xz
tar xf ghostscript-9.50.tar.xz
cd ghostscript-9.50/

## compile ghostscript
./configure --prefix=/usr           \
            --disable-compile-inits \
            --enable-dynamic        \
            --with-system-libtiff
make
make so  ## compile shared library, needed by ImageMagick

## as root
make install
make soinstall &&
install -v -m644 base/*.h /usr/include/ghostscript &&
ln -sfvn ghostscript /usr/include/ps
```

On Ubuntu, ImageMagick may be used to handle images. 
```bash
## check if there is a previous installation
identify -version

## install if needed
cd ~/software
wget https://imagemagick.org/download/ImageMagick.tar.gz
tar xvzf ImageMagick.tar.gz
cd ImageMagick-*/

## configure
./configure   # simple
./configure --with-modules --enable-shared --with-perl --with-gslib  # advanced

## install dependencies (if errors)
sudo apt-get install -y libltdl-dev

## install ImageMagick
make
sudo make install

## check installation
make check
```

Not sure on how this installation worked, there are 3 FAILs on the check. 

From another [source](https://stackoverflow.com/questions/42928765/convertnot-authorized-aaaa-error-constitute-c-readimage-453), to fix a bug that affects MEME, do a modification on file `/etc/ImageMagick-6/policy.xml`.

change line
```
<policy domain="coder" rights="none" pattern="EPS" />
```
to
```
<policy domain="coder" rights="read|write" pattern="EPS" />
```
and add
```
<policy domain="coder" rights="read|write" pattern="PNG" />
<policy domain="coder" rights="read|write" pattern="LABEL" />
```
The label may be for pdf, but with this configuration it works on meme-chip.

## Installation of MEME
```bash
cd ~/software/meme-5.1.1

## indicate installation prefix and optionally python path
./configure \
   --prefix=$HOME/software/meme-5.1.1 \
   --with-url=http://meme-suite.org/ \
   --enable-build-libxml2 \
   --enable-build-libxslt

make
make test
make install
```
Logs from tests can be checked at `tests/scripts`.

Then make sure that the following two directories are added to
  your PATH variable:
```bash
        $HOME/software/meme-5.1.1/bin
        $HOME/software/meme-5.1.1/libexec/meme-5.1.1
```
  This can often be done by editing the file named `.profile`:
```bash
echo -e "\nexport PATH=$HOME/software/meme-5.1.1/bin:$HOME/software/meme-5.1.1/libexec/meme-5.1.1:\$PATH" >> ~/.profile
source ~/.profile
```

Installation successful!!

http://meme-suite.org/index.html

## Download databases
To use some tools, databases are required.
```bash
cd ~/software/meme-5.1.1/
wget http://meme-suite.org/meme-software/Databases/motifs/motif_databases.12.19.tgz
tar xzf motif_databases.12.19.tgz
```
