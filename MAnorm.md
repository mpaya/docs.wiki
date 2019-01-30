## Installation

Their recommended installation way is not updated (MAnorm 1.1.4 instead of the newest 1.2.0). `pip` has worked on python 3.5, but not Conda.
```
## pip
pip install -U manorm
## conda
export PATH=$(sed 's;conda3;conda2;' <(echo $PATH))
conda install -c bioconda manorm
```
Thus, I install from source. Anaconda3 is already on my path, I modify it to point to Anaconda2.
```
export PATH=$(sed 's;conda3;conda2;' <(echo $PATH))
cd software/
git clone https://github.com/shao-lab/MAnorm.git
cd MAnorm/
pip install .
## Successfully built MAnorm  (1.2.0)
```

## Basic usage
```
manorm --p1 sample1_peaks.bed --p2 sample2_peaks.bed \
--r1 sample1_reads.bed --r2 sample2_reads.bed \
--n1 name1 --n2 name2 -o output_dir
```
### My command
```
export PATH=$(sed 's;conda3;conda2;' <(echo $PATH))
base=~/Desktop/analysis
out_dir="mn_LC1vsF"

manorm \
--peak1 $base/ChIP_leaf/epic2_res_fixed.bed \
--peak2 $base/ChIP_FL/epic2_res_fixed.bed \
--peak-format bed \
--read1 $base/ChIP_leaf/bam_files/2_filt-markdup_C1.bam \
--read2 $base/ChIP_FL/bams/2_filt-markdup_FL_C1.bam \
--read-format bam \
--name1 leaves \
--name2 flowers \
--paired-end \
-o "$out_dir" \
2> manorm.log

mv manorm.log "$out_dir"
```

## citation

Shao Z, Zhang Y, Yuan GC, Orkin SH, Waxman DJ. (2012) MAnorm: a robust model for quantitative comparison of ChIP-Seq data sets. Genome Biol. Mar 16;13(3):R16

