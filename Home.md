# Workflow Overview
Welcome to the RNA-seq workflow repository! This repository is intended to provide a streamlined high power computing (HPC) automated workflow template for **bulk RNA-seq analysis for paired-end reads**. In other words, it automates the steps of RNA-seq analysis, so a user doesn't have to code them from scratch. Currently, it has been designed for the Anvil supercomputer and does not require extensive knowledge of programming, the command line, or HPC to use. It includes six automated steps and an associated file structure. 

A user can clone the repo and run the HPC RNA-Seq user interface to:
* setup their workflow
* edit options for each step
* create a script to perform the step 
* run the script as a job on the supercomputer
* retrieve output from their jobs

## Goals
The first half of the workflow determines the sequence of bases and quantity of RNA molecules in a sample at a given time. The second half uses this information to determine:
1. The number of reads associated with a gene (**Quantifying Gene Expression**)
2. The difference in gene expression between groups (**Differential Expression Analysis**)
3. If genes are overrepresented compared to what’s expected (**Gene enrichment analysis**)


## Steps
The following steps outline what processes the workflow performs and with what tools.
1. Quality assessments of raw reads with _fastqc_
2. Trimming raw reads with _trimmomatic_
3. Mapping raw reads to an indexed genome with _hisat2_
4. Quantifying gene expression with _featureCounts_
5. Gene Expression Analysis using _R_
6. Functional Enrichment Analysis using _R_

## File Structure
The file structure shows where the user would place their data, where they can find the output for each step, and how they can run the user interface. 

           ├── 📄 HPC_RNA_seq_interface.py
           ├── 📁 0_setup
           │       ├── 📄 config_read.py
           │       ├── 📄 config.sh
           │       ├── 📄 makeScripts.py
           │       └── 📄 runCommands.py
           ├── 📁 1_quality
           │       ├── 📄 1_quality.sh
           │       └── workflow_label
           ├── 📁 2_trimming
           │       ├── 📄 2_trimming.sh
           │       └── workflow_label
           ├── 📁 3_mapping 
           │       ├── 📄 3A_indexing.sh
           │       ├── 📄 3B_mapping.sh
           │       ├── 📄 3C_bam_sort.sh
           │       └── workflow_label
           ├── 📁 4_quantification
           │       ├── 📄 4_quantification.sh
           │       └── workflow_label
           ├── 📁 5_diff_exp_analysis
           │       ├── 📄 5_diff_exp_analysis.sh
           │       ├── 📄 DGE_analysis.r
           │       ├── 📄 R_setup.r
           │       └── workflow_label
           ├── 📁 6_enrich_analysis
           │       ├── 📄 6_enrich_analysis.sh
           │       ├── 📄 enrichment_analysis.r
           │       └── workflow_label
           ├── 📁 data
           │       └── workflow_label
           │           ├── 📄 reference_genome.gtf
           │           ├── 📄 reference_genom.fa
           │           ├── 📄 *.fastq
           └── 📁 tools
                   ├── 📂Trimmomatic-0.39

