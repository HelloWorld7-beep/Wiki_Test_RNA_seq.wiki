This page details how the full RNA-seq workflow works.

# Introduction
The workflow works by allowing the user to utilize the interface on the frontend to change the config file variables on the backend. The config contains variables like the user's username, email, allocation id, the paths to each set of data, and the user's preferences for the bioinformatics tools. Scripts are created and use the variables from the config file for each step. The scripts are then able to be run by by pressing a button on the frontend that calls `sbatch` on the backend thus submitting the job. The detailed explanation for each file's function is listed below.

# Files

## General Files
* HPC_RNA_seq_interface.py
* config.sh
* config_read.py
* makeScripts.py
* runCommands.py

## Step 1 Files
* 1_quality.sh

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


### HPC_RNA_seq_interface.py
**Location:** HPC-RNA-seq

**Function:** The python file that runs the console user interface. The user interface is created with Urwid.

### config.sh
**Location:** HPC-RNA-seq/0_setup

Function: Stores the variables for the workflow.

### config_read.py
Location: HPC-RNA-seq/0_setup
