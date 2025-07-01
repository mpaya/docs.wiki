# Installing R
```R
# prepare environment
sudo apt install r-base-core
sudo apt-get update
sudo apt-get install g++ gfortran libxml2-dev libcurl4-gnutls-dev
sudo apt-get install libssl-dev

sudo apt-get install xorg-dev liblzma-dev libbz2-dev libpcre2-dev aptitude
sudo aptitude install libreadline-dev

# to allow compilation in html and pdf, install LaTex
sudo apt-get install texinfo texlive texlive-fonts-extra

# install kernel for jupyter
R
install.packages(c('repr', 'IRdisplay', 'crayon', 'pbdZMQ', 'devtools'))
devtools::install_github('IRkernel/IRkernel')
IRkernel::installspec()  # to register the kernel in the current R installation
[InstallKernelSpec] Installed kernelspec ir in /home/bioinfo5/.local/share/jupyter/kernels/ir
```

## Extra R packages
```R
sudo apt-get install libblas-dev liblapack-dev  # for package ggplot2
sudo apt-get install libproj-dev  # for package ggalt
sudo apt-get install libpng-dev  # for package KEGGREST
install.packages(c("tidyverse","ggalt","gridExtra","yaml","treemap","pheatmap","RColorBrewer","VennDiagram"))
source("https://bioconductor.org/biocLite.R")
biocLite(c("edgeR","DESeq2","KEGGREST","Biostrings","biomaRt","tximport","limma","GO.db"))

pck <- c("tidyverse", "ggalt", "gridExtra", "yaml", "treemap", "pheatmap", "RColorBrewer", "VennDiagram")
for (p in pck) {if (!require(p, character.only = TRUE )){print(p)}}
for (p in pck) {if (!require(p, character.only = TRUE )){install.packages(p)}}

pck <- c("edgeR","DESeq2","KEGGREST","Biostrings","biomaRt","tximport","limma","GO.db")
for (p in pck) {if (!require(p, character.only = TRUE )){biocLite(p)}}
```

If having issue due to xml2.
```R
remove.packages("xml2")
rm -fr '/home/bioinfo5/R/x86_64-pc-linux-gnu-library/3.4/00LOCK-xml2'
install.packages("xml2")
```

### Packages
* Work with data
  * [[tidyverse]]

* ChIP-Seq
  * [[ChIPpeakAnno]]

* Plots
  * [[ggplot]]
    * [[Histogram]]



### Histogram: plot and data table

Using `ggplot`, there are three functions in the [docs](https://ggplot2.tidyverse.org/reference/geom_histogram.html). I explored `geom_histogram` and `stat_bin`. 
* `geom_histogram` draws a histogram with a starting bar centered to `0`, with ranges `+- bin/2`
    * Changing `position` to `"stack"` or `"identity"`, and using `bins` or `binsize` give same behavior
    * The range of the x_axis must be extended by `bin/2` by each side
    * The table of results will start with half data from your intended start point.
* `stat_bin` can have `breaks` specified, such as `seq(0,1500,100)`
    * The first range is `0:bin`
    * Other arguments include `binwidth`, `bins` and `center`

The way to get the histogram table requires a new function.
```R
## The basic histogram function
p <- ggplot(data, aes(x=x)) +
  geom_histogram(binwidth = 100, position="stack")

## Customizable histogram function 
p2 <- ggplot(data, aes(x=x)) +
  stat_bin(breaks = seq(0,1500,100), position="identity")

## Get information of the heatmap
pg <- ggplot_build(p)
```

On `pg$data[[1]]` is the table with summary values.   :)

# Install R from source

Download the latest Linux installer from https://www.r-project.org/. In this case, it was `R-4.5.1.tar.gz`. Extract and open a terminal within the folder. This code will install R in `/opt/R/`, this prefix can be customized. Several libraries required to handle images are indicated in case of requiring to add them manually.

```bash
## installing R

R_VERSION=4.5.1
./configure \
    --prefix=/opt/R/${R_VERSION} \
    --enable-memory-profiling \
    --enable-R-shlib \
    --with-blas \
    --with-lapack #\
#    --with-cairo --with-libpng --with-jpeglib --with-libtiff

make
make check
sudo make install

# make R visible to the system and RStudio
echo -e "export RSTUDIO_WHICH_R=/opt/R/${R_VERSION}/bin/R" >> ~/.profile
echo -e "export PATH=/opt/R/${R_VERSION}/bin:$PATH" >> ~/.bashrc
## close and reopen session

## optional steps
# for ggVennDiagram
sudo apt-get install libudunits2-dev libgdal-dev

# for newer ubuntu (>=20) to find libgfortran.so.4
sudo apt-get install gfortran-7

# reconfigure java after finding an error
sudo /opt/R/${R_VERSION}/bin/R CMD javareconf JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/

# Options I took to handle errors with Cairo device
sudo apt-get install libcairo2-dev
# in R
install.packages("Cairo")
# place the following in your ~/.Rprofile
setHook(packageEvent("grDevices", "onLoad"),
function(...) grDevices::X11.options(type='cairo'))
options(device='x11')
# another option
x11(type="cairo")
# also works
options(bitmapType="cairo")
# or install directly from store
sudo apt-get install r-cran-cairo
```
