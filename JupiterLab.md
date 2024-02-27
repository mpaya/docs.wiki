# Installation
## New installation
JupyterLab is installed over an existing Anaconda3 installation.

```bash
## prepare environment
echo 'export PATH=$HOME/software/anaconda3/bin:$PATH' >> ~/.bashrc 
source ~/.bashrc 
```

Then, it is simply installed using conda
```bash
conda install -c conda-forge jupyterlab
```
## Run Jupyter
Running the lab or the notebook are simple commands.
```bash
jupyter lab

jupyter notebook
```

### Manage jupyter servers
Once launched, we can retrieve the token listing the running server. To terminate this, usually use `^C`.
```
## Find running jupyter servers
jupyter notebook list

## Kill jupyter from command line
kill $(pgrep jupyter)
jupyter notebook stop
```

## Running from a remote server
JupyterLab can be run from a remote server. Instructions followed from [https://ljvmiranda921.github.io/notebook/2018/01/31/running-a-jupyter-notebook/](https://ljvmiranda921.github.io/notebook/2018/01/31/running-a-jupyter-notebook/)

```bash
# Option 1: open directly on a remote server.
## From your computer, open a tunnel. 1221 is an example port, it can be modified. 
ssh -N -f -L localhost:1221:localhost:8888 YOUR_USER@HOST

## Login to the remote machine and run jupyter
ssh YOUR_USER@HOST
jupyter lab --no-browser --port=8888

## There will be a link with a token, copy it on your browser and change the port accordingly.
http://localhost:1221...token...

## To close the connection
# remote server, close jupyter and logout
CTRL + C, then Y
logout
# local machine, kill the tunnel on htop or:
sudo netstat -lpn | grep :1221 && kill PID

# Option 2: run inside a job in a HPC cluster
## This example uses an interactive job and does not change the port (may clash with local instance)
srun --nodes=1 --ntasks-per-node=1 --mem=100G --time=36:00:00 --pty bash -i
conda activate base
jupyter lab --no-browser  --ip "*"

## check the computation node of the job and open the tunnel
ssh -N -f -L localhost:8888:REMOTE_NODE:8888 YOUR_USER@HOST

```
Example to run jupyter on a batch job from https://towardsdatascience.com/how-to-connect-to-jupyterlab-remotely-9180b57c45bb
```bash
#!/bin/bash
# launch jupyter

#SBATCH -J jupyter
#SBATCH --time=1:00:00
#SBATCH --mem=20G

# Setup Environment
source activate base

jupyter lab --no-browser --ip "*" \
            --notebook-dir /PATH/TO/DIR
```

## Upgrade
To upgrade Jupyter, simply do it through pip
```bash
pip install -U jupyterlab
```

# Adding kernels

Additional kernels can be added. 

### R kernel

To install R, two methods are available, one that uses R packages integrated into Anaconda, or connecting to the personal R session, which allows utilization of personal libraries.

```bash
## Method 1: Installation of R through conda. Packages can be installed here
conda install -c r r-essentials
R      ## run by anaconda
install.packages(c("tidyverse"))

## Method 2: Full installation of R, prepare environment and install kernel for jupyter. 
## It requires certain libraries to be installed on the system.
sudo apt install r-base-core
sudo apt-get update
sudo apt-get install g++ gfortran libxml2-dev libcurl4-gnutls-dev
sudo apt-get install libssl-dev
ldconfig -p | grep gfortran  ## check presence of libraries

R
install.packages(c('repr', 'IRdisplay', 'crayon', 'pbdZMQ', 'devtools'))
devtools::install_github('IRkernel/IRkernel')
> IRkernel::installspec()  # to register the kernel in the current R installation
[InstallKernelSpec] Installed kernelspec ir in ...
> installed.packages()[c("IRkernel"),]   ## check installation
```

#### Magics
Running R code within a Python notebook is possible through magics. First, install the specific package rpy2 and dependencies.
 ```bash
module load gcc
pip install rpy2
pip install tzlocal
```
Then, within the notebook, use `%load_ext rpy2.ipython` in one cell, which will load the package for the rest of the notebook (this cell will still be in python). On a next cell, you can start with `%%R` to use R and import variables.
```
%%R -i df -w 5 -h 5 --units in -r 200
# import df from global environment
# make default figure size 5 by 5 inches with 200 dpi resolution
```

### bash kernel

Installing the bash kernel is easily done with pip.
```bash
pip install bash_kernel
python -m bash_kernel.install
```

To use bash within a Python notebook, start with `%%script bash`

## Errors with R kernel

A way to see what kernels are installed, run this code:
```bash
jupyter kernelspec list
```

* For message `Error: package ‘pbdZMQ’ was installed by an R version with different internals; it needs to be reinstalled for use with this R version`, update R packages;
```R
# list all packages where an update is available
old.packages()

# update all available packages without prompt
update.packages(ask = FALSE)
```

* Another error is `Error in loadNamespace(name) : there is no package called ‘IRkernel’`. This may be solved following the steps above and reinstalling `IRkernel`

# Extensions
The base JupyterLab application includes a core set of extensions, which provide the features described in this user guide (notebook, terminal, text editor, etc.) You can install new extensions using the name of a valid JupyterLab extension npm package on npm (package manager for Node.js packages). Use the `my-extension@version` syntax to install a specific version of an extension
```bash
jupyter labextension install my-extension
jupyter labextension install my-extension@1.2.3
```

`npm` is a package manager for the JavaScript programming language. Both Node.js and it's package manager `npm` are installed together.
```bash
sudo apt-get update
sudo apt install nodejs npm
```

## variable inspector
### labextension for LAB
https://www.npmjs.com/package/@lckr/jupyterlab_variableinspector
```bash
## Install extension and confirm installation
jupyter labextension install @lckr/jupyterlab_variableinspector
jupyter labextension list
```
List indicates `@lckr/jupyterlab_variableinspector v0.1.0  enabled  OK`. After opening Jupyter, on right click in a notebook, the last option is `Open Variable Inspector`, and a new window will appear. On top, it indicates `Inspecting python-kernel 'python3'`.

Trying to install from github.
```bash
jupyter labextension uninstall @lckr/jupyterlab_variableinspector

cd ~/software
git clone https://github.com/lckr/jupyterlab-variableInspector
cd jupyterlab-variableInspector/

npm install
npm run build
jupyter labextension install . 
```
Now I see `Inspecting R-kernel 'ir'` on Jupyter lab. It switches between Python and R depending on the notebook in use. It does not work with Bash.

### nbextension for NOTEBOOK
```bash
## Install extension
pip install jupyter_contrib_nbextensions
jupyter contrib nbextension install --user
jupyter contrib nbextension install --sys-prefix

## Enable
jupyter nbextension enable varInspector/main
```
`The validation is OK`
