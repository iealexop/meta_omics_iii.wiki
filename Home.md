# meta_omics_iii
Metagenomic &amp; metatrascriptomic analysis of bacterioplanton samples (original data collection and analysis by Thrash et al., 2017).

# Purpose of the Study

This study aims to understand the metabolic contributions from uncultivated groups in the nGOM during periods characterized by low amounts of Dissolved Oxygen (DO). Data used in this study corresponds to sampling from Oxic (D1) and Hypoxic (D3) environment and consists of both metagenomic and metatranscriptomic data.

## Analysis Summary

1. Quality control: Trimmed DNA sequences and Untrimmed RNA sequences.
2. Trimming of RNA sequences.
3. Quality control: Trimmed RNA sequences.
4. Assembly: Trimmed metagenomic (DNA) data into contigs.
5. Binning: Group contigs that likely originate from the same taxa.
6. Completeness & quality assessment of the bins.
7. Annotation of the assemblies, identifying functionality of genome loci.
8. Phylogenetic analysis: Construct phylogenety out of the assembled taxa.
9. Mapping of RNAseq reads to the assembled bins, in order to assess expression.
10. Expression quantification: Determine the number of reads per gene for each assembled genome.

## Software

- FastQC
- Trimmomatic
- Megahit
- Metabat
- CheckM
- Prokka
- Phylophlan
- BWA
- SAMtools / BCFtools
- HTseq


## Estimated Duration of each step

- FastQC - 15 min
- Trimmomatic - Varies
- Megahit - 8 hrs
- Metabat - 30 min 
- CheckM - 2 hrs
- Prokka - 1 hr
- PhyloPhlan - 8 hrs
- BWA - 4-6 hrs
- Htseq - 1 hr

## Directory Structure

```
meta_omics_iii/
|
|---analyses/
|   |---001_preprocessing/
|   |---002_assembly/
|   |---003_binning/
|   |---004_annotation/
|   |---005_phylogeny/
|   |---006_mapping/
|   |---007_exp_quantification/
|
|---data/
    |---DNA_trimmed -> /proj/genomeanalysis2023/Genome_Analysis/3_Thrash_2017/DNA_trimmed/
    |---RNA_untrimmed -> /proj/genomeanalysis2023/Genome_Analysis/3_Thrash_2017/RNA_untrimmed/
    |---RNA_trimmed/
    |---DNA_assemble/
    |---bins/
    |---annotation/
```

# Paper #3 - Genome Analysis - Report
Note: Throughout all steps, sequences from D1 and D3 were analysed seperately, in parallel.

### Dataset
This analysis uses a subset of the data obtained and analysed in the original study (Thrash et al., 2017). Specifically, it consists of 2 sets of metagenomic sequences, SRR4342129 sampled from D1 (oxic conditions), and SRR4342133 sampled from D3 (hypoxic conditions), as well as 2 sets of metatranscriptomic sequences, SRR4342137 from D1 and SRR4342139 from D3.
DNA sequences had already undergone trimming, RNA sequences were provided untrimmed.
All sequences were generated with Illumina Paired End sequencing methods, using  TruSeq3-PE adapters.

### Quality Control
FastQC was used to assess the quality of sequencing data. Untrimmed RNA reads were expectedly flagged as being low quality, with issues such as the sequencing adapters still being present, which have do be addressed with trimming.
The already trimmed DNA reads scored well overall, deemed acceptable for further analysis.


### Trimming
Trimmomatic was used to trim "raw" sequencing reads, removing adapters, low quality reads  and other elements that would pose problems during this analysis.
After trimming, the metatrascriptomic reads were used as inputs to FastQC, validating that trimming was successful and that the trimmed RNA reads are acceptable for further analysis.

### Metagenomic assembly
Megahit was used to generate contigs out of the trimmed DNA reads, using DeBruijn-graph-based algorithms.
Contigs with lengths less than 200 bases were discarded.

### Binning
MetaBAT was used to group contigs that likely belong to the same taxon, forming bins.
SRR4342129 (D1) produced 27 bins, while SRR4342133 produced 33 bins.
We expect fragmentation due to the nature of the data (environmental sampling, so both degradation of nucleic acids and a lot of diversity make this step difficult. This is reflected in the quality assessment below.

### Bin quality assessment
CheckM was used to assess the quality of the bins, determining the existance of contaminated or incomplete bins, among others.
For D1:
- Bins 8, 15, 20 were of high quality
- Bins 2, 11, 12 were complete but also contaminated
- Bins 7, 13, 21 were marked as incomplete.
- Bin 17 was problematic, with very high contamination value.
For D3:
- Bins 1, 3, 4, 23 were of high quality
- Bins 10, 11, 15, 24 were complete but also contaminated
- Bins 7, 13, 31 were marked as incomplete.
- Bins 6, 8, 16, 17, 20, 26, 33 were problematic, with very high contamination value.

### Annotation
Prokka was used to identify ORFs and annotate gene loci for each bin.

### Phylogeny
Phylophlan was used to construct phylogenetic trees out of metagenomic-assembled genomes, using marker genes from the .faa protein fasta files generated through prokka.

### Mapping
BWA was used to map the RNA reads to the metagenomic-assembled genomes.
Notably, outputs for all bins indicate a very small percentage of total RNAs present for each bin.

### Quantification of expression
HTSeq was used to count how many times each RNA read alignes with each corresponding gene for each bin.
Ideally, this information would be used downstream to answer questions regarding the metabolic contribution of taxa identified during this analysis.

# Scripts

```
## fastqc

#!/bin/bash -l
#SBATCH -A uppmax2023-2-8
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 4
#SBATCH -t 08:00:00
#SBATCH -J fastqc
#SBATCH --mail-type=ALL
#SBATCH --mail-user ioannis.alexopoulos.6549@student.uu.se

#identification
cat $0
echo USER=$USER
echo QOS=$SLURM_JOB_QOS
echo JOB=$SLURM_JOBID

#loading
module load bioinfo-tools
module load FastQC

# Replace /path/to/directory with the directory containing your reads.
fastqc /path/to/directory/*.fastq

# trimmomatic

#!/bin/bash -l
#SBATCH -A uppmax2023-2-8
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 4
#SBATCH -t 08:00:00
#SBATCH -J trim_RNA
#SBATCH --mail-type=ALL
#SBATCH --mail-user ioannis.alexopoulos.6549@student.uu.se

#identification
cat $0
echo USER=$USER
echo QOS=$SLURM_JOB_QOS
echo JOB=$SLURM_JOBID

#loading
module load bioinfo-tools
module load java
module load trimmomatic

#loop
input_dir="/domus/h1/iealexop/meta_omics_iii/data/RNA_untrimmed"
output_dir="/domus/h1/iealexop/meta_omics_iii/data/RNA_trimmed"

forward_files=$(find "$input_dir" -type f -name "*1.fastq.gz")

for forward_file in $forward_files; do
  file_basename=$(basename "$forward_file" _1.fastq.gz)
  reverse_file="${input_dir}/${file_basename}_2.fastq.gz"
  
  forward_paired_output="${output_dir}/${file_basename}_1_paired_trimmed.fastq.gz"
  forward_unpaired_output="${output_dir}/${file_basename}_1_unpaired_trimmed.fastq.gz"
  reverse_paired_output="${output_dir}/${file_basename}_2_paired_trimmed.fastq.gz"
  reverse_unpaired_output="${output_dir}/${file_basename}_2_unpaired_trimmed.fastq.gz"

  trimmomatic PE -threads 4 -phred33 \
    "${forward_file}" \
    "${reverse_file}" \
    "${forward_paired_output}" \
    "${forward_unpaired_output}" \
    "${reverse_paired_output}" \
    "${reverse_unpaired_output}" \
    ILLUMINACLIP:/sw/bioinfo/trimmomatic/0.39/snowy/adapters/TruSeq3-PE.fa:2:30:10 \
    LEADING:3 \
    TRAILING:3 \
    SLIDINGWINDOW:4:15 \
    MINLEN:36
done

## megahit

#!/bin/bash -l
#SBATCH -A uppmax2023-2-8
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 4
#SBATCH -t 10:00:00
#SBATCH -J megahit_DNA_assembly
#SBATCH --mail-type=ALL
#SBATCH --mail-user ioannis.alexopoulos.6549@student.uu.se

#identification
cat $0
echo USER=$USER
echo QOS=$SLURM_JOB_QOS
echo JOB=$SLURM_JOBID

#loading
module load bioinfo-tools
module load megahit

#loop
input_dir="/domus/h1/iealexop/meta_omics_iii/data/DNA_trimmed"
output_dir="/domus/h1/iealexop/meta_omics_iii/data/DNA_assemble"

for forward_file in "${input_dir}"/*_1.paired.trimmed.fastq.gz; do
  file_basename=$(basename "$forward_file" _1.paired.trimmed.fastq.gz)
  reverse_file="${input_dir}/${file_basename}_2.paired.trimmed.fastq.gz"
  output_file="${output_dir}/${file_basename}_assemble"
  
  #megahit, paired end
  megahit -1 "${forward_file}" -2 "${reverse_file}" -o "${output_file}" --kmin-1pass
done

# metabat

#!/bin/bash -l
#SBATCH -A uppmax2023-2-8 -M snowy
#SBATCH -p core
#SBATCH -n 4
#SBATCH -t 16:00:00
#SBATCH -J MetaBAT
#SBATCH --mail-user ioannis.alexopoulos.6549@student.uu.se
#SBATCH --mail-type=ALL

cat $0
echo USER = $USER
echo QOS = $SLURM_JOB_QOS
echo JOB = $SLURM_JOBID

module load bioinfo-tools
module load MetaBat/2.12.1

#filepaths
fa_path=/domus/h1/iealexop/meta_omics_iii/data/DNA_assemble/
out_path=/domus/h1/iealexop/meta_omics_iii/analyses/003_binning/bins

# Running metaBAT
for dir in "${fa_path}"*_assemble; do
  input_folder="${dir}"
  output_folder="${out_path}/$(basename ${dir})"
  mkdir -p "${output_folder}"
  for fasta_file in "${input_folder}"/*.fa; do
    metabat2 -i "${fasta_file}" -o "${output_folder}/$(basename ${fasta_file%.*})_bin" -v
  done
done

# $(basename ${fasta_file%.*})_bin - create a new output file name based on the input fasta file's name, while removing the file extension and adding a _bin suffix

# checkm

#!/bin/bash -l
#SBATCH -A uppmax2023-2-8 -M snowy
#SBATCH -p core
#SBATCH -n 6
#SBATCH -t 16:00:00
#SBATCH -J CheckM
#SBATCH --mail-user ioannis.alexopoulos.6549@student.uu.se
#SBATCH --mail-type=ALL

cat $0
echo USER = $USER
echo QOS = $SLURM_JOB_QOS
echo JOB = $SLURM_JOBID

module load bioinfo-tools
module load CheckM/1.1.3

# Set the CheckM data directory
checkm data setRoot /domus/h1/iealexop/meta_omics_iii/2015_01_16

#filepaths
fa_path="/domus/h1/iealexop/meta_omics_iii/data/bins"
out_path="/domus/h1/iealexop/meta_omics_iii/analyses/003_binning/checkm"

# Running CheckM
dirs_to_process=$(find "${fa_path}" -type d -name "*_assemble")
for dir in ${dirs_to_process}; do
  input_folder="${dir}"
  output_folder="${out_path}/$(basename ${dir})"
  checkm lineage_wf --reduced_tree --threads $SLURM_JOB_CPUS_PER_NODE --tab_table -x fa "${input_folder}" "${output_folder}"
done

# Phylophlan

#!/bin/bash -l
#SBATCH -A uppmax2023-2-8 -M snowy
#SBATCH -p core
#SBATCH -n 6
#SBATCH -t 16:00:00
#SBATCH -J Phylophlan
#SBATCH --mail-user ioannis.alexopoulos.6549@student.uu.se
#SBATCH --mail-type=ALL

cat $0
echo USER = $USER
echo QOS = $SLURM_JOB_QOS
echo JOB = $SLURM_JOBID

source ~/.bashrc

# Loading modules
module load conda
export CONDA_ENVS_PATH=/domus/h1/iealexop/meta_omics_iii/envs

source activate phylophlan

# Create variables
outdir=/domus/h1/iealexop/meta_omics_iii/analyses/005_phylogeny
configs=/domus/h1/iealexop/meta_omics_iii/envs/configs
annotation=/domus/h1/iealexop/meta_omics_iii/data/annotation

cd $outdir

# Full paths of the assembly directories
assembly1_path=$annotation/SRR4342129_assemble
assembly2_path=$annotation/SRR4342133_assemble

# Base names of the assembly directories
assembly1_basename=$(basename $assembly1_path)
assembly2_basename=$(basename $assembly2_path)

# Symlinks input data files

# Assembly 1
for bin in $assembly1_path/*;
do 
  for file in ${bin}/*.faa; do
    ln -sf $file $outdir/input/metagenome/$assembly1_basename
  done
done

# Assembly 2
for bin in $assembly2_path/*;
do
  for file in ${bin}/*.faa; do
    ln -sf $file $outdir/input/metagenome/$assembly2_basename
  done
done

# Check that the configuration directory exists
if [ -d "/domus/h1/iealexop/meta_omics_iii/envs/phylophlan/lib/python3.11/site-packages/phylophlan/phylophlan_configs/" ]; then
    echo "The configuration directory exists."
else
    echo "The configuration directory does not exist!"
fi

# Run PhyloPhlAn with each temporary directory as input
phylophlan -i input/metagenome/$assembly1_basename -d phylophlan --diversity high -f $configs/supermatrix_aa.cfg -o $outdir/$assembly1_basename
phylophlan -i input/metagenome/$assembly2_basename -d phylophlan --diversity high -f $configs/supermatrix_aa.cfg -o $outdir/$assembly2_basename

# bwa & samtools

#!/bin/bash -l

#SBATCH -A uppmax2023-2-8
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 6
#SBATCH -t 16:00:00
#SBATCH -J BWA_mapping
#SBATCH --mail-type=ALL
#SBATCH --mail-user ioannis.alexopoulos.6549@student.uu.se

# Load modules
module load bioinfo-tools
module load bwa/0.7.17
module load samtools/1.14

# Commands
DNA_29="/domus/h1/iealexop/meta_omics_iii/data/bins/SRR4342129_assemble"
DNA_33="/domus/h1/iealexop/meta_omics_iii/data/bins/SRR4342133_assemble"
RNA="/domus/h1/iealexop/meta_omics_iii/data/RNA_trimmed"

# D1
for fasta in $DNA_29/*.fa; do
bname=$(basename $fasta)
bwa index $fasta
bwa mem -t 6 \
$fasta \
$RNA/SRR4342137.1_paired_trimmed.fastq.gz \
$RNA/SRR4342137.2_paired_trimmed.fastq.gz \
| samtools view -b - | samtools sort -o map_D1_bin_$bname.bam -
samtools index map_D1_bin_$bname.bam
samtools idxstats map_D1_bin_$bname.bam > map_D1_bin_$bname.stats

done

# D3
for fasta in $DNA_33/*.fa; do
bname=$(basename $fasta)
bwa index $fasta
bwa mem -t 6 \
$fasta \
$RNA/SRR4342139.1_paired_trimmed.fastq.gz \
$RNA/SRR4342139.2_paired_trimmed.fastq.gz \
| samtools view -b - | samtools sort -o map_D3_bin_$bname.bam -
samtools index map_D3_bin_$bname.bam
samtools idxstats map_D3_bin_$bname.bam > map_D3_bin_$bname.stats

done

# htseq

#!/bin/bash -l
#SBATCH -A uppmax2023-2-8
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 6
#SBATCH -t 16:00:00
#SBATCH -J HTSeq
#SBATCH --mail-type=ALL
#SBATCH --mail-user ioannis.alexopoulos.6549@student.uu.se

# Load modules
module load bioinfo-tools
module load htseq/2.0.2

# Input Paths
Annotation_base_27="/domus/h1/iealexop/meta_omics_iii/data/annotation/SRR4342129_assemble/"
Annotation_base_33="/domus/h1/iealexop/meta_omics_iii/data/annotation/SRR4342133_assemble/"
Alignment_27="/domus/h1/iealexop/meta_omics_iii/analyses/006_mapping/D1/"
Alignment_33="/domus/h1/iealexop/meta_omics_iii/analyses/006_mapping/D3/"

# preprocessing
for dir in ${Annotation_base_27}final.contigs_bin.*; do
  for file in $dir/*.gff; do
  newfile="./proc_anno_27/$(basename $file)"
  sed '/^##FASTA/Q' $file > $newfile
  done
done

for dir in ${Annotation_base_33}final.contigs_bin.*; do
  for file in $dir/*.gff; do
  newfile="./proc_anno_33/$(basename $file)"
  sed '/^##FASTA/Q' $file > $newfile
  done
done

# for htseq
output_dir_27="/domus/h1/iealexop/meta_omics_iii/analyses/007_exp_quantification/D1/"
output_dir_33="/domus/h1/iealexop/meta_omics_iii/analyses/007_exp_quantification/D3/"

# Processing of each .bam file with corresponding .gff file
for i in {1..27}; do
  for bamfile in ${Alignment_27}map_D1_bin_final.contigs_bin.${i}.fa.bam; do
    gfffile=./proc_anno_27/final.contigs_bin.${i}_anno.gff
    outputfile=${output_dir_27}$(basename ${bamfile%.bam}_counts.txt)
      htseq-count --format=bam --order=pos --idattr=ID --type=CDS $bamfile $gfffile > $outputfile
  done
done

for i in {1..33}; do
  for bamfile in ${Alignment_33}map_D3_bin_final.contigs_bin.${i}.fa.bam; do
    gfffile=./proc_anno_33/final.contigs_bin.${i}_anno.gff
    outputfile=${output_dir_33}$(basename ${bamfile%.bam}_counts.txt)
      htseq-count --format=bam --order=pos --idattr=ID --type=CDS $bamfile $gfffile > $outputfile
  done
done
```

