This page details how the full RNA-seq workflow works.

# Introduction
The workflow works by allowing the user to utilize the interface on the frontend to change the config file variables on the backend. The config contains variables like the user's username, email, allocation id, the paths to each set of data, and the user's preferences for the bioinformatics tools. Scripts are created and use the variables from the config file for each step. The scripts are then able to be run by pressing a button on the frontend that calls `sbatch` on the backend thus submitting the job. The detailed explanation for each file's function is listed below.

# Files

## General Files
* HPC_RNA_seq_interface.py
* config.sh
* config_read.py
* makeScripts.py
* runCommands.py
* Buildfile
* bioconductor.sif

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
* DGE_analysis.Rmd

## Step 6 Files
* 6_enrich_analysis.sh 
* enrichment_analysis.r
* enrichment_analysis.Rmd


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

### Buildfile
**Location:** HPC-RNA-seq

**Function:** Builds a container image that contains the R tools necessary for Steps 5 and 6.

***

### bioconductor.sif
**Location:** HPC-RNA-seq

**Function:** A container image containing the R tools necessary for Steps 5 and 6. If the scripts for 5 or 6 cannot find the container image, they will build the image first.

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

|   |   |
|---|---|
|**Location:** |HPC-RNA-seq/1_quality|
|**Function:** |Runs a quality assessment of the user's raw reads.|
|**Tools:**|FastQC|
|**Options**:  |none|
|**Input**:    |data/workflow_label/*.fastq  : the user's raw data in fastq format|
|**Output**:   |[1] 1_quality/workflow_label/*.zip  :  zip files for each read containing -<br /><br />1. an html fastqc quality assessment<br />2. a text fastqc quality assessment<br /> 3. a text summary<br />4. images<br />5. icons<br /><br />[2] 1_quality/workflow_label/*.html :  html files for each read containing a fastqc quality assessment containing<br /><br />* Basic Statistics Per base sequence quality<br />* Per sequence quality scores<br />* Per base sequence content<br />* Per sequence GC content<br />* Per base N content<br />* Sequence Length Distribution<br />* Sequence Duplication Levels<br />* Overrepresented sequences<br />* Adapter Content

### 2_trimming.sh

|   |   |
|---|---|
|**Location:** |HPC-RNA-seq/2_trimming|
|**Function:** |Trims the user's raw reads.|
|**Tools:**|Trimmomatic|
|**Options**:  |min_trim_len: the minimum trimming length |
|**Input**:    |data/workflow_label/*.fastq  : the user's raw data in fastq format|
|**Output**:   |[1] 2_trimming/workflow_label/*_P_1.fastq  :  forward paired filtered reads<br /><br />[2] 2_trimming/workflow_label/*_U_1.fastq  :  forward unpaired filtered reads<br /><br />[3] 2_trimming/workflow_label/*_P_2.fastq  :  reverse paired filtered reads<br /><br />[4] 2_trimming/workflow_label/*_U_2.fastq  :  reverse unpaired filtered reads

### 3A_indexing.sh

|   |   |
|---|---|
|**Location:** |HPC-RNA-seq/3_mapping|
|**Function:** |Indexes the user's reference genome.|
|**Tools:**|Hisat2|
|**Options**:  |none|
|**Input**:    |data/workflow_label/*.fa  : the user's reference genome in fa format|
|**Output**:   |[1] 3_mapping/genome.#.ht2 :  index files of the user's reference genome |

### 3B_mapping.sh

|   |   |
|---|---|
|**Location:** |HPC-RNA-seq/3_mapping|
|**Function:** |Map the user's trimmed paired reads to the indexed reference genome.|
|**Tools:**|Hisat2|
|**Options**:  |none|
|**Input**:    |[1] 2_trimming/*_P_*.fastq  : the user's trimmed paired reads<br /><br />[2] genome.#.ht2 :  index files of the user's reference genome |
|**Output**:   |[1] 3_mapping/*.sam : files to store the sequence alignment data for each read pair |

### 3C_bam_sort.sh

|   |   |
|---|---|
|**Location:** |HPC-RNA-seq/3_mapping|
|**Function:** |Convert the sam files from 3B into sorted bam files.|
|**Tools:**|Samtools|
|**Options**:  |none|
|**Input**:    |[1] 3_mapping/*.sam : files to store the sequence alignment data for each read pair |
|**Output**:   |[1] 3_mapping/*sorted.bam : sorted bam files created from the sam files |

### 4_quantification.sh

|   |   |
|---|---|
|**Location:** |HPC-RNA-seq/4_quantification|
|**Function:** |Quantify the mapped reads.|
|**Tools:**|FeatureCounts|
|**Options**:  |none|
|**Input**:    |[1] 3_mapping/*sorted.bam : sorted bam files created from the sam files <br /><br />[2] data/workflow_label/*.gtf : the user's annotation file in gtf format|
|**Output**:   |[1] 4_quanitification/*.txt : text files containing the quantification of the mapped reads from featureCounts <br /><br />[2] 4_quantification/*_clean.txt : contains just the counts from the featureCounts files <br /><br />[3] 4_quantification/genes.txt : contains just the gene ids<br /><br />[4] matrix_workflow_label: the gene count matrix created from the genes.txt and *_clean.txt files

### 5_diff_exp_analysis.sh

|   |   |
|---|---|
|**Location:** |HPC-RNA-seq/5_diff_exp_analysis|
|**Function:** |Performs Differential Gene Analysis using the gene count matrix|
|**Tools:**|-|
|**Options**:  |none|
|**Input**:    |[1] bioconductor.sif : a container image file containing the r tools necessary for steps 5 and 6 <br /><br />[2] DGE_analysis.r : the r script performing the DGE analysis|
|**Output**:   |[1] refer to DGE_analysis.r |

### DGE_analysis.r

|   |   |
|---|---|
|**Location:** |HPC-RNA-seq/5_diff_exp_analysis|
|**Function:** |Performs Differential Gene Analysis using the gene count matrix|
|**Tools:**|bioconductor/3.20, DESeq2, ggplot2, EnhancedVolcano, pheatmap |
|**Options**:  |groups: the treatment groups of the user's data, ex: TreatmentA, TreatmentB, Control<br /><br /> data_labels: unique labels for each bam file, ex: TreatmentA_1, TreatmentA_2, TreatmentB_1, TreatmentB_2, Control_1, Control_2<br /><br /> data_description: labels to assign each file to a group, ex : TreatmentA, TreatmentA, TreatmentB, TreatmentB, Control, Control<br /><br />filt_reads: the minimum threshold for filtering reads for DESeq<br /><br />comparison_of_interest: the treatment groups being compared in the analysis, ex: TreatmentA vs. Control<br /><br />ev_plot: indicates if an Enhanced Volcano plot should be created<br /><br />ma_plot: indicates if an MA plot should be created<br /><br /> heatmap: indicates if a heatmap should be created
|**Input**:    |[1] matrix_workflow_label: the gene count matrix created from the genes.txt and *_clean.txt files in step 4 |
|**Output**:   |[1] DEG_Comparison_strict.csv : the Differentially Expressed Genes as a table in csv format<br /><br />[2] Down_Comparison_strict.csv : the Down-regulated Differentially Expressed Genes as a table in csv format<br /><br />[3] Up_Comparison_strict.csv: the Up-regulated Differentially Expressed Genes as a table in csv format<br /><br /> [4] DGE_summary.txt : summary of the Differential Gene Analysis including adjusted p-value, log2 fold changes (LFC), outliers, and low counts<br /><br />[5] Comparison.txt: summary of the Differential Gene Analysis specifically looking at the comparison of interest<br /><br />[6] PCA_plot.png : Principal Component Analysis (PCA) plot <br /><br /> [7] EnhancedVolcano_plot.png : Enhanced Volcano plot <br /><br /> [8] MA_plot (pdf, png) : MA plot <br /><br /> [9] Heatmap (pdf, png) : Heatmap

### 6_enrich_analysis.sh

|   |   |
|---|---|
|**Location:** |HPC-RNA-seq/6_enrich_analysis|
|**Function:** |Performs Functional Enrichment Analysis |
|**Tools:**| -|
|**Options**:  |none|
|**Input**:    |[1] bioconductor.sif : a container image file containing the r tools necessary for steps 5 and 6 <br /><br />[2] enrichment_analysis.r : the r script performing the functional enrichment analysis|
|**Output**:   |[1] refer to enrichment_analysis.r

### enrichment_analysis.r

|   |   |
|---|---|
|**Location:** |HPC-RNA-seq/6_enrich_analysis|
|**Function:** |Performs Functional Enrichment Analysis through Over-representation analysis |
|**Tools:**|bioconductor/3.20, org.At.tair.db, enrichplot, clusterProfiler, biomaRt, tidyverse |
|**Options**:  |biomart_database: the database that stores the genome information for the user's species<br /><br />biomart_host: the website that hosts the biomart databse<br /><br />biomart_dataset: the desired dataset in the biomart database|
|**Input**:    |[1] 4_quantification/matrix_workflow_label: the gene count matrix created from the genes.txt and *_clean.txt files in step 4<br /><br />[2] 5_diff_enrich_analysis/Up_Comparison_strict.csv
|**Output**:   |[1] diff_genes_up.tsv : the genes from the Up-DEG table from step 5<br /><br />[2] go_results_up.csv : simplified over-representation analysis results<br /><br />[3] ORA_bar_plot.png : over-representation analysis bar plot<br /><br />[4] ORA_dot_plot.png : over-representation analysis dot plot<br /><br /> [5]ORA_emap_plot.png : over-representation analysis enrichment map

