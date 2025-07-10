This page details how the full RNA-seq workflow works.

# Introduction
The workflow works by allowing the user to utilize the interface on the frontend to change the config file variables on the backend. The config contains variables like the user's username, email, allocation id, the paths to each set of data, and the user's preferences for the bioinformatics tools. Scripts are created and use the variables from the config file for each step. The scripts are then able to be run by by pressing a button on the frontend that calls `sbatch` on the backend thus submitting the job. The detailed explanation for each file's function is listed below.

# Files

## General Files
* [HPC_RNA_seq_interface.py](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Developer-Documentaion/_edit#hpc_rna_seq_interfacepy)
* [config.sh](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Developer-Documentaion/_edit#configsh)
* [config_read.py](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Developer-Documentaion/_edit#config_readpy)
* [makeScripts.py](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Developer-Documentaion/_edit#makescriptspy)
* [runCommands.py](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Developer-Documentaion/_edit#runcommandspy)

## Step 1 Files
* [1_quality.sh](https://github.com/HelloWorld7-beep/Wiki_Test_RNA_seq/wiki/Developer-Documentaion/_edit#1_qualitysh)

## Step 2 Files
* 2_trimming.sh

## Step 3 Files
* 3A_indexing.sh  
* 3B_mapping.sh
* 3C_bam_sort.sh

## Step 4 Files
* 4_quantification

## Step 5 Files
* 5_diff_exp_analysis.sh  
* DGE_analysis.r  
* R_setup.r
* .RNAseq-Rprofile

## Step 6 Files
* 6_enrich_analysis.sh 
* enrichment_analysis.r


***


# File Structure

       ├── 📄 HPC_RNA_seq_interface.py
       ├── 📁 0_setup
       │       ├── 📄 config_read.py
       │       ├── 📄 config.sh
       │       ├── 📄 makeScripts.py
       │       └── 📄 runCommands.py
       ├── 📁 1_quality
       │       ├── 📄 1_quality.sh
       │       └── workflow_label
       │           ├── 📄 *.zip
       │           ├── 📄 *.html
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

***


### HPC_RNA_seq_interface.py
**Location:** HPC-RNA-seq

**Function:** The python file that runs the console user interface. The user interface is created with Urwid.


***


### config.sh
**Location:** HPC-RNA-seq/0_setup

**Function:** Stores the variables for the workflow.


***

### config_read.py
**Location:** HPC-RNA-seq/0_setup

**Function:** Reads in and writes out to the config file.

***

### makeScripts.py
**Location:** HPC-RNA-seq/0_setup

**Function:** Writes the scripts out to their appropriate directory.

***

### runCommands.py
**Location:** HPC-RNA-seq/0_setup

**Function:** Runs command line commands like sbatch, squeue, scancel, userinfo, mkdir, ls, and wget to assist the functionality in the interface.

***

### 1_quality.sh
**Location:** HPC-RNA-seq/1_quality

**Function:** Runs quality assessment reads of the user's raw reads.

**Options**:
 
         none


**Input**:

         1. data/workflow_label/*.fastq  : the user's raw data in fastq format

**Output**:
        
         1. 1_quality/workflow_label/*.zip  :  zip files for each read containing -

                                               1. an html fastqc quality assessment 
                                               2. a text fastqc quality assessment 
                                               3. a text summary
                                               4. images
                                               5. icons

         2. 1_quality/workflow_label/*.html :  html files for each read containing a fastqc quality assessment containing 

                                               * Basic Statistics Per base sequence quality
                                               * Per sequence quality scores
                                               * Per base sequence content
                                               * Per sequence GC content
                                               * Per base N content
                                               * Sequence Length Distribution
                                               * Sequence Duplication Levels
                                               * Overrepresented sequences
                                               * Adapter Content

