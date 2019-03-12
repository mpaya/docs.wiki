## Installation
### Download and extract
```bash
vers="2019-03-04"
cd ~/software && wget http://research-pub.gene.com/gmap/src/gmap-gsnap-"$vers".tar.gz
tar xzf gmap-gsnap-"$vers".tar.gz
cd gmap-"$vers"/
```
### Install
```bash
## short command
./configure && make && make install

## customized
./configure --prefix=/home/bioinfo5/software/gmap-2019-03-04
make
make check  # optional
make install
```
I get permission error with the short command. I add prefix

### Cleanup
```bash
## remove the program binaries and object files
make clean

## also remove files created by ./configure
make distclean

## remove the installed files (not on all software)
make uninstall
```

## Usage
### Build indexes
```bash
~/software/gmap-2019-03-04/bin/gmap_build \
--dir=~/analysis/reference/ \
--db=Brapa \
-s none \
~/libraries/Brapa/Brapa.fasta > gmap-build.out 2>&1 &
```
If dir is not specified, the reference is built on `~/software/gmap-2019-03-04/share/Brapa/`

### gmap
```bash
~/software/gmap-2019-03-04/bin/gmap \
--dir=~/analysis/reference/ \
--db=Brapa \
--nthreads=4 \
--cross-species \
--format=gff3_gene \
--npaths=0 \
--split-output=lncrna \
~/libraries/Arabidopsis_thaliana_TAIR10/NONCODEv5_arabidopsis.fa.gz
```
Note: gsnap/gmap can read gzipped FASTA/FASTQ if `zlib` library is present. Aso use `zcat fasta.gz | gmap`

### gsnap
```bash
/software/gmap-2019-03-04/bin/gsnap \
--nthreads=10 \
--dir=/strategies/reference \
--db=Vcor \
--use-splicing=Vcor_introns \
--novelsplicing=1 \
--maxsearch=1 \
--npaths=1 \
--output-file=mapped.sam \
-A sam \
--read-group-id=C2K34ACXX \
--read-group-name=merged \
--read-group-library=lib1 \
--read-group-platform=illumina \
../3_cleanReads/clean_reads-R1.fq \
../3_cleanReads/clean_reads-R2.fq \
>& out_gsnap
```