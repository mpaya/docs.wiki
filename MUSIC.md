
https://github.com/gersteinlab/MUSIC

```bash
## Download MUSIC
wget https://github.com/gersteinlab/MUSIC/archive/master.zip
unzip master.zip

## Compile
cd MUSIC-master/
make clean
make

## make available on PATH
ln -s $(pwd)/bin/* /usr/bin
```

```bash
MUSIC -help
USAGE: MUSIC [options] [arguments]
Options:
Read Preprocessing:
	-preprocess [File format ("SAM"/"ELAND"/"bowtie"/"tagAlign"/"BED5"/"BED6")] [Mapped reads file path ("stdin" for piped input)] [Output directory]
	-sort_reads [Reads directory] [Output directory]
	-remove_duplicates [Sorted reads directory] [Max # of duplicates per position] [Output directory]
Peak Selection:
	-get_multiscale_broad_ERs [Options/Values]
	-get_multiscale_punctate_ERs [Options/Values]
	-get_TF_peaks [Options/Values]
Profile Outputs:
	-write_MS_decomposition [Options/Values]
	-write_logR_signal [Options/Values]
Fragment Length Estimation:
	-estimate_fragment_length
	-cross_correlation
Parametrization Options:
	-get_per_win_p_vals_vs_FC [Options/Values]
	-get_scale_spectrum [Options/Values]
Recreative Options (Fun with ChIP-Seq):
	-get_multiscale_music [Options/Values]

Parameters that work with all the options:
	-chip [ChIP reads directory]
	-control [control reads directory]
	-mapp [multi-mapability profiles directory]
	-begin_l [First scale smoothing window length (1000)]
	-end_l [Last scale smoothing window length (16000)]
	-step [Multiplicative window length step (1.5)]
	-l_bin [Bin size in nucleotides (5)]
	-l_mapp [Read length of multi-mapability profiles]
	-mapp_thr [Multi-mapability signal threshold used in correction (1.2)]
	-l_frag [Fragment length (200)]
	-l_c [Mapability correction window length (2000)]
	-l_p [Normalization window length for p-value computation]
	-sigma [min(Fore/Back, Back/Fore) (.5)]
	-gamma [Min threshold for unsmoothed/smoothed (4)]
	-q_val [Maximum q-value for the reported ERs]
Parameters for -get_per_win_p_vals_vs_FC:
	-l_win_min [Minimum p-val window length (100)]
	-l_win_max [Maximum p-val window length (5000)]
	-l_win_step [p-val window length step (250)]
```

## USAGE
### Generation of multi-mappability profile
Having the mappability profile of the genome enhances peak detection. Bowtie2 is required to generate indices.
```bash
## generate scripts
cd bin
./generate_multimappability_signal.csh hg19.fa 50 ~/bt2_indices/hg19_indexes/hg19 

## run scripts to generate mappability profile
./temp_map_reads.csh
./temp_process_mapping.csh 
```

### Automated run of MUSIC
A script was created to allow faster running of MUSIC.
```bash
read_fp="wgEncodeBroadHistoneGm12878H3k27me3StdAlnRep1.bam";
mappability_map="mappability/36bp";
input_processed_dir="input/pruned";
mkdir preprocessed sorted pruned
run_MUSIC.csh -preprocess ${read_fp} preprocessed
run_MUSIC.csh -remove_duplicates preprocessed sorted pruned
run_MUSIC.csh -get_optimal_broad_ERs pruned ${input_processed_dir} ${mappability_map}
```

### Full instructions
Copying process from web site. Samtools needs to be on PATH.
```bash
## comvert to SAM
 mkdir chip;mkdir input
samtools view chip.bam | MUSIC -preprocess SAM stdin chip/
samtools view input.bam | MUSIC -preprocess SAM stdin input/

## merge and remove duplicates
mkdir chip/sorted;mkdir chip/dedup;mkdir input/sorted;mkdir input/dedup
MUSIC -sort_reads chip chip/sorted
MUSIC -sort_reads input input/sorted
MUSIC -remove_duplicates chip/sorted 2 chip/dedup
MUSIC -remove_duplicates input/sorted 2 input/dedup 

## enriched region identification
MUSIC -get_multiscale_broad_ERs -chip chip/dedup -control input/dedup -mapp Mappability_36bp -l_mapp 36 -begin_l 1000 -end_l 16000 -step 1.5 

##  save the smoothed tracks in bedGraph format
MUSIC -write_MS_decomposition -chip chip/dedup -control input/dedup -mapp Mappability_36bp -l_mapp 36 

## trick to view results in IGV
cut -f1-6 ERs_1000.0_16000.0_1.50_1750_4.0.bed > ERs.bed 
```

Music runs 3 modes
* `-get_TF_peaks`
* `-get_multiscale_punctate_ERs`
* `-get_multiscale_broad_ERs`

## Optimization
1. Select a stringent p-value normalization window length: -get_per_win_p_vals_FC option. 
2. Using the p-value normalization window length in step 1, generate the scale specific ER scale spectrum: -get_scale_spectrum option.



