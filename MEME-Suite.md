http://meme-suite.org/doc/install.html?man_type=web


```bash
## download tarball
cd ~/software
wget http://meme-suite.org/meme-software/5.1.1/meme-5.1.1.tar.gz

## install
tar zxf meme-5.1.1.tar.gz
cd meme-5.1.1
./configure --prefix=$HOME/meme --with-url=http://meme-suite.org/ --enable-build-libxml2 --enable-build-libxslt
make
make test
make install
```

Edit your shell configuration file to add $HOME/meme/bin and $HOME/meme/libexec/meme-5.1.1 to your shell's path. This can often be done by editing the file named .profile to add the following line:
```bash
export PATH=$HOME/meme/bin:$HOME/meme/libexec/meme-5.1.1:$PATH
```

`Makefile:1223: recipe for target 'test' failed`. I'll be using the web service in the meantime.

http://meme-suite.org/index.html

