# Installing anaconda

```bash
cd ~/software

wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh
bash Anaconda3-5.2.0-Linux-x86_64.sh
## set location to ~/software/anaconda3 

## have location by default in PATH
echo 'export PATH=/home/bioinfo5/software/anaconda3/bin:$PATH' >> .bashrc

## Similar for python2
wget https://repo.anaconda.com/archive/Anaconda2-5.2.0-Linux-x86_64.sh

conda update conda
```

### manage packages
#### List packages
```bash
## see all packages
conda list

## see conda packages
conda list | grep -vE "pypi|py36"

## list pip-installed packages
pip list
```

#### See outdated packages
```bash
pip list --outdated
```
To upgrade single or all packages.
```bash
## For all packages
for pkg in $(pip list --outdated | sed 's; \+;\t;g' | cut -f1 | sed 1,2d); do pip install --upgrade $pkg; done

## For specific packages, e.g. pip
pip install --upgrade pip

## Interactive mode with pip-review
pip install pip-review
pip-review --local --interactive
```
