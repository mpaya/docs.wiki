[Nextflow](https://www.nextflow.io/) is a command line workflow management system. It is suited to work in local and remote systems, and has integrated the use of conda packages and bio-containers, facilitating reproducibility on different systems.

#### Requirements
Minimal
* Bash 3.2 (or later) 
* [Java 8 (or later, up to 11)](https://www.oracle.com/technetwork/java/javase/downloads/index.html)

Optional
* [Docker](https://docs.docker.com/install/) 
* [Singularity (> 3.0)](https://sylabs.io/docs/#singularity)
* [Conda](https://docs.conda.io/projects/conda/en/latest/index.html)

### Installation
To install, the following command will create the `nextflow` executable that can be moved and made accessible on `$PATH`.
```
wget -qO- https://get.nextflow.io | bash
```

