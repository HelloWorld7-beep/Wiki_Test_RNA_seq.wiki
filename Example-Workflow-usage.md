The following shows an example of how the workflow may be used. This assumes you have already git cloned the repository and can open the user interface.

## 1. Setup the workflow


## 2. Import data

The data found in the following paper can be used to test the workflow:
https://currentprotocols.onlinelibrary.wiley.com/doi/full/10.1002/cpz1.1054

**Fastq files**

Change to the test folder.
The fastq data can be retrieved with `wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/004/SRR10207204/SRR10207204_1.fastq.gz` or you can open the user interface and use the import data page to import the data in with the links (as in do not include wget). This is repeated for each file:
| Commands |
|---|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/004/SRR10207204/SRR10207204_1.fastq.gz`|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/004/SRR10207204/SRR10207204_2.fastq.gz`|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/006/SRR10207204/SRR10207206_1.fastq.gz`|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/006/SRR10207204/SRR10207206_2.fastq.gz`|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/010/SRR10207204/SRR10207210_1.fastq.gz`|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/010/SRR10207204/SRR10207210_2.fastq.gz`|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/012/SRR10207204/SRR10207212_1.fastq.gz`|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/012/SRR10207204/SRR10207212_2.fastq.gz`|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/016/SRR10207204/SRR10207216_1.fastq.gz`|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/016/SRR10207204/SRR10207216_2.fastq.gz`|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/018/SRR10207204/SRR10207218_1.fastq.gz`|
|`wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR102/018/SRR10207204/SRR10207218_2.fastq.gz`|

**Annotation file**

**Reference genome**

## 3. Check options

