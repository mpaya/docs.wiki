### Installation of Java 11 in Linux Mint

Followed instructions from [Linux Uprising](https://www.linuxuprising.com/2019/04/install-latest-openjdk-12-11-or-8-in.html) to install Zulu OpenJDK builds. Oracle has forced registration to download Java, but Zulu allows installation of a JDK freely.

```bash
## add key
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 0xB1998361219BD9C9

## add repository
sudo apt-add-repository 'deb http://repos.azulsystems.com/ubuntu stable main'

sudo apt update

## install
sudo apt install zulu-11
```


### Check and modify default java version
```bash
## see current versions
update-alternatives --list java
update-alternatives --list javac

#3 configure versions
sudo update-alternatives --config java
```
