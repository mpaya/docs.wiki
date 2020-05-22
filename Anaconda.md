# Installing anaconda

```bash
cd ~/software

wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh
bash Anaconda3-5.2.0-Linux-x86_64.sh
## set location to ~/software/anaconda3 

## have location by default in PATH
echo 'export PATH=/home/$USER/software/anaconda3/bin:$PATH' >> .bashrc

## Similar for python2
wget https://repo.anaconda.com/archive/Anaconda2-5.2.0-Linux-x86_64.sh

conda update conda
```

### Manage packages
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
Environments may be used to install different packages with their respective requirements without getting conflict due to versions. Two ways of creating an environment, one using a `.yml` configuration file and another specifying whatever needed on the command line. Here is a small example.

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
 - manorm=1.2
prefix: /home/user/software/anaconda3/envs/manorm
```


```bash
# create and see your environments
# dependencies may be specified on the command line or in a file
conda create --name gat python=2.7.3 cython=0.25.2 numpy=1.15.4 gat=1.2.2 -y
conda env create -f environment.yml –n manorm
conda info --envs  # also 'conda env list'

# channels may be added to anaconda so it doesn't need to be specified with 'conda create'
anaconda_dir=~/software/anaconda3
if [[ -z $($anaconda_dir/bin/conda config --show | grep bioconda) ]]
then
    $anaconda_dir/bin/conda config --add channels bioconda
fi

# upon creation of the environment, conda will tell how to activate it
conda activate gat  # sometimes the command is source activate
conda deactivate

# if there's error on activation, these are possible fixes
# note: profile.d/conda.sh might be in different location within conda installation
source $anaconda_dir/etc/profile.d/conda.sh
conda activate $anaconda_dir/envs/manorm

# management of the environment
conda env update –f environment.yml –n manorm
conda remove --name manorm --all

# after running 'conda init' for the first time, PATH is changed and conda is activated by default 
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
More info on environments:
* https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html
* https://towardsdatascience.com/getting-started-with-python-environments-using-conda-32e9f2779307

