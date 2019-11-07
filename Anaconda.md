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

## Environments
Environments may be used to install different packages with their respective requirements without getting conflict due to versions. Two ways of creating an environment, one using a `.yml` configurantion file and another specifying whatever needed on the command line. Here is a small example.

environment.yml
```bash
name: manorm
channels:
 - defaults
 - conda-forge
 - bioconda
dependencies:
 - python=3.6.6
 - openssl=1.0.2p=h14c3975_1002
prefix: /home/otras/ini/pcl/store/software/anaconda3/envs/manorm
```


```bash
# commands from https://towardsdatascience.com/getting-started-with-python-environments-using-conda-32e9f2779307
conda create --name manorm python=3.7 -y
conda info --envs
source activate manorm  # with older python, conda activate
source deactivate
conda env update –f environment.yml –n manorm
conda remove --name manorm --all

# after running conda init, PATH has changed and conda is activated 
# https://stackoverflow.com/questions/54429210/how-do-i-prevent-conda-from-activating-the-base-environment-by-default
conda config --describe
conda config --set auto_activate_base false
```

#### Adding channels to default config
```bash
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```
