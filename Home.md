# meta_omics_iii
Metagenomic &amp; metatrascriptomic analysis of bacterioplanton samples (original data collection and analysis by Thrash et al., 2017).

# Purpose of the Study

This study aims to understand the metabolic contributions from uncultivated groups in the nGOM during periods characterized by low amounts of Dissolved Oxygen (DO). Data used in this study corresponds to sampling from Oxic (D1) and Hypoxic (D3) environment and consists of both metagenomic and metatranscriptomic data.

## Analysis Summary

1. Quality control: Trimmed DNA sequences and Untrimmed RNA sequences.
2. Trimming of RNA sequences.
3. Quality control: Trimmed RNA sequences.
4. Assembly: Trimmed metagenomic (DNA) data into contigs and Quality Assessment.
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
- QUAST
- Metabat
- CheckM
- Prokka
- GTDB-Tk
- BWA
- SAMtools / BCFtools
- HTseq


## Estimated Duration of each step

- FastQC - 15 min
- Trimmomatic - Varies
- Megahit - 8 hrs
- QUAST - 30 min
- Metabat - 30 min 
- CheckM - 2 hrs
- Prokka - 1 hr
- GTDB-Tk - 8 hrs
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
All sequences were generated with Illumina Paired End sequencing methods, using TruSeq3-PE adapters.

### QC - Raw Reads
FastQC was used to assess the quality of sequencing data. Untrimmed RNA reads were expectedly flagged as being low quality, with issues such as the sequencing adapters still being present, which have to be addressed with trimming.
To that end, trimmomatic will be used for preprocessing.

### Trimming and QC
Trimmomatic was used to trim "raw" sequencing reads, removing adapters, low quality reads  and other elements that would pose problems during this analysis.
In the input, we include the specific adapter sequences which are necessary for Illumina NGS methodologies and
are present as left-overs in the data.
According to the output reports, ~60% of total reads are retained with both forward and reverse strand.
After trimming, the metatrascriptomic reads were used as inputs to FastQC, validating that trimming was successful and that the trimmed RNA reads are acceptable for further analysis.
Overall, all processed fastq file reports are positive and therefore all will be included in the upcoming analyses.

### Metagenomic assembly
Metagenomic sequencing reads belong to many different microbial species. We need to 'reconstruct' those smaller
Illumina reads and assemble larger contigs, based primarily on the overlap between different reads.
Well-assembled large contigs can then be attributed to species, or reveal the presence of specific genes associated
with some secondary metabolite of interest, for example.
In our case, we are interested in directly comparing the communities in oxic and hypoxic conditions, and assembly
is a necessary step towards attempting to extract biological relevance out of our data.
To that end, Megahit was used to generate contigs out of the trimmed DNA reads, using DeBruijn-graph-based algorithms.
Megahit is preferred compared to regular assemblers as it is specifically designed with metagenomes in mind.
Contigs with length smaller than 200 base pairs were discarded.

Output statistics:
```
SRR4342129: 403166 contigs, total 320995082 bp, min 200 bp, max 343433 bp, avg 796 bp, N50 929 bp
SRR4342133: 452941 contigs, total 344705548 bp, min 200 bp, max 107401 bp, avg 761 bp, N50 873 bp
```

### Metagenomic assembly quality assessment
Since samples are metagenomic and we are not investigating a homogeneious sample from a specific species, we need
to evaluate the assembly without providing a specific reference genome. This is the reason why QUAST is chosen
for the metagenomic assembly Quality Assessment, as it can function without a reference, for multiple assemblies.
From the reports, samples display similar characteristics, such as average GC content, number and length
distribution of contigs etc.
Due to the nature of the samples, it is unrealistic to expect predominately large contigs.
Expectedly, most of the contigs have length smaller than 1000bp, which indicates high genomic fragmentation.
Taking everything into consideration, changing the length threshold to exclude the smaller contigs may also mean
biological information regarding rarer organisms is lost, since those exhibit weaker signal and therefore may
form smaller contigs. Downstream analysis will not exclude low length contigs (except those <500bp which have
already been filtered out).

### Binning
After generating contigs, we want to computationally group them according to their origin.
Essentially, 'binning' generates different groups (bins) which function as hypothetical taxa and contain contigs
that confidently belong to the same taxa, based on certain criteria:
- GC content and nucleotide frequency (different GC content percentage can be a taxon-specific characteristic)
- Similar to the above, codon frequency can also be taxon-specific
- Coverage information / Sequencing Depth: In a metagenomic, heterogeneious sample, contigs belonging to highly
abundant taxa will display more reads per base in comparison to contigs from less represented taxa. Therefore, this
information can help accurately assign contigs to different bins.

As it is designed to handle metagenomic datasets, MetaBAT was used to group contigs that are likely to belong to
the same taxon, forming bins.

SRR4342129 (D1) produced 27 bins, while SRR4342133 produced 33 bins.

### Bin quality assessment
After generating bins, it is important to distinguish which ones reflect true biological information, as in
constituting actual genome assemblies of species contained in the sample.
Therefore, CheckM was used to assess the quality of the bins, determining the existance of contaminated or incomplete bins, among others.
CheckM uses a list of marker genes that are expected to appear once per complete genome; are essential
and ubiquitous among different species (evolutionary conserved). Examples are housekeeping genes encoding
ribosomal proteins, polymerases etc. This allows CheckM to assess quality without specific reference genomes,
something beneficial in this case since these are metagenomic samples, possibly containing uncultured, novel or
otherwise unknown species. Through the presence or absence of those markers, CheckM approximates the
'completeness' of the bin / genome. Additionally, since markers should appear only once, the detection of multiple
copies indicates contaminated bins (contigs from different species grouped together).

For D1:
- Bins 15 and 20 have very high completeness and low contamination, both are good quality bacterial genomes
- Bins 2, 9, 17 have extremely high contamination therefore its highly likely that they represent a arrangement of
contigs with different origin and therefore have no real biological relevance.
- Bins 3, 7, 10, 13, 21, 22, 25 are <50% completeness therefore may be difficult to investigate further.
- The rest vary in completeness and contamination levels but otherwise pass the QA.
- Represented taxa include both bacteria and archaea.

For D3:
- Not, Gammaproteobacteria-labelled bins are very present here, compared to D1.
- Bins 3, 28, 22, 9, 4 are very high completeness and low contamination, high quality bacterial genomes.
- Bins 17, 8, 16, 20 have extremely high contamination.
- Bins 2, 7, 13, 14, 18, 19, 25, 31, 32 are <50% completeness.
- The rest vary in completeness and contamination levels but otherwise pass the QA.


```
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
```

### Annotation
After determining bin quality, it is necessary to determine what kind of genes are present in the contigs,
as this can provide information regarding the metabolic pathways present in each contig, identify possible
genes or mutations that can elucidate which taxon is 'behind' the reconstructed bin, determine the functional
capabilities and adaptations of microbial communities in each environment etc.
To that end, Prokka was used to identify ORFs and annotate gene loci for each bin. Prokka is suitable for this
study as it is designed to work with procaryotic genomes, identifying and labelling functional loci.
As part of the output, Prokka produces annotation files in gff format with genomic features it identifies for
each bin.

Q18: Both structural and functional annotation are performed through Prokka. Structural annotation determines starting
and ending loci for genetic elements, their introns, exons, 3' and 5' UTRs etc. Functional prediction is about
determining gene functionality, whether they are protein-encoding, metabolic activity etc. Typically structural
annotation precedes functional annotation.

Q19: Many kinds of features are detected by Prokka, protein-coding genes, rRNA genes etc. Although reliability
in annotation may vary depending on what species are analyzed, whether closely related species are well annotated
etc, robust and evolutionary conserved features such as rRNA genes are much more reliably annotated. On the other
hand, protein functional annotation can be shaky, since not enough information may be present regarding their
functionality, similar proteins with mutations may serve different roles, and even for well-characterized species
and proteins, characterizing secondary functions beside their most common / obvious role is very challenging.
Especially 'hypothetical proteins' may actually don't exist at all, genes could be pseudogenes etc.
In any case, experimental 'wetlab' evidence is necessary.

Q20: Eukaryotic organisms are typically much more complex than prokaryotic ones. This arises from complex gene
regulation and interplay between different genetic pathways, which makes an exhaustive characterization of protein
functionality much more difficult that in prokaryots.

### Phylogeny
Afterwards, we can determine the evolutionary relationships between the organisms represented by bins within the
samples microbial communities. If novel taxa are captured in the data, their placement in the phylogenetic tree
allows for predictions regarding their biological role within their niche.

Initially, Phylophlan was used to construct phylogenetic trees out of metagenomic-assembled genomes, using marker genes which allow for phylogenetic placements even with incomplete genomes, such as most of the bins available.
Each metagenomic bin was annotated by Prokka and associated with a protein fasta file, which were used as
input for phylophlan to cross with its marker genelist.

Now, workflow has been updated and GTDB-Tk is preferred over Phylophlan. GTDB-Tk provides phylogenetic information
without the need for annotation fasta files provided as input.
Interactive Tree of Life (iTOL) is used for visualizing the generated phylogenetic trees.

- D1 Dataset
Planctomycetota, Pseudomonadota, Actinomycetota are the most common phyla among bacteria
High quality bins are Rhodobacteraceae and Acidimicroblia

- D3 Dataset
Pseudomonadota, Actinomycetota, Marinisomatoda, SAR324 most common phyla among bacteria
High quality bins are Woeseiaceae, Nitrospinia among others. Nitrospinia is particularly important since members
of this taxon are nitrite-oxidizing and can function in low oxygen environments (appropriate for hypoxic samples).

Overall, D3 shows higher taxonomic diversity, as more phyla are represented. This could be interpreted as hypoxic
environment requiring greater metabolic diversity, with organisms capable to function anaerobically.
On the other hand, D3 has more 'problematic' bins, and that can inflate its apparent diversity.

In any case, the 2 datasets clearly differ in taxon representation, which is reassuring since the vast difference
between the 2 sampling environments should have been also reflected in the taxonomy.

Archaeal community comparisons are difficult due to quality issues in those bins for both datasets.


### Mapping
In order to assess expression within the community and expand beyond genomic information, it is valid to leverage
metatranscriptomic data to determine which taxa are metabolically active and therefore more influencial in the
properties of the microbial communities of interest. Additionally, identifying particular genes being highly
active can prove essential in understanding biological properties of a microbial community.
BWA was used to align the RNA reads to the metagenomic-assembled genomes.

Notably, outputs for all bins indicate a very small percentage of total RNAs present for each bin.

- D1 (Oxic): 606089 mapped reads out of 45053333 total reads (1.34%)
- D3 (Hypoxic): 426977 mapped reads out of 46227082 total reads (0.92%)

Unmapped reads are the vast majority, therefore our genomic bins probably represent a tiny fraction of the total
microbial diversity. Additionally, some organisms may be in dormant state (or very lowly active) metabolically,
therefore even though we can reconstruct their genome, we do not spot any activity. Similarly, active species may
not have been successfully reconstructed in the binning process.

Even though for both samples the mapped to unmapped ratio is very low, we observe a decreased metabolic activity
in the hypoxic environment. This may reflect biological reality (as in taxa expressing fewer genes due to stress)
or just that the active taxa in hypoxia may not be that well-represented in the bins.

Checking the most transcriptionally active bins, sorting by RPKM (Reads per Kilobase Per Million mapped reads):
- D1: High activity of Nitrosopumilus archaeon, Actinomycetota and Cyanobacteria. Thermoplasmatota is also labelled
as high activity but this is a contaminated, unreliable bin.
- D3: High activity by Nitrosopelagicus, Nitrosopumilus and Nitrospinota.


### Quantification of expression
HTSeq was used to count how many times each RNA read alignes with each corresponding gene for each bin.
Ideally, this information would be used downstream to answer questions regarding the metabolic contribution of taxa identified during this analysis.

- D1: Nitrosopumilus has the highest total counts and the highest percentage of expressed genes (~60%),
therefore this an abundant and very influencial taxon in the oxic environment sample.
Other taxa display much lower activity with similar total counts, which could be interpreted as a much more
minimal and specialized metabolic activity, or higher genomic redundance.
- D3: Nitrosopelagicus has the highest total counts and the highest percentage of expressed gene (~52%),
Nitrosopumilus remains active and abundant but with reduced gene expression, this can be interpreted as a
metabolic adaptation in a different, stressful environment compared to the oxic conditions of D1.

Q29: It is true that the dataset lacks statistical power, since there are single samples for each condition
(usually biological triplicates are the standard), mapping percentages are extremely low (<2%), which translates
to really low number of reads per gene. Still, available data allows for gene expression profiling in each
condition and the identification of highly expressed genes in well-assembled and abundant species.

Q30:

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

