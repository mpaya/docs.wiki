## Installation

#### Manual installation
Download the desired release from [Source**Forge**](https://sourceforge.net/projects/bowtie-bio/files/bowtie2/).
```
cd ~/software
wget https://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.3.4.3/bowtie2-2.3.4.3-linux-x86_64.zip
unzip bowtie2-2.3.4.3-linux-x86_64.zip

## add to PATH
export PATH=~/software/bowtie2-2.3.4.3-linux-x86_64:$PATH
```

#### Install from repositories
Either [![install with bioconda](https://img.shields.io/badge/install%20with-bioconda-brightgreen.svg?style=flat)](http://bioconda.github.io/recipes/bowtie2/README.html) or use a containerized version. 

```
## bioconda
conda install bowtie2
conda update bowtie2

## docker
docker pull quay.io/repository/biocontainers/bowtie2:<tag>
```

## Usage
### Build references
```
mkdir bt2_index && cd bt2_index
bowtie2-build ../Arabidopsis_thaliana_TAIR10.fa Arabidopsis_thaliana_TAIR10
```

### Map reads
An example from Galaxy.
```
bowtie2  \
-p ${GALAXY_SLOTS:-4} \
-x '/galaxy-central/tool-data/Brapa_chiifu_v3.0/bowtie2_index/Brapa_chiifu_v3.0/Brapa_chiifu_v3.0' \
-1 'input_f.fastq.gz' \
-2 'input_r.fastq.gz' \
-I 0 \
-X 500 \
--fr --no-mixed \
--no-discordant \
--rg-id "CF1" \
--rg "SM:CF1" \
--rg "PL:ILLUMINA" \
--rg "LB:CF1" \
--rg "PU:001" \
--very-sensitive 
```

### Explore output
#### Uniquely and multi mapped reads
Bowtie2 will by default output a single best mapping location for multi-mapped reads. Using SAM flags, these reads can be separated.
```
## Number of mapped reads
$ grep -c "NM:" "$prefix".sam

## Number of uniquely-mapped reads
$ grep "NM:" "$prefix".sam | grep -v "XS:" | wc -l

## Number of multiple-mapped reads
$ grep "NM:" "$prefix".sam | grep -c "XS:"
```
Similarly, a SAM file can be subset, e.g. for uniquely mapped reads
```
grep -E "@|NM:" "$prefix".sam | grep -v "XS:" > "$prefix"_uniq.sam
```