JupyterLab is installed over an existing Anaconda3 installation.

```
## prepare environment
echo 'export PATH=/$base/software/anaconda3-5.1.0/bin:$PATH' >> ~/.bashrc 
source ~/.bashrc 
```

Then, it is simply installed using conda
```
conda install -c conda-forge jupyterlab
```

JupyterLab can be run from a remote server. Instructions followed from [https://ljvmiranda921.github.io/notebook/2018/01/31/running-a-jupyter-notebook/](https://ljvmiranda921.github.io/notebook/2018/01/31/running-a-jupyter-notebook/)

```
## within the server
jupyter lab --no-browser --port=8888

## From your computer. 1221 is an example port, it can be modified. 
## Usually, there will be a link with a token, copy it on your browser and change the port accordingly.
ssh -N -f -L localhost:1221:localhost:8888 YOUR_USER@staton.newton.utk.edu
http://localhost:1221

## To close the connection
CTRL + C, then Y on remote server
sudo netstat -lpn |grep :1221 && kill PID in local
```

Additional kernels can be added. To install R, two methods are available, one that uses R packages integrated into Anaconda, or connecting to the personal R session, which allows utilization of personal libraries.

```
## Method 1: Installation of R through conda
conda install -c r r-essentials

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

Installing the bash kernel is easily done with pip.
```
pip install bash_kernel
python -m bash_kernel.install
```
