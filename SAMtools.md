## Installation
##### Manual installation of SAMtools
Download or `wget` [latest release](http://www.htslib.org/download/) and extract.
```bash
wget https://github.com/samtools/samtools/releases/download/1.9/samtools-1.9.tar.bz2
tar -xjvf samtools-1.9.tar.bz2
```
Build the package. Note that if `--prefix` is not indicated, it will be installed on `/usr/bin`
```bash
cd samtools-1.9
./configure --prefix=/path/to/install
make
make install

## Add to PATH
export PATH=~/software/samtools-1.9/bin:$PATH 
```

##### Fast installation through conda
```bash
conda install -c bioconda samtools
```

## Usage

### samtools view
##### Headers
To have headers in the output, it must be specified.
* `-h` will include headers in the output
* `-H` will only print headers

##### Convert between SAM and BAM files
By default, `samtools view` will output in `.sam` format. `-b` outputs in BAM format, `-C` in CRAM format. The output can be redirected to a file with `-o`.
```bash
## SAM to BAM
samtools view -h -b file.sam > file.bam

## BAM to SAM
samtools view -h -o file.sam file.bam
```

##### Filtering 
SAMtools filters out (`-F`) reads with specific [SAM flags](http://broadinstitute.github.io/picard/explain-flags.html). Minimum MAPQ quality may be specified with `-q`.
```bash
samtools view -F 1804 -q 1 -b $f.bam 
```

### samtools sort
* To select the output format (sam, bam or cran), use `-O`. 
* By default, `samtools sort` sorts by coordinate; to sort by read name, use `-n`. 
* While sorting, a number of temporary files are created. A different name or nested directory can be specified with `-T PREFIX`. It will result in `PREFIX.nnnn.bam` or `PREFIX/samtools.mmm.mmm.tmp.nnnn.bam`.

A recommendation is not to use multiple sorts followed by `|` pipes in the same folder, since may overlap in the use of `samtools.mmm.mmm.tmp.nnnn.bam` temporary files.
```bash
samtools sort -O bam -n unsorted.bam
```


