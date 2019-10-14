Create `docker_jupyter` directory and copy required files to `docker_jupyter/data`. Create a Dockerfile in that directory to indicate the steps to build the image, with files, environmental variables and software to include.

Example of Dockerfile for Jupyter Notebooks. Files can be only copied to the image by root, but packages may be installed with jovyan (may it affect their later administration?)
```bash
FROM jupyter/datascience-notebook:abdb27a6dfbb
MAINTAINER m.paya@upm.es
USER root

## Load data
ADD data/ /data/

## Install system packages
RUN apt-get update && \
    apt-get install zlib1g-dev zip libbz2-dev pkg-config liblzma-dev -y && \
    apt-get autoremove -y

## Install R packages
USER jovyan
RUN echo 'install.packages(c("scales","gridExtra","BiocManager","fields","GGally"),repos="http://cran.r-project.org" )' | R --no-save
RUN echo 'BiocManager::install(c("GenomicFeatures", "ChIPpeakAnno","ShortRead"),ask = FALSE)' | R --no-save

## Install bash kernel
RUN pip install bash_kernel
RUN python -m bash_kernel.install

## Install Miniconda installer for conda
USER root
RUN mkdir /software 
RUN cd /software && \
    wget https://repo.anaconda.com/miniconda/Miniconda2-latest-Linux-x86_64.sh && \
    bash Miniconda2-latest-Linux-x86_64.sh -b -p /software/miniconda2
ENV PATH="/software/miniconda2/bin:${PATH}"
ENV CONDA2 /software/miniconda2/bin
RUN ${CONDA2}/conda update -n base -c defaults conda -y && \
    ${CONDA2}/conda init && \
    conda config --set auto_activate_base false
	
## build MAnorm  (1.2.0) from source
RUN cd /software && \
    git clone https://github.com/shao-lab/MAnorm.git && \
    cd MAnorm && ${CONDA2}/pip install . 

## install deeptools within conda environment
RUN conda create --name deeptools python=3.7 deeptools=3.3.1 -c bioconda

## final settings
USER jovyan
ENV NB_USER jovyan
ENV NB_UID 1000
ENV HOME /home/${NB_USER}

USER root
RUN mv /data/notebooks/ ${HOME}/notebooks
RUN chown -R ${NB_UID} ${HOME}
USER ${NB_USER}

CMD ["jupyter", "lab", "--ip", "0.0.0.0"]
```

Build image.
```bash
docker build .
docker tag a4de10a9a460 mpaya/jupyter:0.1

## or directly with...
docker build -t mpaya/jupyter:0.1 .
```
Once checked, upload to Docker Hub.
```bash
docker login --username=mpaya
docker push mpaya/jupyter:0.1
```

Saving a copy of docker files to GitHub.
```bash
## if needed, configure git
git config --global user.email "mpaya@mockmail.com"
git config --global user.name "Miriam Paya"

## Initialie git to add and push files to repo
git init
git add docker_jupyter/
git commit -m "first commit"
git remote add origin https://github.com/wilkinsonlab/epigenomics_pipeline.git
git push -u origin master
```
Modifications may be done to the repo after merging changes.
```bash
git pull
git status
git add docker_jupyter
git commit -m "update jupyter docker"
git status
git push
```