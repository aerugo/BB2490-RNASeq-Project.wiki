## February 17th 2016
We settled on GitHub both for hosting code and logbooks. Since the rest of the group were not very familiar with Git, we had a little workshop this afternoon where we set up the GitHub repo. We also decided on Python and Bash as our go-to scripting languages and set up the IDE PyCharm on Amy's and Tobias's computers. We also made sure that UppMax has Git installed. 

## February 19th 2016
Meeting with Olof after seminar. 
To reduce memory footprint and computational time we will restrict to 3 individuals, rather than 8.
First step will be to remove adapters, check quality and other preprocessing. 
We discussied how we would do subsampling. Current idea is that sampling will be done after processing but before mapping.
Each sample was sequenced on 8 different lanes, four from each flow cell.

## February 23d 2016
I worked on preprocessing with Sailendra this afternoon. We started by becoming familiar [with the data](https://github.com/aerugo/BB2490-RNASeq-Project/wiki/Overview-of-data). It is structured as follows:

```
|
|-- Flowcell 1: 130104_SN866_0197_AC1DLVACXX
|   |-- SN_10_LPS: Sample from person 1, treated with LPS
|   |   `-- Paired end reads in fastq format from four lanes of flowcell 1, adapter with tag CGATGT.
|   |-- SN_10_UNST: Sample from person 1, untreated
|   |   `-- Paired end reads in fastq format from four lanes of flowcell 1, adapter with tag ATCACG.
|   |-- SN_11_LPS: Sample from person 2, treated with LPS
|   |   `-- Paired end reads in fastq format from four lanes of flowcell 1, adapter with tag TGACCA.
|   |-- SN_11_UNST: Sample from person 2, untreated
|   |   `-- Paired end reads, fastq format from four lanes of flowcell 1, adapter with tag TTAGGC.
|   |-- SN_12_LPS: Sample from person 3, treated with LPS
|   |   `-- Paired end reads in fastq format from four lanes of flowcell 1, adapter with tag GCCAAT.
|   |-- SN_12_UNST: Sample from person 3, untreated
|   |   `-- Paired end reads, fastq format from four lanes of flowcell 1, adapter with tag ACAGTG.
`-- Flowcell 2: 130104_SN866_0198_BC1DAYACXX
    |-- SN_10_LPS: Sample from person 1, treated with LPS
    |   `-- Paired end reads in fastq format from four lanes of flowcell 2, adapter with tag CGATGT.
    |-- SN_10_UNST: Sample from person 1, untreated
    |   `-- Paired end reads in fastq format from four lanes of flowcell 2, adapter with tag ATCACG.
    |-- SN_11_LPS: Sample from person 2, treated with LPS
    |   `-- Paired end reads in fastq format from four lanes of flowcell 2, adapter with tag TGACCA.
    |-- SN_11_UNST: Sample from person 2, untreated
    |   `-- Paired end reads, fastq format from four lanes of flowcell 2, adapter with tag TTAGGC.
    |-- SN_12_LPS: Sample from person 3, treated with LPS
    |   `-- Paired end reads in fastq format from four lanes of flowcell 2, adapter with tag GCCAAT.
    |-- SN_12_UNST: Sample from person 3, untreated
        `-- Paired end reads, fastq format from four lanes of flowcell 2, adapter with tag ACAGTG.
```

####Project plan
We came up with a plan for the first part of the experiment, described below.

#####Subsampling

After seeing how the data is structured, we decided that the easiest way to do subsampling would be to select only a subset of the lanes. By first using lane 1 from both flowcells, then using lane 1 and 2, then 1,2 and 3 and so forth. This would let us compare the results of using 25%, 50%, 75% and 100% of the data.

#####Preprocessing

First, we'll trim possible adaptor sequences from the reads. Often, the adaptors are sequenced partially or completely. Keeping them of the reads complicates mapping, and hence they should be removed. [Cutadapt](https://cutadapt.readthedocs.org/en/stable/) is a commonly used tool to remove adapter sequences, primers, poly-A tails and other types of unwanted artifacts from reads. Cutadapt can take the adapter tag sequence stated in the filename of the fastq files as input. Low quality reads should also be removed, and [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is commonly used filter reads based on quality. FastQC also provides analysis of reads based on quality and other factors. A [preliminary analysis of `SN10_UNST_ATCACG_L001_R2`](https://cdn.rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/2016-02-23/20160223-SN10_UNST_ATCACG_L001_R2-fastqresult.html) with FastQC ([see script](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/fastqc.sh)) shows that avarage base quality score per read is over 25 for the vast majority of reads, and that there is a non-random distribution of per base sequence content at the beginning of many of the reads. This indicates that there is probably an adapter sequence present. 

The wrapper [TrimGalore](http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/) combines cutadapt and fastQC in a single command. We used this in a [bashscript](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/trimming.sh), which we tried out on `SN10_UNST_ATCACG_L001_R2` to compare with the FastQC analysis of the raw reads. We put this job in queue on Uppmax.

Command used was:
`trim_galore -a ATCACG -a2 ATCACG -q 25 --stringency 1 --paired --length 25 -o ${output} ${input}SN10_UNST_ATCACG_L001_R1_001.fastq.gz ${input}SN10_UNST_ATCACG_L001_R1_002.fastq.gz`

#####Mapping and post-processing

We are planning to use STAR for mapping and will then filter based on mapping quality with SAMTools.

#####Differential Expression

After the steps above are complete, we will have 6 BAM files - treated and untreated samples from three subjects.

#####Allele specific expression

How this will be done is yet to be determined.

##February 23d 2016 – Supplemental

TrimGalore job on Uppmax of `SN10_UNST_ATCACG_L001_R2` finished. These were the results:

```
=== Summary ===

Total reads processed:              14,841,304
Reads with adapters:                 4,687,190 (31.6%)
Reads written (passing filters):    14,841,304 (100.0%)

Total basepairs processed: 1,484,130,400 bp
Quality-trimmed:              54,195,694 bp (3.7%)
Total written (filtered):  1,416,848,833 bp (95.5%)

=== Adapter 1 ===

Sequence: ATCACG; Type: regular 3'; Length: 6; Trimmed: 4687190 times.

No. of allowed errors:
0-6 bp: 0

Bases preceding removed adapters:
  A: 28.5%
  C: 29.8%
  G: 26.2%
  T: 15.5%
  none/other: 0.0%
```

Results look promising. I ran a full FastQC analysis on pre-processed data for `SN10_UNST_ATCACG_L001_R2` using same [bash script](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/fastqc.sh) as before.
[Results in the FastQC report](https://cdn.rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/2016-02-23/fastq_results_trimgalore_SN10_UNST_ATCACG_L001_R2/SN10_UNST_ATCACG_L001_R1_001_val_1.fq_fastqc.html) show that only reads of sufficient quality are now included, however there is still not equal distribution of bases at beginning of reads. Have the adapters not been correctly removed?

## February 25th 2016

TrimGalore can autodetect adapters to remove. I tried to trim the reads using that feature, rather than passing the tag sequence. This did not affect the nucleotide distribution in the beginning of the reads, but it did remove some overrepresented kmer sequence at the end of the reads. See [kmer content of unprocessed reads](https://cdn.rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/2016-02-23/fastq_results_raw_SN10_UNST_ATCACG_L001_R2/SN10_UNST_ATCACG_L001_R1_001_fastqc.html#M11) vs [kmer content of processed reads with TrimGalore without specified adapter](https://cdn.rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/2016-02-23/fastq_results_raw_SN10_UNST_ATCACG_L001_R2/SN10_UNST_ATCACG_L001_R1_001_fastqc.html). This made us notice that the [results we got when using the tag for the adapter sequence](https://cdn.rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/2016-02-23/fastq_results_trimgalore_SN10_UNST_ATCACG_L001_R2/SN10_UNST_ATCACG_L001_R1_001_val_1.fq_fastqc.html#M11) have a very strange kmer content in the same region, so we'll discard that data for now.