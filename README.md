# Overview

This repository contains a workflow for the analysis of CRISPR/Cas genome-editing experiments using amplicon sequencing data.

The pipeline processes paired-end amplicon sequencing datasets generated on Illumina platforms (2 × 150 bp or 2 × 300 bp).

The workflow is implemented using Snakemake, providing a reproducible and scalable framework for data processing. All software dependencies are managed through dedicated Conda environments, facilitating installation and ensuring reproducible execution across different computing environments.

The pipeline consists of two main steps:

1. Read preprocessing and primer trimming using FastQC and Cutadapt.
2. Genome-editing quantification using CRISPResso2.

The workflow supports the analysis of both on-target and off-target loci.

## Step 1 – Read preprocessing and primer trimming

This part of the workflow processes paired-end amplicon sequencing reads prior to editing analysis. Raw sequencing data are first assessed using FastQC for quality control. Reads are then trimmed with Cutadapt, which identifies the expected forward and reverse primer sequences at the 5′ end of R1 and R2 reads, respectively, using predefined overlap and mismatch parameters. Primer sequences are retained while any upstream sequence is removed. Read pairs for which one or both primer sequences cannot be detected are discarded to ensure that only correctly amplified targets are included in downstream analyses. Following trimming, quality control is performed again using FastQC to evaluate trimming efficiency, read retention, and overall sequence quality after preprocessing.

## Step 2 – Genome-editing quantification

Trimmed reads are analysed using CRISPResso2 to quantify genome-editing outcomes. Editing frequencies are calculated using the default CRISPResso2 parameters, considering insertions, deletions, and nucleotide substitutions within the quantification window centred on the predicted nuclease cleavage site. The pipeline supports the analysis of both on-target and off-target amplicons, providing editing efficiencies and mutation profiles for each target locus. The resulting outputs enable the assessment of genome-editing activity and editing specificity across all analysed samples.

## Workflow

```Text
*(input)*
FASTQ.gz files (paired-end Illumina sequencing)
  ↓
FastQC
  ↓
Cutadapt
  ↓
FastQC
  ↓
*(intermediate output)*
Trimmed FASTQ 
  ↓
CRISPResso2
  ↓
*(output)*
HTML reports and alignment files
```


# How to run it ? 

## Repository structure
```text
├── 00-pipeline
│   ├── crispresso.snakemake
│   ├── crispresso.yaml
│   └── fastqc_cutadapt.yaml
│   ├── samples.schema.yaml

├── sampleInfo.txt

├── Repository contains Fastq.gz files 
│   ├── Sample1_R1.fastq.gz
│   ├── Sample1_R2.fastq.gz
│   ├── Sample2_R1.fastq.gz
│   ├── Sample2_R2.fastq.gz
├── Repository contains other Fastq.gz files (if necessary and for example an other condition)
│   ├── Sample3_R1.fastq.gz
│   ├── Sample3_R2.fastq.gz
│   ├── Sample4_R1.fastq.gz
│   ├── Sample4_R2.fastq.gz
```
### Description

- **crispresso.snakemake**: Snakemake workflow.
- **crispresso.yaml**: Conda environment used for CRISPResso2.
- **fastqc_cutadapt.yaml**: Conda environment used for FastQC and Cutadapt.
- **samples.schema.yaml**: Schema describing the required format of the `sampleInfo.txt` file.
- **sampleInfo.txt**: File containing all sample metadata required for the analysis.


## Command line

Run this command line at the level presented previously

```bash
snakemake -s 00-pipeline/crispresso.snakemake -k -j <N_THREADS> --use-conda --conda-prefix ./env --conda-frontend mamba
(-j <N_THREADS> -> Replace <N_THREADS> with the number of CPU threads you wish to use.)
```

## Required information in sampleInfo.txt 

If you rename this file, change it in 00-pipeline/crispresso.snakemake file.
The file must be tab-separated.

Column 1 : sampleName
Column 2 : R1_file (Path to the FASTQ file (relative to the execution directory))
Column 3 : R2_file (Path to the FASTQ file (relative to the execution directory))
Column 4 : gRNA_name (without PAM)
Column 5 : gRNA_seq
Column 6 : Amplicon_seq
Column 7 : Primer_Forward
Column 8 : Primer_Reverse


# Supplementary Information 

## Data 
Raw data are available in SRA (BioProject ID: PRJNA1484821)

## Software Versions 
- FastQC v0.12
- Cutadapt v4.9
- CRISPResso2
