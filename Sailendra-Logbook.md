#Day -1#
Log book

#Day 2: Feb 18 2016 ##

##Project Title and intial feel of the project##

First Observation: Title : The effect of sub-sampling of large RNA-seq data sets on gene expression analysis

Keywords: Subsampling, large RNAseq, gene expression analysis

###Introduction:###

Diagnosis the problem:
* Normal blood cells from individuals were collected and a part treated with LPS while other untreated
* A high depth sequencing experiments performed in these LPS treated and normal sample
* Rather few gene expression observed. Hypothetically, a high sequencing leading to inability to identify differentional status 

###Aim####
* Differential expressed and Allele specific genes should be repored using approproate methods and guidelines

###Methods and Materials####
* Subsampling of Reads
* 30 - 70% of data take into consideration and perform the DE and ASE. 
* 2 folds improvements --> less reads to be aligned and more more meaningful interpretstion?

What is subsampling and how can you make sampling such that it represents the true population?
* Selection of the sample such that it characterizes population.

* How are previous study done in in this case? 
* Why does sampling matters ?
* How do you proceed?
 take 30%,40%,50%,60%,70% of reads and do Trimming, QC, Alignment, DE, ASE of the reads?
* 8 samples X 5 times run the pipelines?
 
Pipleines:
* Preprocessing : 
* Step 1: Removal of adapters, low quality reads with q values less than some parameters; 
* Tools in consideration -->Trimgalore, Cutadapt
* Step 2: Quality Control of the trimmed reads 
* Tools in consideration FASTQC

Sanity check

###Alignment and Mapping###

* Various mappers BWA, bowtie2, STAR, Tophat, 
* But given the RNASeq data we have to consider take into consideration of spliced reads and computation time for the mapping the reads

* QC of the mapping 
* How good are our read maps?
* Where do they align?
* How much of the genome is covered? 
* Spliced site informations?

Tools: HS metrices, Samtools 

* Differential gene expression analysis:
* Find the expression fold change and p value of the differential expressed genes
* Does this make sense?
* How would the subsampling effect the differential expressed genes efect?

Allele specific expression 
* What is allele specific expression?
* Allele specific expression is the difference in the paternal and maternal haplotype from an individual. ## Very very intersting  

# Day- 3: Feb 19 2016#
We further more discussed the project in detail with teacher regarding basic ideas and motive of project. Intailly, I felt the project is vague in sense that my major concern is as we sequence more the better would be results be. However, due to increased sequencing, it kinda of obsucures the major signal. Thus a subsampling technique, which would in principle implicate similar properties as population will provide better signal to noise ratio. This would in turn lead to better identification of gene expression and allele specific expression. 

Furthermore, I was confused about allele specific expressions. Through discussion in my own words, allele specific expression can be described as expression of paternal and maternal allele in an inddividual. Basically, an individual would have two set of chromosome; each arising from father and mother and in genral case a haloptype would be build based on the above information. However, I have to figure out how could paternal and maternal side of expression would be determined from RNA-seq data.

## General experimental design from RNAseq ##:
* 3 sample of each such that there are 6 replicates
* 2 group for Differential expression
* 6 individual sample with allele specific expression.

# Day 3 and 4 : 20/21 Feb 2016##

##Literature review and brief summary of each papers##

[Effects of subsampling on characteristics of RNA-seq data from triple-negative breast cancer patients][1] (http://cjcjournal.biomedcentral.com/articles/10.1186/s40880-015-0040-8)

* Keypoints :
* Subsampling of RNA reads represented a biological simulation albet in low coverage depth
* Saturation result -> 32 Million average sequencing depth and 46 million reads for an individual
* Moment in statistics would mean quantitative measures. Higher moment of expressed genes are better measures than mean of expressed genes

Triple negative breast cancer cells (TNBC) and triple negative breast cancer free (TNBC-free) samples RNA sequenced data were analyzed. Each samples' read were repeatedly subsampled to on mapped read to obtained subsamples with different sequencing depths.RNA-seq count distibution for expressed genes were studied. A subsampling technique called as Depth of Sequencing Iterative Reduction Estimator
(DESIRE) was introduced.

###Basic principle of DESIRE ###
Systematically, bootstapping using *f* fraction of read data from whole dataset. Here, the data are drawn without replacement.For each sample a fraction ranging from 10%-90% of reads are drawn without replacement to give R replicates. R=24 taken on the basis of number of nodes in cluster. However, it seems it is kinda of optimal value.

[GeneiASE: Detection of condition-dependent and static allele-specific expression from RNA-seq data without haplotype information][2] (http://www.nature.com/articles/srep21134)

Talked about GeneiAse method for the detection of allele specific expression from RNAseq data from LPS treated and untreated normal blood cells. 

# Day 5: Getting hands on data : 22 Feb 2016 #

As the teacher had set data, I first wanted to get inhand with RNA seq data. My aim was to understand the reads count in each of sample. Basically, the data consists of three RNA sequenced samples- The samples were numbered as 10, 11 and 12 and consists of normal lympohodial cell treated with LPS and without LPS. Thus consisting of six samples in total. Furthermore, the data consists of each 2 flowcells thus consisting of 8 lanes: 4 lanes of each treated and 4 lanes without LPS treated. My first task was to observe the read counts in each sample. For this, I first made a noback files in proj g2015056. 

```shell
mkdir /proj/g2015056/nobackup/Subsampling
```
And using unix command as below count the individiual reads in each fastq files

```shell
 zgrep -c '^@' Sample_SN_11_UNST/S* > /proj/g2015056/nobackup/Subsample/130104_SN866_0198_BC1DAYACXX/RC_SN11_UNST
```

Here we see quite a drastic range of sequence reads in each of files. For example in flowcell "130104_SN866_0197_AC1DLVACXX" Sample10 LPS range 1 was ranged from 16.95M to 21.20M range while in other flowcell it ranged from 17.38M to 21.06M. We plotted a barplot of reads from 2 flow cells as shown in figure ![](https://rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/Readcounts.png)

# Day 6: Working together and hands on sbatch script with Hugio 23 Feb 2016#

As planned I and Hugio met at KTH to get hands on data analysis and substantiate pipelines for further analysis. Firstly, we decided to used step-wise increment of data. Specifically we decided first we will try with a single lane reads so as to optimize tools and sbatch script and subsequently scale it up with serially with two, three and four lanes of each flowcells thus constituting 25%, 50%, 75% and 100% of total reads. The main rationale behind it was this would be in principle similar to subsampling whole population of paired ends reads from whole RNA sequencing albeit in small chunks.

## Developing pipelines for analysis ##

In my opinion major task in sequencing is composed of three major parts :
* Preprocessing of reads
* Alignment and Mapping of reads
* Downstreaming analysis from mapped reads

Thus, in each step we have to rigorously determine tool's advantages and shortcomings . At first we started tentatively with listing (for preprocessing used) tools for analysis of RNA seq data.

* Preprocessing of read data

Tools in consideration : [TrimGalore] (http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/trim_galore_User_Guide_v0.3.7.pdf), [FastQC] (https://wiki.hpcc.msu.edu/display/Bioinfo/FastQC+Tutorial), [Trimmomatic] (http://bioinformatics.oxfordjournals.org/content/30/15/2114.full.pdf+html), [FastX] (http://hannonlab.cshl.edu/fastx_toolkit/index.html)

Given sequencing technologies inherienty invokes upon sequencing error such as low quality reads, adapter contaminations , it is imperative to preprocess paired end reads for minimizing erros/bias in mapping and downstreaming analyis. With few quick google searches, we saw that there were couple of preprocessing tools made. However, we figured out that the trimming process should work with paired end reads and flexible enough to work multisamples in parallel. Thus, we thought to give a try to TrimGalore. TrimGalore as wrapper around Cutadapt and FastQC to consistently apply quality and adapter trimming to FastQ files. Through simple perusual in manual we figured out it is easy to use. Howevver, intially we first determined quality of single lane paired end reads [SN10_UNST_ATCACG_L001_R2](https://github.com/aerugo/BB2490-RNASeq-Project/wiki/Collaborative-notes) using a [fastqc script](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/fastqc.sh). From fastq result we saw that there were some contamination from adapters. And additionally, the quality of the reads geneally got down at 3' end [results here] (https://github.com/aerugo/BB2490-RNASeq-Project/tree/master/results/2016-02-23/fastq_results_raw_SN10_UNST_ATCACG_L001_R2). Thus we proceed to use trimgalore to remove low quality reads. TrimGalore can take on parameters such as read quality scores, adapter sequences, minimum number of match between adapeters and reads . A [sbatch script for Trimgalore] (https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/trimming.sh) is provided herein.

* Alignment and Mapping of Reads: Tools in consideration [BWA] (http://arxiv.org/pdf/1303.3997v2.pdf), [bowtie 2](http://dx.doi.org/10.1038/nmeth.1923), [STAR] (http://bioinformatics.oxfordjournals.org/content/early/2012/10/25/bioinformatics.bts635.full.pdf+html), [TopHat 2](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4053844/pdf/gb-2013-14-4-r36.pdf)

One of important characterstic of RNA sequencing mapping is efficient evaluation of splice isoforms from Sequencing. Given mapper we have and also based on some literature as well as course work, we intially have come to use STAR as mapping tools. However, it would be necessary to give some plausible and valid arguments for this selections. Additionally, we have to consider the computation time for each mapping tools as we are running mapping for at least 12 times within our whole study. Thus at present I would like to keep as a open argument and based on some optimization observe which tool is better

* Sanity check: Quality control of mapped reads

Based on mapper, we would use [samtools](http://samtools.sourceforge.net/) to filter low mapping regions as well as duplicated reads in mapped BAM files. At present we expect to output six BAM files for each of samples which is then incremented to cover up 50%, 75% and 100% of dataset.

* Downstreaming analysis of mapped reads

** Differential expression analysis : Tools in consideration 
[DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html), [edge] (https://www.bioconductor.org/packages/3.3/bioc/vignettes/edge/inst/doc/edge.pdf), [cuffdiff] (http://cole-trapnell-lab.github.io/cufflinks/cuffdiff/)

These are preliminary list of tools in differential expression analysis. Based on lecture our prefrences are on DESeq2.However we should have aliterature review on this.

* Allele specific expression

Tool recommended : [GeneAsie] (http://www.nature.com/articles/srep21134)

### working scheme ###

Based on single sample lane we will optimize our pipleine and run in all of samples serially to give the DE expressed genes and ASE in RNA seq data. It would be interesting how paramertes such as coverage depth, DE and ASE would change for each of subsampled RNAseq data.


# Day 9: Working together and hands on sbatch script with Hugio and Tobias 26 Feb 2016#

Today we started with presentation seminar of works we have done so far. The links to [presentation slides] (https://docs.google.com/presentation/d/1NWx8TpVB4qenj-PjjV_0ftvjh8tmLVHG0ITJtrUTbjI/edit#slide=id.p) can be seen here. As pointed earlier in diary and subsequent analysis of reads, there seems to unequal distribution of reads sequencing in different samples. Hence the earlier subsampling approach of taking one lanes from each samples could be inefficient subusampling strategies. We discussed about other alternative methods that can be used to subsampling. One method that we thought could work subsampling from the sample with the lowest read sequencing depths and subsequently accommodating other samples based on read depths of these samples. However, in order to follow and subsequently run all samples in once, we needed a optimized methods. Thus we sat down and starting running some codes on preprocessing and mapping of reads from one sample SN_10 for both unstimulated and stimulated conditions.

## Writing and combining sbatch scripts for preprocesing of reads from many fastq files

I worked in sbatch script to get trimmed reads from different fastq files from different samples. Following our discussion about adapters sequences, we activated TrimGalore autoadapter finder command to find reads from 1 sample i.e SN10 in both conditions (Stimulated and Unstimulated) . The [sbatch script] (https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/trimming.sh) produces trimmed reads from the input raw fastq formats. 

## Mapping and Alignment of trimmed reads ##

Following our course with mapping tools, we finally settled for STAR mapping alignments. The salient features of mapping tools are with general literature review we found most of RNA sequencing analysis are using STAr aligners and these seems to work better to find alternate splincing sites better than other tools. However, the mapping tools needs few other parameters settled before real mapping of trimmed reads. We browsed through [user manual] (http://labshare.cshl.edu/shares/gingeraslab/www-data/dobin/STAR/STAR.posix/doc/STARmanual.pdf) in order to get our work cut out.

### Generating genome indexes for mapping files ###

We started out with indexing of reference human genomes for mapping. For this we had to have Reference human genome. For this we took ENSEMBL Reference human genome database, [Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz] (ftp://ftp.ensembl.org/pub/release-83/fasta/homo_sapiens/dna/) from ENSEMBL database. And provided the index files as [sbatch script] (https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/star_generate_index.sh). We followed the recipe as have been provided in the manuals. However, it has to taken into consideration that we have to make the indexing as node jobs in uppmax as it took considerable computation time and space (at least 100G) was demanded in manual.

#### Mapping of trimmed reads using STAR aligner ###

Following the indexing, we made a [sbatch script] (https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/star_mapping.sh) to map trimmed reads into reference genomes. This is taking considerable time and hopefully we are planning to parallelize the methods in order to map multiple samples at once. 

# Day 10/11 Resolving issues with Indexing and Mapping with STAR #
Past two days, I have been working to resolve some issues caused with indexing and mapping of reads with STAR mappers. Last Friday, we have submitted script to index Homo-sapiens.GR.38 dna assembly for following mapping of STAR. However, upon careful and repeated perusual of STAR manual, I figured out that we have not supplied indexing with gtf files for indexing. Thus, I first downloaded ENSEMBL [GR.Ch38] (ftp://ftp.ensembl.org/pub/release-83/gtf/homo_sapiens) files into nobackup folder in proj g2015058. Then subsequently, adjusted parameter into indexing script as:

```shell
STAR --runMode genomeGenerate --genomeDir ${output} --genomeFastaFiles ${input}Homo_sapiens.GRCh38.dna.primary_assembly.fa --sjdbGTFfile ${input}Homo_sapiens.GRCh38.83.gtf --runThreadN 8
```

My rationle for using the GTF file is that we have GTF file available for indexing and as it has been reported in the manual, supplying of GTF files improves the splicing junction indexing. However, this meant rerunning indexing command again which was cumbersome as well. However I successfully ran indexing of with the indexing till the time I am writing my diary.

This also meant re running mapping script again. But before that I looked into the earlier SAM files that was mapping files from previous runs. I specifically noticed that alignment in the main files were relatively lesser than ones in chimeric reads. For the investigation of aligned reads,I first converted the sam files into bam files using sam tools and used samtools and provides command as :

```shell
module load bioinfo-tools samtool
samtools -bS SN10_UNST_ATCACG_L001Aligned.out.sam > SN10_UNST_ATCACG_L001Aligned.out.bam
samtools flagstat SN10_UNST_ATCACG_L001Aligned.out.bam 
```

It gave me mapped statistics such as 

```
1246664 + 0 in total (QC-passed reads + QC-failed reads)
0 + 0 duplicates
1246664 + 0 mapped (100.00%:-nan%)
1246664 + 0 paired in sequencing
623332 + 0 read1
623332 + 0 read2
1246664 + 0 properly paired (100.00%:-nan%)
1246664 + 0 with itself and mate mapped
0 + 0 singletons (0.00%:-nan%)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```

Similar commands were also used for stimulated bam files and gave results as:

```
1371486 + 0 in total (QC-passed reads + QC-failed reads)
0 + 0 duplicates
1371486 + 0 mapped (100.00%:-nan%)
1371486 + 0 paired in sequencing
685743 + 0 read1
685743 + 0 read2
1371486 + 0 properly paired (100.00%:-nan%)
1371486 + 0 with itself and mate mapped
0 + 0 singletons (0.00%:-nan%)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```
The interesting observation was obiviously to see how low reads are mapped. Of all the reads provided only 1.24 Millions and 1.37 reads were mapped for Sample S10 from flowcell_1. Additionally, I had supplied chimeric reads output as well. Interestingly, it was seen that most of read were dumped into chimeric reads. The mapping folder contained additional log files which provided information regarding junction information of aligned and chimeric reads.

# Solving the problem with mapping in star Marc 01 2016 #
Previously, we had seen some odd results from mapping with STAR. of all the reads only 0.02% were aligned to reference genome, thus I had to dig in mapping script to find faults in codes. After few tweaks, I removed chimeric reads options as I was unsure to which overhanging parameters to use. Additionally, I unzipped .fq files obtained from trimming reads. Upon reading command as shown below 

```shell
STAR --genomeDir ${reference} --runThreadN 8 --readFilesIn ${input}SN10_UNST_ATCACG_L001_R1_001_val_1.fq ${input}SN10_UNST_ATCACG_L001_R2_001_val_2.fq --outReadsUnmapped Fastx --outFileNamePrefix ${output}/SN10_\
UNST_ATCACG_L001
```

Now the log files from running mapping alignement stores all the quality control metrices required. Now we see from .log.final output gave following result


```
 Started job on |	Feb 29 22:31:20
                             Started mapping on |	Feb 29 22:37:14
                                    Finished on |	Feb 29 22:40:56
       Mapping speed, Million of reads per hour |	233.22

                          Number of input reads |	14381768
                      Average input read length |	192
                                    UNIQUE READS:
                   Uniquely mapped reads number |	13491222
                        Uniquely mapped reads % |	93.81%
                          Average mapped length |	191.68
                       Number of splices: Total |	8509020
            Number of splices: Annotated (sjdb) |	8392084
                       Number of splices: GT/AG |	8430278
                       Number of splices: GC/AG |	59777
                       Number of splices: AT/AC |	6935
               Number of splices: Non-canonical |	12030
                      Mismatch rate per base, % |	0.20%
                         Deletion rate per base |	0.01%
                        Deletion average length |	1.71
                        Insertion rate per base |	0.01%
                       Insertion average length |	1.45
                             MULTI-MAPPING READS:
        Number of reads mapped to multiple loci |	696477
             % of reads mapped to multiple loci |	4.84%
        Number of reads mapped to too many loci |	8741
             % of reads mapped to too many loci |	0.06%
                                  UNMAPPED READS:
       % of reads unmapped: too many mismatches |	0.00%
                 % of reads unmapped: too short |	1.24%
                     % of reads unmapped: other |	0.04%
                                  CHIMERIC READS:
                       Number of chimeric reads |	0
                            % of chimeric reads |	0.00%
```
From the above table it seems at least 93.81% of reads are mapped from our data. which is indeed a good sign that we are heading in right direction. Additionally using flagstat tool in samtools we get following statistics for SN10_UNST_ATCACG_L001Aligned.out.bam sample:

```
33724106 + 0 in total (QC-passed reads + QC-failed reads)
0 + 0 duplicates
33697921 + 0 mapped (99.92%:-nan%)
33724106 + 0 paired in sequencing
16862426 + 0 read1
16861680 + 0 read2
33668016 + 0 properly paired (99.83%:-nan%)
33668016 + 0 with itself and mate mapped
29905 + 0 singletons (0.09%:-nan%)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```

Now, we have to convert the reads information into count data that can be feed into downstreaming analysis such as Differential expression analysis. For this we have HTseq tools. Following command was supplied to each of the files 

```shell
htseq-count -m intersection-strict -t exon -i gene_id SN10_UNST_ATCACG_L001Aligned.out.sam /proj/g2015056/nobackup/Homo_sapiens.GRCh38.83.gtf > SN10_UNST_ATCACG.count.txt
```

# Day 12 (working with group) March 02 2016 #

Today we met at KTH to discuss and formalize plans for proceeding with project. First I gave some quick updates regarding what I have managed to do till now with mapping . Then I continued with HTseq command which gave us count data of reads in defined gene "intersect" model.

Additionally, we discussed more regarding subsampling methodology. We devised a subsampling techniques such that we would be able to sample roughly 30%, 50%, 70% and 100% of read data from all the experiments we proceeded. As shown in the figure 
we first collapsed two flowcells into one such that now we have four technical replicates for each of three sample. The rationale for collapsing of two flowcells into one was it helped for effective subsampling strategies as we can pool reads from two lanes of each flowcells and also it gave us lesser sample to be analysed in total (rather than total of 96 samples we have now 48 samples). This in turn could lead to effective computation time management.

Following a fruitful discussion, we then turned into running whole pipeline such that to get mapped reads to reference genome we made earlier. First thing we need to do was to combine two flowcells into one. For this we made use of "cat" command in unix. We combined two fastq files from each lanes of two flowcells into one. 

![](https://raw.githubusercontent.com/aerugo/BB2490-RNASeq-Project/master/results/Subsample.idea.reads.png)

For this Hugio worked to create a [bash script](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/trim_all.sh). At the mean time I submitted HTseq for earlier BAM files. Following that, I too was working in creating a script that would map all reads from these combined flowcell files. I generated three scripts for mapping reads for [SN10](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/Star_mapping_SN10.sh), [SN11](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/Star_mapping_SN11.sh), and [SN12](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/Star_mapping_SN12.sh) samples. I am planning to run it as soon as I get trimmed reads from earlier files. Thus, I am working to get trimmed read of combined fastq files.  

PS. I found this cool [one line unix](https://github.com/stephenturner/oneliners/blob/b9add3222d6b90d5f8182bb90392a12fbea466a0/README.md) command from Stephen Turner page.

#Day 14 Calculating number of mapped reads and subsampling strategies in Mapped BAM files: 6th March 2016#

Following mapping, I had run Htseq command in [batch script](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/Htseq.sh). Earlier there were some error in the codes and thus all the files were given same file output. However, this code was fixed which now gave us count data of individual BAM files. I had to wait for the subsampling of BAM files results from other group. In the mean time, for the subsampling of reads from BAM files, we had to figure out mapped reads in each of files. For this I worked a shell commmand to get unique mapped reads count from Log.final files in each of mapped reads. For this I used this simple command as:

```shell
grep  -w 'Uniquely mapped reads number' *Log.final.out > Unique_Mapped_reads_count.txt
awk '{print $1 " " $7}' Unique_Mapped_reads_count.txt 
```

This simple command gave me number of unique mapped reads in each of BAM Files which is shown table below:
```
SN_10_LPS_CGATGT_L001Log.final.out: 27984420
SN_10_LPS_CGATGT_L002Log.final.out: 24037227
SN_10_LPS_CGATGT_L003Log.final.out: 23883611
SN_10_LPS_CGATGT_L004Log.final.out: 22725111
SN10_UNST_ATCACG_L001Log.final.out: 27022792
SN10_UNST_ATCACG_L002Log.final.out: 21739371
SN10_UNST_ATCACG_L003Log.final.out: 21708482
SN10_UNST_ATCACG_L004Log.final.out: 20036772
SN_11_LPS_TGACCA_L002Log.final.out: 106366733
SN_11_LPS_TGACCA_L003Log.final.out: 104605059
SN_11_LPS_TGACCA_L004Log.final.out: 95043186
SN_11_LPS_TGACCA_L005Log.final.out: 79628385
SN11_UNST_TTAGGC_L002Log.final.out: 56103640
SN11_UNST_TTAGGC_L003Log.final.out: 56340513
SN11_UNST_TTAGGC_L004Log.final.out: 52485100
SN11_UNST_TTAGGC_L005Log.final.out: 42224429
SN_12_LPS_GCCAAT_L003Log.final.out: 52388879
SN_12_LPS_GCCAAT_L004Log.final.out: 49867225
SN_12_LPS_GCCAAT_L005Log.final.out: 41136559
SN_12_LPS_GCCAAT_L006Log.final.out: 44185763
SN12_UNST_ACAGTG_L003Log.final.out: 41588869
SN12_UNST_ACAGTG_L004Log.final.out: 39035203
SN12_UNST_ACAGTG_L005Log.final.out: 32356423
```

This text file is manipulated in excel to give further more strata to our analysis. The number mapped reads in different lanes is shown in figure.
![](https://raw.githubusercontent.com/aerugo/BB2490-RNASeq-Project/master/results/Mapped_Reads.png)
 The above figure shows that the mapped reads similar pattern to that of our orignal data and our previous method of subsampling could be applicable to mapped BAM files as well albeit we now have to consider paired ends reads. hence original data is already divided to half now. However, it would be interesting to see how Differential expression and Allele specific expression would be affected by subsampling methodologies. 


# HTseq count data and differential expression analysis using DESeq2 package in R 07 March 2016#
 
I have submitted [HTseq script](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/Htseq.sh) in UPPMAX yesterday. SInce I had already run HTseq for single files, and expected quite some computational time to run in all of the samples. As expected, it took 15 hours to generate read count files for all lanes in our flow cells. I considered as subsample 4 where we have taken all 100% of data for each of the sample . Upon careful analysis of each of samples in various lanes, I observe following characteristics in each of lanes which I consider as technical replicates for each biological samples.

```
SN10_LPS_Subsample4 : Total genes --> 60680
Gene_features LPS_Lane_1 LPS_Lane_2 LPS_Lane_3 LPS_Lane_4
no_feature   12969349   13633401   15972208   13723065
ambiguous     179379     188486     221606     189163
Too_low_aQual 36690      39878      46747      43064
Not_aligned    0          0          0          0
Alg_not_uni    5665604    5913134    6944930    5940254

SN10_UNST_Subsample4: Total genes --> 60680
 Gene_features UNST_Lane_1 UNST_Lane_2 UNST_Lane_3 UNST_Lane_4
 no_feature    11031414    11952402    14878790    11968475
 ambiguous      186529      201608      251225      201143
 too_low_aQual   34461       38940       48094       41208
 not_aligned      0           0           0           0
 Ali_not_uni     5032891     5421552     6759641     5426473

SN11_LPS_Subsample4: Total genes --> 60680
Gene_features LPS_Lane_1 LPS_Lane_2 LPS_Lane_3 LPS_Lane_4
no_feature   45099438   53827628   60267566   59254115
ambiguous     664524     791840     880341     869983
too_low_aQual  138393     165126     201053     188248
not_aligned     0          0          0          0
Ali_not_uni   9816659   11706493   13070699   12826068

SN11_UNST_Subsample4: Total genes --> 60680
Gene_features UNST_Lane_1 UNST_Lane_2 UNST_Lane_3 UNST_Lane_4
no_feature    24083394    29939721    32022871    32147811
ambiguous      384897      477213      506518      511522
too_low_aQual   73223       90918      106185      100761
not_aligned      0           0           0           0
ali_not_uni    8342841    10350407    11010454    11061016

SN12_LPS_Subsample4: Total genes --> 60680
Gene_features LPS_Lane_1 LPS_Lane_2 LPS_Lane_3 LPS_Lane_4
no_feature   25061926   23334518   29729264   28286196
ambiguous     369110     343359     434829     414998
too_low_aQual 75895      72275      94310      86887
not_aligned    0          0          0          0
ali_not_uni   5851228    5455250    6914649    6615399

SN12_UNST_Subsample4
Gene_features UNST_Lane_1 UNST_Lane_2 UNST_Lane_3 UNST_Lane_4
no_feature    20545497    18583238    23890582    22425540
ambiguous      313249      282305      363286      340897
too_low_aQual  65700       60237       79245       71585
not_aligned     0           0           0           0
ali_not_uni   6292982     5704843     7284936     6892622

```

An interesting observation from above data is that a lot of reads are without features. That means HTseq is not able to place reads to unique gene position as defined by gene model "intersection" in above argument.

However, I still wanted to observe how does differential expression genes would be similar or differ in each of sample given that we use all of data to map reads to reference genome. For this I used DESeq2 R package. I chose DEseq2 because of following reasons: As suggested in [paper](http://napsu.karmitsa.fi/courses/seminar/Fatemehsadat.pdf) performed moderate in detection of differeintail expression however DESeq was  among the top methods were top methods. Recently DESeq package was updated to DESeq2. Hence I chose this method. The R script for performing differential expression analysis for 4 replciates of each 3 samples is [found here](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/Differential_Expression_Subsample_4.R). For performing differential expression few unix manipulation was done in order to combine count data files for each of samples.

The MA plots for individual samples are shown in the figure below

https://rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/MA_Plot_SN10_SB4.pdf

https://rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/MA_Plot_SN11_SB4.pdf

https://rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/MA_Plot_SN12_SB4.pdf

From the above figures, we see that in each of the samples we see quite many differntial expressed genes (as expected) from the study. At 0.05% FDR, we observe 7747, 7557 and 6895 genes differential expressed in each of samples which to my understanding is quite a surprise as we expected variability in DE genes in each of samples as all have different mapped reads counts. 

Following this, I also wanted to see what are the common DE genes in each of the samples. For this I used stricter criteria for significance. I considered only those genes with FDR rate of < 0.05% and foldchange of >= 1 . The venn diagram below shows the results of DE genes in all samples.

https://cdn.rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/Venn_plot_genes.pdf


#Running and coding for Subsampling from Mapped reads March 09 2016 ##

Okies, today was tough day at office. I had hectic day but good thing is I managed to go seminar to get some idea about making poster for our project. Although I was late to attend seminar by Lukas, I managed to sit through poster general outline by Olof. After the seminar, we sat down with Olof regarding practical aspects of projects. Specifically, we talked about computational bottleneck and space crunch in the project files. We settled to remove temporary files in our project folders and compress all the compressible files (fastq, Sam to bam files) so as to make our space more usable. Additionally, we outlined our ideas regarding project and he too explained his expectation from project. Finally, we asked whether we could continue our ideas regarding subsampling. Our subsampling methods are based on counting mapped reads from each samples and based on smallest number of mapped reads we subsample on each sample consecutively so as it represented roughly 10%, 35%, 60% and 100% of the data. Hugi had written a [python script](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/subsample_workflow/generate_subsampling.py) that automatically generates number of reads in each samples. Tomias had already generated a customized [script](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/subsample_workflow/mapped_read_count.py) for generating files for subsampling script. My job was to implement it into these scripts in our pipelines so as to generate bam files. I first looked and perused all the scripts then at first I generated the text files and for each scripts. And tested throroughly. Obviously, there were bugs in the script so I had to debug it. First of all, I had to add python 3.1 version within the script as Uppmax cluster didn't have this version and our script was based on this version. Additionally, bash script was associated with subsampling script. It didn't run in go. I had to disassemble python script from bash script. And also samtools were also run. However, the we had sam files in out folder, Hence we had to change the command in our [bash script] (https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/subsample_workflow/subsample_bam.sh). The samtools command line was changed as follows

```
samtools view  -Sb -s 0${fraction} ${input}/${name} > ${output_subsample}/${name}
```

I ran the script for subamspling and it seems to work (finger crossed.)

## March 13 2016 Understanding the effect of differential expression in four Subsamples schemes##

Today, I worked with differential expression analysis of Subsampled data scheme. Earlier we have designed algorithm which would automatically, subsample uneven sequencing experiments such as RNA data from our study. To test our hypothesis, that subasampling would able to figure out sequencing depths that would be sufficent enough to sature differential expressed genes. Following running of subsampling python scripts we get a 4 subsampling schemes as shown in the table below where figures represents number of reads in each subsampling states.
```
@subsample_1
SN10_UNST_ATCACG_L001Aligned.out.sam 27022792 13511396.0 SN10 UNST
SN10_UNST_ATCACG_L002Aligned.out.sam 21739371 13511396.0 SN10 UNST
SN10_UNST_ATCACG_L003Aligned.out.sam 21708482 13511396.0 SN10 UNST
SN10_UNST_ATCACG_L004Aligned.out.sam 20036772 13511396.0 SN10 UNST
SN11_UNST_TTAGGC_L002Aligned.out.sam 56103640 13511396.0 SN11 UNST
SN11_UNST_TTAGGC_L003Aligned.out.sam 56340513 13511396.0 SN11 UNST
SN11_UNST_TTAGGC_L004Aligned.out.sam 52485100 13511396.0 SN11 UNST
SN11_UNST_TTAGGC_L005Aligned.out.sam 42224429 13511396.0 SN11 UNST
SN12_UNST_ACAGTG_L003Aligned.out.sam 41588869 13511396.0 SN12 UNST
SN12_UNST_ACAGTG_L004Aligned.out.sam 39035203 13511396.0 SN12 UNST
SN12_UNST_ACAGTG_L005Aligned.out.sam 32356423 13511396.0 SN12 UNST
SN12_UNST_ACAGTG_L006Aligned.out.sam 35772472 13511396.0 SN12 UNST
SN_10_LPS_CGATGT_L001Aligned.out.sam 27984420 13511396.0 SN 10
SN_10_LPS_CGATGT_L002Aligned.out.sam 24037227 13511396.0 SN 10
SN_10_LPS_CGATGT_L003Aligned.out.sam 23883611 13511396.0 SN 10
SN_10_LPS_CGATGT_L004Aligned.out.sam 22725111 13511396.0 SN 10
SN_11_LPS_TGACCA_L002Aligned.out.sam 106366733 13511396.0 SN 11
SN_11_LPS_TGACCA_L003Aligned.out.sam 104605059 13511396.0 SN 11
SN_11_LPS_TGACCA_L004Aligned.out.sam 95043186 13511396.0 SN 11
SN_11_LPS_TGACCA_L005Aligned.out.sam 79628385 13511396.0 SN 11
SN_12_LPS_GCCAAT_L003Aligned.out.sam 52388879 13511396.0 SN 12
SN_12_LPS_GCCAAT_L004Aligned.out.sam 49867225 13511396.0 SN 12
SN_12_LPS_GCCAAT_L005Aligned.out.sam 41136559 13511396.0 SN 12
SN_12_LPS_GCCAAT_L006Aligned.out.sam 44185763 13511396.0 SN 12
@subsample_2
SN10_UNST_ATCACG_L001Aligned.out.sam 27022792 27022792 SN10 UNST
SN10_UNST_ATCACG_L002Aligned.out.sam 21739371 21739371 SN10 UNST
SN10_UNST_ATCACG_L003Aligned.out.sam 21708482 21708482 SN10 UNST
SN10_UNST_ATCACG_L004Aligned.out.sam 20036772 20036772 SN10 UNST
SN11_UNST_TTAGGC_L002Aligned.out.sam 56103640 27984420 SN11 UNST
SN11_UNST_TTAGGC_L003Aligned.out.sam 56340513 27984420 SN11 UNST
SN11_UNST_TTAGGC_L004Aligned.out.sam 52485100 27984420 SN11 UNST
SN11_UNST_TTAGGC_L005Aligned.out.sam 42224429 27984420 SN11 UNST
SN12_UNST_ACAGTG_L003Aligned.out.sam 41588869 27984420 SN12 UNST
SN12_UNST_ACAGTG_L004Aligned.out.sam 39035203 27984420 SN12 UNST
SN12_UNST_ACAGTG_L005Aligned.out.sam 32356423 27984420 SN12 UNST
SN12_UNST_ACAGTG_L006Aligned.out.sam 35772472 27984420 SN12 UNST
SN_10_LPS_CGATGT_L001Aligned.out.sam 27984420 27984420 SN 10
SN_10_LPS_CGATGT_L002Aligned.out.sam 24037227 24037227 SN 10
SN_10_LPS_CGATGT_L003Aligned.out.sam 23883611 23883611 SN 10
SN_10_LPS_CGATGT_L004Aligned.out.sam 22725111 22725111 SN 10
SN_11_LPS_TGACCA_L002Aligned.out.sam 106366733 27984420 SN 11
SN_11_LPS_TGACCA_L003Aligned.out.sam 104605059 27984420 SN 11
SN_11_LPS_TGACCA_L004Aligned.out.sam 95043186 27984420 SN 11
SN_11_LPS_TGACCA_L005Aligned.out.sam 79628385 27984420 SN 11
SN_12_LPS_GCCAAT_L003Aligned.out.sam 52388879 27984420 SN 12
SN_12_LPS_GCCAAT_L004Aligned.out.sam 49867225 27984420 SN 12
SN_12_LPS_GCCAAT_L005Aligned.out.sam 41136559 27984420 SN 12
SN_12_LPS_GCCAAT_L006Aligned.out.sam 44185763 27984420 SN 12
@subsample_3
SN10_UNST_ATCACG_L001Aligned.out.sam 27022792 27022792 SN10 UNST
SN10_UNST_ATCACG_L002Aligned.out.sam 21739371 21739371 SN10 UNST
SN10_UNST_ATCACG_L003Aligned.out.sam 21708482 21708482 SN10 UNST
SN10_UNST_ATCACG_L004Aligned.out.sam 20036772 20036772 SN10 UNST
SN11_UNST_TTAGGC_L002Aligned.out.sam 56103640 56103640 SN11 UNST
SN11_UNST_TTAGGC_L003Aligned.out.sam 56340513 56340513 SN11 UNST
SN11_UNST_TTAGGC_L004Aligned.out.sam 52485100 52485100 SN11 UNST
SN11_UNST_TTAGGC_L005Aligned.out.sam 42224429 42224429 SN11 UNST
SN12_UNST_ACAGTG_L003Aligned.out.sam 41588869 41588869 SN12 UNST
SN12_UNST_ACAGTG_L004Aligned.out.sam 39035203 39035203 SN12 UNST
SN12_UNST_ACAGTG_L005Aligned.out.sam 32356423 32356423 SN12 UNST
SN12_UNST_ACAGTG_L006Aligned.out.sam 35772472 35772472 SN12 UNST
SN_10_LPS_CGATGT_L001Aligned.out.sam 27984420 27984420 SN 10
SN_10_LPS_CGATGT_L002Aligned.out.sam 24037227 24037227 SN 10
SN_10_LPS_CGATGT_L003Aligned.out.sam 23883611 23883611 SN 10
N_10_LPS_CGATGT_L003Aligned.out.sam 23883611 23883611 SN 10
SN_10_LPS_CGATGT_L004Aligned.out.sam 22725111 22725111 SN 10
SN_11_LPS_TGACCA_L002Aligned.out.sam 106366733 56340513 SN 11
SN_11_LPS_TGACCA_L003Aligned.out.sam 104605059 56340513 SN 11
SN_11_LPS_TGACCA_L004Aligned.out.sam 95043186 56340513 SN 11
SN_11_LPS_TGACCA_L005Aligned.out.sam 79628385 56340513 SN 11
SN_12_LPS_GCCAAT_L003Aligned.out.sam 52388879 52388879 SN 12
SN_12_LPS_GCCAAT_L004Aligned.out.sam 49867225 49867225 SN 12
SN_12_LPS_GCCAAT_L005Aligned.out.sam 41136559 41136559 SN 12
SN_12_LPS_GCCAAT_L006Aligned.out.sam 44185763 44185763 SN 12
@subsample_4
SN10_UNST_ATCACG_L001Aligned.out.sam 27022792 27022792 SN10 UNST
SN10_UNST_ATCACG_L002Aligned.out.sam 21739371 21739371 SN10 UNST
SN10_UNST_ATCACG_L003Aligned.out.sam 21708482 21708482 SN10 UNST
SN10_UNST_ATCACG_L004Aligned.out.sam 20036772 20036772 SN10 UNST
SN11_UNST_TTAGGC_L002Aligned.out.sam 56103640 56103640 SN11 UNST
SN11_UNST_TTAGGC_L003Aligned.out.sam 56340513 56340513 SN11 UNST
SN11_UNST_TTAGGC_L004Aligned.out.sam 52485100 52485100 SN11 UNST
SN11_UNST_TTAGGC_L005Aligned.out.sam 42224429 42224429 SN11 UNST
SN12_UNST_ACAGTG_L003Aligned.out.sam 41588869 41588869 SN12 UNST
SN12_UNST_ACAGTG_L004Aligned.out.sam 39035203 39035203 SN12 UNST
SN12_UNST_ACAGTG_L005Aligned.out.sam 32356423 32356423 SN12 UNST
SN12_UNST_ACAGTG_L006Aligned.out.sam 35772472 35772472 SN12 UNST
SN_10_LPS_CGATGT_L001Aligned.out.sam 27984420 27984420 SN 10
SN_10_LPS_CGATGT_L002Aligned.out.sam 24037227 24037227 SN 10
SN_10_LPS_CGATGT_L003Aligned.out.sam 23883611 23883611 SN 10
SN_10_LPS_CGATGT_L004Aligned.out.sam 22725111 22725111 SN 10
SN_11_LPS_TGACCA_L002Aligned.out.sam 106366733 106366733 SN 11
SN_11_LPS_TGACCA_L003Aligned.out.sam 104605059 104605059 SN 11
SN_11_LPS_TGACCA_L004Aligned.out.sam 95043186 95043186 SN 11
SN_11_LPS_TGACCA_L005Aligned.out.sam 79628385 79628385 SN 11
SN_12_LPS_GCCAAT_L003Aligned.out.sam 52388879 52388879 SN 12
SN_12_LPS_GCCAAT_L004Aligned.out.sam 49867225 49867225 SN 12
SN_12_LPS_GCCAAT_L005Aligned.out.sam 41136559 41136559 SN 12
SN_12_LPS_GCCAAT_L006Aligned.out.sam 44185763 44185763 SN 12
```

From the above table it can be deduced that our subsampling algorithm has provided us with various mapped reads in each of successive bam files following the cut of 10 million reads. One potential application of our algorithm could be down-sizing of large scale uneven sequencing studies where downstreaming analytical studies are dependent upon mapped reads depths.

Following Generating random mapped bam from each subsampling scheme, I did run read count in interval. In retrospective, I should have downsized to look for ENSEMBL genes with protein coding biotype as in present study we have looked in other biotypes such as noncoding RNA, isotype transcripts, MicroRNA, etc. However, as our focus is to understanding the effect of subsampling on downstreaming analysis and partly we looked into all annotation in Gtf files from ENSEMBL GR38 versions. After running Htseq count data in individual subsampled bam files, we get raw count of reads in each of genes.

## Probable Results Section from our study ##

The first issue regarding having large scale sequencing projects was handling and designing downstreaming analysis scheme. Considering each lanes as technical replicates for each samples and considering each samples as biological replicates ( although it is not true as biological samples implicates different biological pieces from same samples) we end up with 4 technical replicates and 3 biological replicates. Thus, considering this scheme I considered differential expression analysis for each sample in 4 technical replicates and 3 biological replicates in each subsampling scheme. Thus, it means we have to do at least 5 differential expression for each subsample scheme, As have been outlined in project, I expected a saturation level after some subsampling methods.

From the early analysis Scheme it is observed that there is no substantial increase in differential expressed genes from subsampling 3 to subsampling 4 in sample SN11. It has to be noted that this effect can be only observed in Sample SN11 as all other sample reads are already used up in each subsampling schheme.It is seen that on biological replicates the number of differentially expressed genes increased from merger 2527 to 2580 when the number of mapped reads ratio  was increased from 0.56 to 1 of total reads mapped. This might be due to saturation of reads in the featured ENSEMBL genes in GTF format. 
Other possible explanation for this small increase could be unequal sequencing in two condition. Although there is steep increase in mapped reads in subsampling scheme in LPS condition, all of Unstimulated reads for SN11 have been already used up for SN11. Thus it can be safely presumed that for this sequencing experiments Subsampling 3 would be most give most optimum differentially expression. However, since we have no idea about golden truth our methods could result into false positive results. 

## Getting Gene ontologies and Pathway analysis of Differentially expressed genes from different subsampling schemes ##

Following differential expressed genes from each subsampling strategies, I wanted to observe how do these related to pathway analysis as it is hard to account real effect of subsampling based on count of differential expressed genes. Thus, to further delve into these differential expressed genes, I started to look into gene enrichment analysis. Basically, gene enrichment analysis is based on principal of gene set enrichment study which provide mechanistic and functional analysis of RNA sequencing results. Gene set study are based on related genes which are similar functions. My hypothesis was based on intuition that if we are able to present any LPS associated pathway on our differentially expressed genes then that would in part validate our approach.  

In order to start gene set enrichment analysis I have to figure annotate all the genes in differential expression analysis and furthermore given the plethora of annotation tools I decided to use [AnnotationDb](https://bioconductor.org/packages/release/bioc/html/AnnotationDbi.html). This package is based on Bioconductor annotation tools and this [AnnotationDb] (https://www.bioconductor.org/packages/3.3/bioc/vignettes/AnnotationDbi/inst/doc/IntroToAnnotationPackages.pdf) was used for annotation of genes in our study. Since we had used ENSEMBLE database for annotation of our genes. However we can also convert ENSEMBLE genes to Entrez genes using this package as well. Using library("org.Hs.eg.db") we annotated all the ENSEMBLE genes in our study for all the biological replicates. Since I thought it would be interesting to analyze Gene set enrichment study in biological, at first I did annotate all the genes in our study. Specific function mapID was used to map all the genes to ENSEMBLE and ENTREZ ID. 

Now since all the genes are annotated I wanted to study how gene ontologies, specifically biological function are enriched in our study . For this I decided to use Generally Applicable Gene-set Enrichment for Pathway Analysis [GAGE] (http://bioconductor.org/packages/release/bioc/html/gage.html). As reported in [paper] (http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-10-161) GSA methods are superior as they can detect and use all expression data rather than using some cutoff threshold and these methods are based on previous knowledge of biological pathway and thus are continuously updated. R package from Bioconductor. Recently, the package has been [updated](https://www.bioconductor.org/packages/3.3/bioc/vignettes/gage/inst/doc/gage.pdf) and thus I want to try how would it suffice in our experiment. Gene ontologies are structured terminologies that describe the association go one product to one of biological, cellular or molecular functions from different species. In our case, I tried to look into all the ontologies description and see any statistically significant values for LPS and untreated samples. For gene ontology study we used the function go.sets.hs from GAGE package and specifically used Biological function for time being. The codes are updated in the R codes for differential expression . 
However, the basic chunk of the code is as follows

```R
library(pathview)
library(gage)
library(gageData)

data(go.sets.hs)
data(go.subs.hs)
lapply(go.subs.hs, head)

foldchanges = res_clean$log2FoldChange
names(foldchanges) = res_clean$entrez
head(foldchanges)

gobpsets = go.sets.hs[go.subs.hs$BP]  ## Biological function 
gobpres = gage(foldchanges, gsets=gobpsets, same.dir=TRUE)
lapply(gobpres, head , n=5)
```

Upon running the GENE Ontology for different subsamples we get following top 5 biological relevant process for different biological replicates subsamples:

### Subsample -1 ###  
#### Biological Function ####
```
$greater
                                                                    p.geomean stat.mean      p.val     q.val set.size       exp1
GO:0006897 endocytosis                                             0.01162619  2.276611 0.01162619 0.9999679      300 0.01162619
GO:0001937 negative regulation of endothelial cell proliferation   0.01252678  2.381482 0.01252678 0.9999679       16 0.01252678
GO:0051056 regulation of small GTPase mediated signal transduction 0.01370473  2.210973 0.01370473 0.9999679      323 0.01370473
GO:0006909 phagocytosis                                            0.01415359  2.220913 0.01415359 0.9999679       81 0.01415359
GO:0050832 defense response to fungus                              0.01535412  2.330231 0.01535412 0.9999679       12 0.01535412

$less
                                                                p.geomean stat.mean        p.val     q.val set.size         exp1
GO:0008284 positive regulation of cell proliferation         3.209993e-05 -4.019439 3.209993e-05 0.1223008      462 3.209993e-05
GO:0060548 negative regulation of cell death                 2.528188e-04 -3.491158 2.528188e-04 0.1754768      483 2.528188e-04
GO:0032496 response to lipopolysaccharide                    3.239120e-04 -3.457372 3.239120e-04 0.1754768      167 3.239120e-04
GO:0007260 tyrosine phosphorylation of STAT protein          4.345223e-04 -3.511600 4.345223e-04 0.1754768       40 4.345223e-04
GO:0002285 lymphocyte activation involved in immune response 5.309681e-04 -3.344527 5.309681e-04 0.1754768       81 5.309681e-04

$stats
                                                                   stat.mean     exp1
GO:0006897 endocytosis                                              2.276611 2.276611
GO:0001937 negative regulation of endothelial cell proliferation    2.381482 2.381482
GO:0051056 regulation of small GTPase mediated signal transduction  2.210973 2.210973
GO:0006909 phagocytosis                                             2.220913 2.220913
GO:0050832 defense response to fungus                               2.330231 2.330231
```
#### Cellular Function ####

```
$greater
                                     p.geomean stat.mean       p.val     q.val set.size        exp1
GO:0030136 clathrin-coated vesicle 0.001628332  2.967483 0.001628332 0.7325048      144 0.001628332
GO:0030135 coated vesicle          0.004528529  2.623394 0.004528529 0.7325048      191 0.004528529
GO:0000323 lytic vacuole           0.006369607  2.498874 0.006369607 0.7325048      293 0.006369607
GO:0005764 lysosome                0.006369607  2.498874 0.006369607 0.7325048      293 0.006369607
GO:0030139 endocytic vesicle       0.010331939  2.327939 0.010331939 0.8098134      137 0.010331939

$less
                                             p.geomean stat.mean      p.val     q.val set.size       exp1
GO:0005615 extracellular space              0.01698622 -2.124717 0.01698622 0.9731521      477 0.01698622
GO:0009897 external side of plasma membrane 0.02917383 -1.902521 0.02917383 0.9731521      152 0.02917383
GO:0009986 cell surface                     0.03119216 -1.867095 0.03119216 0.9731521      356 0.03119216
GO:0000502 proteasome complex               0.05147990 -1.650077 0.05147990 0.9731521       64 0.05147990
GO:0002102 podosome                         0.06439428 -1.579744 0.06439428 0.9731521       12 0.06439428

$stats
                                   stat.mean     exp1
GO:0030136 clathrin-coated vesicle  2.967483 2.967483
GO:0030135 coated vesicle           2.623394 2.623394
GO:0000323 lytic vacuole            2.498874 2.498874
GO:0005764 lysosome                 2.498874 2.498874
GO:0030139 endocytic vesicle        2.327939 2.327939
```

#### Subsample -1 Molecular Function ####

```
$greater
                                       p.geomean stat.mean       p.val     q.val set.size        exp1
GO:0008047 enzyme activator activity 0.003963069  2.663583 0.003963069 0.8957027      340 0.003963069
GO:0005096 GTPase activator activity 0.004411590  2.631486 0.004411590 0.8957027      211 0.004411590
GO:0031406 carboxylic acid binding   0.006961766  2.478584 0.006961766 0.8957027      115 0.006961766
GO:0019842 vitamin binding           0.007769068  2.461580 0.007769068 0.8957027       52 0.007769068
GO:0030246 carbohydrate binding      0.007912597  2.429101 0.007912597 0.8957027      162 0.007912597

$less
                                                           p.geomean stat.mean        p.val       q.val set.size         exp1
GO:0005125 cytokine activity                            2.812378e-06 -4.701632 2.812378e-06 0.002171156      126 2.812378e-06
GO:0005126 cytokine receptor binding                    3.737883e-05 -4.043272 3.737883e-05 0.014428229      155 3.737883e-05
GO:0070851 growth factor receptor binding               2.897242e-04 -3.567071 2.897242e-04 0.074555702       69 2.897242e-04
GO:0008083 growth factor activity                       5.728310e-04 -3.339563 5.728310e-04 0.110556385       83 5.728310e-04
GO:0004867 serine-type endopeptidase inhibitor activity 1.178830e-02 -2.312794 1.178830e-02 0.947981760       51 1.178830e-02

$stats
                                     stat.mean     exp1
GO:0008047 enzyme activator activity  2.663583 2.663583
GO:0005096 GTPase activator activity  2.631486 2.631486
GO:0031406 carboxylic acid binding    2.478584 2.478584
GO:0019842 vitamin binding            2.461580 2.461580
GO:0030246 carbohydrate binding       2.429101 2.429101
```
In the above results, the greater and less represents the unregulated and down regulated process in Subsample -1 RNA sequencing processes. It is seen from the above results that there is no significant biological process  or Cellular function that are statistically significant. However, genes for molecular activity of cytokine activity, cytokine receptor binding and growth factor receptor binding are found to be statistically significant.



### Subsample -2 ###
#### Biological Processes ####
```
$greater
                                                                     p.geomean stat.mean       p.val     q.val set.size        exp1
GO:0006897 endocytosis                                             0.007311033  2.450238 0.007311033 0.9999618      311 0.007311033
GO:0001937 negative regulation of endothelial cell proliferation   0.008343201  2.537840 0.008343201 0.9999618       16 0.008343201
GO:0050832 defense response to fungus                              0.009195350  2.556602 0.009195350 0.9999618       12 0.009195350
GO:0006909 phagocytosis                                            0.010822414  2.327022 0.010822414 0.9999618       83 0.010822414
GO:0051056 regulation of small GTPase mediated signal transduction 0.018353570  2.093538 0.018353570 0.9999618      327 0.018353570

$less
                                                        p.geomean stat.mean        p.val     q.val set.size         exp1
GO:0008284 positive regulation of cell proliferation 3.820405e-05 -3.976112 3.820405e-05 0.1479643      483 3.820405e-05
GO:0007260 tyrosine phosphorylation of STAT protein  2.813845e-04 -3.636994 2.813845e-04 0.1857623       42 2.813845e-04
GO:0007259 JAK-STAT cascade                          3.986991e-04 -3.436888 3.986991e-04 0.1857623       79 3.986991e-04
GO:0060548 negative regulation of cell death         4.117187e-04 -3.356247 4.117187e-04 0.1857623      498 4.117187e-04
GO:0035270 endocrine system development              4.473335e-04 -3.404940 4.473335e-04 0.1857623       73 4.473335e-04

$stats
                                                                   stat.mean     exp1
GO:0006897 endocytosis                                              2.450238 2.450238
GO:0001937 negative regulation of endothelial cell proliferation    2.537840 2.537840
GO:0050832 defense response to fungus                               2.556602 2.556602
GO:0006909 phagocytosis                                             2.327022 2.327022
GO:0051056 regulation of small GTPase mediated signal transduction  2.093538 2.093538
```
 
#### Cellular Processes ####
```
$greater
                                     p.geomean stat.mean       p.val     q.val set.size        exp1
GO:0000323 lytic vacuole           0.003396674  2.716727 0.003396674 0.7586157      296 0.003396674
GO:0005764 lysosome                0.003396674  2.716727 0.003396674 0.7586157      296 0.003396674
GO:0030136 clathrin-coated vesicle 0.004842228  2.603694 0.004842228 0.7586157      150 0.004842228
GO:0005773 vacuole                 0.008541062  2.390698 0.008541062 0.8201224      357 0.008541062
GO:0030139 endocytic vesicle       0.009157799  2.373732 0.009157799 0.8201224      141 0.009157799

$less
                                             p.geomean stat.mean      p.val     q.val set.size       exp1
GO:0009897 external side of plasma membrane 0.02847077 -1.913120 0.02847077 0.9517409      153 0.02847077
GO:0005921 gap junction                     0.03749224 -1.863972 0.03749224 0.9517409       13 0.03749224
GO:0009986 cell surface                     0.04486892 -1.699462 0.04486892 0.9517409      369 0.04486892
GO:0000502 proteasome complex               0.04822906 -1.682936 0.04822906 0.9517409       64 0.04822906
GO:0048471 perinuclear region of cytoplasm  0.04873187 -1.659204 0.04873187 0.9517409      404 0.04873187

$stats
                                   stat.mean     exp1
GO:0000323 lytic vacuole            2.716727 2.716727
GO:0005764 lysosome                 2.716727 2.716727
GO:0030136 clathrin-coated vesicle  2.603694 2.603694
GO:0005773 vacuole                  2.390698 2.390698
GO:0030139 endocytic vesicle        2.373732 2.373732
```

#### Molecular Processes ####
```
$greater
                                       p.geomean stat.mean       p.val     q.val set.size        exp1
GO:0030246 carbohydrate binding      0.005599807  2.554235 0.005599807 0.9422249      171 0.005599807
GO:0005096 GTPase activator activity 0.005845559  2.532637 0.005845559 0.9422249      213 0.005845559
GO:0019842 vitamin binding           0.007053252  2.497124 0.007053252 0.9422249       54 0.007053252
GO:0008047 enzyme activator activity 0.007331495  2.447141 0.007331495 0.9422249      342 0.007331495
GO:0031406 carboxylic acid binding   0.010244873  2.332955 0.010244873 0.9422249      121 0.010244873

$less
                                             p.geomean stat.mean        p.val        q.val set.size         exp1
GO:0005125 cytokine activity              7.706365e-07 -4.982313 7.706365e-07 0.0006057203      134 7.706365e-07
GO:0005126 cytokine receptor binding      1.125742e-05 -4.333161 1.125742e-05 0.0044241671      162 1.125742e-05
GO:0070851 growth factor receptor binding 2.010872e-04 -3.669444 2.010872e-04 0.0526848484       71 2.010872e-04
GO:0008083 growth factor activity         3.328380e-04 -3.491349 3.328380e-04 0.0654026590       91 3.328380e-04
GO:0051082 unfolded protein binding       1.465956e-02 -2.195711 1.465956e-02 0.9316540531      108 1.465956e-02

$stats
                                     stat.mean     exp1
GO:0030246 carbohydrate binding       2.554235 2.554235
GO:0005096 GTPase activator activity  2.532637 2.532637
GO:0019842 vitamin binding            2.497124 2.497124
GO:0008047 enzyme activator activity  2.447141 2.447141
GO:0031406 carboxylic acid binding    2.332955 2.332955
```

### Subsample -3 ###
##### Biological Processes ####
```
$greater
                                               p.geomean stat.mean       p.val     q.val set.size        exp1
GO:0050832 defense response to fungus        0.007807187  2.628502 0.007807187 0.9997141       12 0.007807187
GO:0006897 endocytosis                       0.010514297  2.314833 0.010514297 0.9997141      315 0.010514297
GO:0006909 phagocytosis                      0.011569661  2.300735 0.011569661 0.9997141       83 0.011569661
GO:0034308 primary alcohol metabolic process 0.012848795  2.415540 0.012848795 0.9997141       11 0.012848795
GO:0048488 synaptic vesicle endocytosis      0.017277934  2.197748 0.017277934 0.9997141       19 0.017277934

$less
                                                       p.geomean stat.mean        p.val     q.val set.size         exp1
GO:0032496 response to lipopolysaccharide           0.0002858916 -3.490099 0.0002858916 0.1908957      174 0.0002858916
GO:0007259 JAK-STAT cascade                         0.0005350738 -3.346286 0.0005350738 0.1908957       83 0.0005350738
GO:0035270 endocrine system development             0.0005461897 -3.346140 0.0005461897 0.1908957       74 0.0005461897
GO:0007260 tyrosine phosphorylation of STAT protein 0.0005485935 -3.417990 0.0005485935 0.1908957       45 0.0005485935
GO:0071396 cellular response to lipid               0.0006645751 -3.242895 0.0006645751 0.1908957      185 0.0006645751

$stats
                                             stat.mean     exp1
GO:0050832 defense response to fungus         2.628502 2.628502
GO:0006897 endocytosis                        2.314833 2.314833
GO:0006909 phagocytosis                       2.300735 2.300735
GO:0034308 primary alcohol metabolic process  2.415540 2.415540
GO:0048488 synaptic vesicle endocytosis       2.197748 2.197748
```

#### Cellular Processes ####
```
                                     p.geomean stat.mean       p.val     q.val set.size        exp1
GO:0000323 lytic vacuole           0.003720286  2.685898 0.003720286 0.7681170      303 0.003720286
GO:0005764 lysosome                0.003720286  2.685898 0.003720286 0.7681170      303 0.003720286
GO:0030136 clathrin-coated vesicle 0.004861500  2.601542 0.004861500 0.7681170      157 0.004861500
GO:0030139 endocytic vesicle       0.008089280  2.420038 0.008089280 0.7797278      142 0.008089280
GO:0005773 vacuole                 0.008224977  2.404548 0.008224977 0.7797278      364 0.008224977

$less
                                             p.geomean stat.mean      p.val    q.val set.size       exp1
GO:0005921 gap junction                     0.02110719 -2.115232 0.02110719 0.949946       18 0.02110719
GO:0009897 external side of plasma membrane 0.02746939 -1.928693 0.02746939 0.949946      157 0.02746939
GO:0005922 connexon complex                 0.03008398 -2.005823 0.03008398 0.949946       11 0.03008398
GO:0009986 cell surface                     0.03665671 -1.793859 0.03665671 0.949946      380 0.03665671
GO:0000502 proteasome complex               0.04927252 -1.672326 0.04927252 0.949946       64 0.04927252

$stats
                                   stat.mean     exp1
GO:0000323 lytic vacuole            2.685898 2.685898
GO:0005764 lysosome                 2.685898 2.685898
GO:0030136 clathrin-coated vesicle  2.601542 2.601542
GO:0030139 endocytic vesicle        2.420038 2.420038
GO:0005773 vacuole                  2.404548 2.404548
```

#### Molecular Processes ####
```
$greater
                                                                      p.geomean stat.mean       p.val     q.val set.size        exp1
GO:0030246 carbohydrate binding                                     0.006589533  2.495221 0.006589533 0.9447524      175 0.006589533
GO:0005096 GTPase activator activity                                0.006647589  2.486263 0.006647589 0.9447524      217 0.006647589
GO:0008047 enzyme activator activity                                0.008989119  2.371941 0.008989119 0.9447524      348 0.008989119
GO:0016614 oxidoreductase activity, acting on CH-OH group of donors 0.010780720  2.316500 0.010780720 0.9447524      104 0.010780720
GO:0031406 carboxylic acid binding                                  0.011967694  2.272252 0.011967694 0.9447524      126 0.011967694

$less
                                             p.geomean stat.mean        p.val        q.val set.size         exp1
GO:0005125 cytokine activity              8.631954e-07 -4.947054 8.631954e-07 0.0006948723      142 8.631954e-07
GO:0005126 cytokine receptor binding      1.090065e-05 -4.336833 1.090065e-05 0.0043875129      169 1.090065e-05
GO:0070851 growth factor receptor binding 9.849362e-05 -3.863617 9.849362e-05 0.0264291216       76 9.849362e-05
GO:0008083 growth factor activity         3.131514e-04 -3.501047 3.131514e-04 0.0630217216      100 3.131514e-04
GO:0022829 wide pore channel activity     7.882259e-03 -2.588412 7.882259e-03 0.9229356532       14 7.882259e-03

$stats
                                                                    stat.mean     exp1
GO:0030246 carbohydrate binding                                      2.495221 2.495221
GO:0005096 GTPase activator activity                                 2.486263 2.486263
GO:0008047 enzyme activator activity                                 2.371941 2.371941
GO:0016614 oxidoreductase activity, acting on CH-OH group of donors  2.316500 2.316500
GO:0031406 carboxylic acid binding                                   2.272252 2.272252
```

### Subsample -4 ###
##### Biological Processes ####
```
$greater
                                               p.geomean stat.mean       p.val     q.val set.size        exp1
GO:0050832 defense response to fungus        0.008741389  2.574763 0.008741389 0.9996645       12 0.008741389
GO:0006897 endocytosis                       0.009809856  2.341149 0.009809856 0.9996645      314 0.009809856
GO:0006909 phagocytosis                      0.012173320  2.280469 0.012173320 0.9996645       83 0.012173320
GO:0034308 primary alcohol metabolic process 0.013108716  2.405302 0.013108716 0.9996645       11 0.013108716
GO:0048488 synaptic vesicle endocytosis      0.019457965  2.144443 0.019457965 0.9996645       19 0.019457965

$less
                                                       p.geomean stat.mean        p.val     q.val set.size         exp1
GO:0032496 response to lipopolysaccharide           0.0003355438 -3.445491 0.0003355438 0.1868743      172 0.0003355438
GO:0007259 JAK-STAT cascade                         0.0004951764 -3.369140 0.0004951764 0.1868743       83 0.0004951764
GO:0007260 tyrosine phosphorylation of STAT protein 0.0004993629 -3.447187 0.0004993629 0.1868743       45 0.0004993629
GO:0035270 endocrine system development             0.0005398883 -3.349360 0.0005398883 0.1868743       74 0.0005398883
GO:0071396 cellular response to lipid               0.0007066937 -3.224581 0.0007066937 0.1868743      185 0.0007066937

$stats
                                             stat.mean     exp1
GO:0050832 defense response to fungus         2.574763 2.574763
GO:0006897 endocytosis                        2.341149 2.341149
GO:0006909 phagocytosis                       2.280469 2.280469
GO:0034308 primary alcohol metabolic process  2.405302 2.405302
GO:0048488 synaptic vesicle endocytosis       2.144443 2.144443

```

#### Cellular Processes ####
```
$greater
                                     p.geomean stat.mean       p.val     q.val set.size        exp1
GO:0000323 lytic vacuole           0.003583102  2.698674 0.003583102 0.6582352      300 0.003583102
GO:0005764 lysosome                0.003583102  2.698674 0.003583102 0.6582352      300 0.003583102
GO:0030136 clathrin-coated vesicle 0.004174853  2.654620 0.004174853 0.6582352      156 0.004174853
GO:0005773 vacuole                 0.008187307  2.406280 0.008187307 0.8489898      361 0.008187307
GO:0030139 endocytic vesicle       0.010334110  2.327744 0.010334110 0.8489898      141 0.010334110

$less
                                             p.geomean stat.mean      p.val     q.val set.size       exp1
GO:0005921 gap junction                     0.02060227 -2.126883 0.02060227 0.9519007       18 0.02060227
GO:0009897 external side of plasma membrane 0.02825196 -1.916393 0.02825196 0.9519007      156 0.02825196
GO:0005922 connexon complex                 0.02878450 -2.030029 0.02878450 0.9519007       11 0.02878450
GO:0000502 proteasome complex               0.05065164 -1.658523 0.05065164 0.9519007       64 0.05065164
GO:0009986 cell surface                     0.05226120 -1.625685 0.05226120 0.9519007      376 0.05226120

$stats
                                   stat.mean     exp1
GO:0000323 lytic vacuole            2.698674 2.698674
GO:0005764 lysosome                 2.698674 2.698674
GO:0030136 clathrin-coated vesicle  2.654620 2.654620
GO:0005773 vacuole                  2.406280 2.406280
GO:0030139 endocytic vesicle        2.327744 2.327744
```

#### Molecular Processes ####
```
$greater
                                                                                                                          p.geomean stat.mean       p.val    q.val set.size        exp1
GO:0016894 endonuclease activity, active with either ribo- or deoxyribonucleic acids and producing 3'-phosphomonoesters 0.006097157  2.730050 0.006097157 0.939905       14 0.006097157
GO:0030246 carbohydrate binding                                                                                         0.006694199  2.489639 0.006694199 0.939905      174 0.006694199
GO:0005096 GTPase activator activity                                                                                    0.007975348  2.419834 0.007975348 0.939905      216 0.007975348
GO:0008047 enzyme activator activity                                                                                    0.010366378  2.318345 0.010366378 0.939905      347 0.010366378
GO:0016614 oxidoreductase activity, acting on CH-OH group of donors                                                     0.011395450  2.294980 0.011395450 0.939905      104 0.011395450

$less
                                             p.geomean stat.mean        p.val        q.val set.size         exp1
GO:0005125 cytokine activity              1.052495e-06 -4.902969 1.052495e-06 0.0008462057      142 1.052495e-06
GO:0005126 cytokine receptor binding      1.236785e-05 -4.306552 1.236785e-05 0.0049718743      169 1.236785e-05
GO:0070851 growth factor receptor binding 1.136057e-04 -3.825226 1.136057e-04 0.0304463379       75 1.136057e-04
GO:0008083 growth factor activity         4.351051e-04 -3.405550 4.351051e-04 0.0874561234       99 4.351051e-04
GO:0022829 wide pore channel activity     7.930748e-03 -2.586898 7.930748e-03 0.9198389115       14 7.930748e-03

$stats
                                                                                                                        stat.mean     exp1
GO:0016894 endonuclease activity, active with either ribo- or deoxyribonucleic acids and producing 3'-phosphomonoesters  2.730050 2.730050
GO:0030246 carbohydrate binding                                                                                          2.489639 2.489639
GO:0005096 GTPase activator activity                                                                                     2.419834 2.419834
GO:0008047 enzyme activator activity                                                                                     2.318345 2.318345
GO:0016614 oxidoreductase activity, acting on CH-OH group of donors                                                      2.294980 2.294980
```


From the above results it can be said that while the mapped reads increased from Subsampling -3 to subsampling 4 in sample S11. However the overall process remained static as there were no novel processes identified. This effect might be caused as in SN11 subsample4 only reads for the treated samples was increased while other remained the same. One interesting observation was in Subsample-3 as expected Biological processes response to lipopolysaccharide to be one of lowest p-value identified processes. However it was not statistically significant. This might be as number of ENSEMBLE genes don't have counterpart ENTREZ ID which lead to unidentified biological process which might have lead to low p-value in this processes.

### Ides of March - 14/15 -- Finishing up project -- Making of poster ###

Yesterday and Today I was working up with finishing of projects. As the deadline was near, I met with Hugi, Amy to discuss about going forward with project finish ups and poster. As scheduled, we then divided our portions as shown below
![](https://rawgit.com/aerugo/BB2490-RNASeq-Project/master/resources/blackboard.jpg)

My part was to get results for post mapping analysis that meant counts read count in each of features and understanding gene differential expression analysis in each of subsampling scheme. 
 
In order to get understanding of features count from Htseq data I had to dig in count files that we get after running HTseq data. From [HtSeq page](http://www-huber.embl.de/users/anders/HTSeq/doc/count.html) I found out that there are atleast five features (no_feature,ambiguous ...) that leads to loss of our downstreaming analayitcal analysis. I believe it not only due to saturation of sequencing depth but also rather truncated information of RNA information that could have lead to not substantial increase on differentially expressed genes. Additionally, RNA sequencing is not only aimed at mRNA region, other forms of RNA that is tRNA, rRNA which are abundant in cell could have contaminated. Well in preprocessing steps, in retrospective we should have accounted for this fact and remove reads mapped to these regions.  One possible step from here would be interesting to see how much of our data is contaminated with other RNA reads. And will that affect the downstreaming analysis?

Additionally, with earlier Gene ontologies methods I was unsatistfied as it took into consideration whole DESeq results. Hence to test only differential expressed genes, I looked in topGO gene ontology tools and modified the R script accordingly. The analysis now gave similar results as above however , I observed that the p -values are relatively lower as shown below:
```
SS1								
	GO.ID	Term	Annotated	Significant	Expected	Rank in Fisher.classic	Fisher.elim	Fisher.classic
1	GO:0005125	cytokine activity	99	56	15.98	1	9.00E-13	2.70E-20
2	GO:0004872	receptor activity	467	145	75.38	2	0.00072	8.20E-17
3	GO:0038023	signaling receptor activity	352	116	56.82	3	0.05655	1.20E-15
4	GO:0060089	molecular transducer activity	631	172	101.86	4	0.35263	8.30E-14
5	GO:0004888	transmembrane signaling receptor activit...	301	99	48.59	5	0.00169	1.90E-13
6	GO:0006954	inflammatory response	353	163	57.87	1	3.50E-25	< 1e-30
7	GO:0006952	defense response	999	302	163.77	2	0.023	< 1e-30
8	GO:0050896	response to stimulus	3850	819	631.16	3	0.167	< 1e-30
9	GO:0023052	signaling	2786	631	456.73	4	0.335	1.50E-28
10	GO:0044700	single organism signaling	2782	630	456.07	5	0.465	1.80E-28
11	GO:0005886	plasma membrane	1962	456	317.92	1	6.10E-08	2.50E-21
12	GO:0071944	cell periphery	2009	463	325.53	2	0.49	6.50E-21
13	GO:0005887	integral component of plasma membrane	569	177	92.2	3	2.60E-20	2.60E-20
14	GO:0031226	intrinsic component of plasma membrane	594	182	96.25	4	0.32	4.40E-20
15	GO:0005615	extracellular space	497	152	80.53	5	1.00E-16	1.00E-16
								
								
SS2								
	GO.ID	Term	Annotated	Significant	Expected	Rank in Fisher.classic	Fisher.elim	Fisher.classic
1	GO:0005125	cytokine activity	116	61	18.84	1	7.10E-13	1.20E-19
2	GO:0004872	receptor activity	539	163	87.55	2	0.0027	3.40E-17
3	GO:0038023	signaling receptor activity	419	130	68.06	3	0.0899	8.60E-15
4	GO:0005126	cytokine receptor binding	156	64	25.34	4	1.00E-05	8.50E-14
5	GO:0060089	molecular transducer activity	717	191	116.46	5	0.4678	8.50E-14
6	GO:0006954	inflammatory response	390	176	64.41	1	2.80E-23	< 1e-30
7	GO:0006952	defense response	1097	325	181.19	2	0.023	< 1e-30
8	GO:0050896	response to stimulus	4298	902	709.88	3	0.203	5.70E-30
9	GO:0002376	immune system process	1605	414	265.09	4	0.208	1.60E-26
10	GO:0044700	single organism signaling	3107	687	513.17	5	0.282	1.30E-25
11	GO:0005886	plasma membrane	2201	504	358.97	1	1.20E-08	4.90E-21
12	GO:0071944	cell periphery	2258	511	368.27	2	0.71	3.50E-20
13	GO:0005615	extracellular space	576	174	93.94	3	5.00E-18	5.00E-18
14	GO:0031226	intrinsic component of plasma membrane	706	202	115.15	4	0.11	6.30E-18
15	GO:0005887	integral component of plasma membrane	679	195	110.74	5	4.10E-16	1.70E-17
								
SS3								
	GO.ID	Term	Annotated	Significant	Expected	Rank in Fisher.classic	Fisher.elim	Fisher.classic
1	GO:0005125	cytokine activity	115	63	19.15	1	1.00E-13	6.80E-21
2	GO:0005126	cytokine receptor binding	158	66	26.31	2	6.70E-06	4.20E-14
3	GO:0004872	receptor activity	569	162	94.74	3	0.0013	1.90E-13
4	GO:0038023	signaling receptor activity	441	129	73.42	4	0.1392	9.00E-12
5	GO:0060089	molecular transducer activity	752	192	125.21	5	0.4486	5.80E-11
6	GO:0006954	inflammatory response	404	182	68.37	1	2.10E-19	< 1e-30
7	GO:0006952	defense response	1094	333	185.15	2	0.05	< 1e-30
8	GO:0050896	response to stimulus	4414	944	747.05	3	0.69	7.90E-30
9	GO:0023052	signaling	3188	722	539.55	4	0.13	9.70E-27
10	GO:0044700	single organism signaling	3184	721	538.88	5	0.17	1.20E-26
11	GO:0005886	plasma membrane	2301	527	385.17	1	1.50E-06	3.50E-19
12	GO:0071944	cell periphery	2361	535	395.21	2	0.67	1.90E-18
13	GO:0031226	intrinsic component of plasma membrane	724	210	121.19	3	0.12	5.80E-18
14	GO:0005887	integral component of plasma membrane	692	202	115.84	4	2.80E-16	1.30E-17
15	GO:0005615	extracellular space	611	181	102.28	5	1.60E-16	1.60E-16
								
SS4								
	GO.ID	Term	Annotated	Significant	Expected	Rank in Fisher.classic	Fisher.elim	Fisher.classic
1	GO:0005125	cytokine activity	118	62	19.89	1	8.70E-13	4.60E-19
2	GO:0004872	receptor activity	564	168	95.06	2	0.013	2.30E-15
3	GO:0038023	signaling receptor activity	435	134	73.32	3	0.174	1.30E-13
4	GO:0005126	cytokine receptor binding	161	66	27.14	4	7.10E-06	2.30E-13
5	GO:0060089	molecular transducer activity	747	199	125.9	5	0.037	1.20E-12
6	GO:0006954	inflammatory response	409	179	69.85	1	9.60E-21	< 1e-30
7	GO:0050896	response to stimulus	4445	972	759.17	2	0.2593	< 1e-30
8	GO:0007165	signal transduction	3001	702	512.55	3	5.50E-05	8.20E-29
9	GO:0006952	defense response	1127	332	192.48	4	0.0066	9.00E-29
10	GO:0044700	single organism signaling	3224	742	550.63	5	0.357	1.10E-28
11	GO:0005886	plasma membrane	2371	544	400.64	1	5.40E-07	4.90E-19
12	GO:0071944	cell periphery	2432	552	410.94	2	0.7	2.90E-18
13	GO:0031226	intrinsic component of plasma membrane	754	216	127.41	3	0.12	2.90E-17
14	GO:0005887	integral component of plasma membrane	722	208	122	4	9.00E-16	6.30E-17
15	GO:0031224	intrinsic component of membrane	2529	559	427.33	5	0.39	7.20E-16
```

It is good to see Gene ontologies enriched to processes which are related to our project. Amy had done some literature review on the top genes and it seems that it matches with gene ontologies term and function we had gotten from Gene ontology enrichment. I am really happy being able to do gene ontology enrichment analysis as it would mean that there is some biological face to our analysis. 

After all of the results, time was to get some visualization stuffs to go in poster. All visualization stuffs were done in R and this customized [R scripts] (https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/differential_expression/Visualization.R). Bassically, what I did was I counted all the differential expressed genes in all subsampling schemes and figure out what are common genes that are identified in all of methods. This would indicate how well our subsampling was able to find out novel DE genes. We found out at least 800 odd genes that are differentially expressed in all of our samples. I posted my results in the poster. And about poster, It was big mess. By nine in evening, I had gotten some results from Hugi and following that I made some pipeline figures and other results. However, it was disorganized, results were all over the places. And partly due to my chart junk it was bad. Then Hugi and I chatted about how to make it organized. Hugi took over however at the same time I was doing some modification on my own. And at late late night I revised poster and updating the diary. I am thinking of writing a full length article/Report of our work based on my diary and some results (although significance of it will be tested this friday)! And yah "Beware Ides of March" 

## Final thoughts and Poster session ##

On Friday, we had poster session of our project. Although this was not my first poster presentation, it was unique as I had never given poster presentation on any course project before Friday. I think overall poster went good. Although not a natural and articulate presenter, I think I was able to explain objective, methods, results and bottleneck of our projects.

The major objective of our project was to investigate effect of subsampling scheme on downstreaming analysis that is differential expression analysis and Allele specific analysis in large scale RNA sequencing. Early on our projects, we had to devise strategies for effective use of uppmax computational time and space as we had to subsampling and produce multiple sampled files from original data. Considering, the time frame we had, we settled for investigating differential expression analysis in different subsampled data.

We devised a subsampling scheme based on the number of mapped reads all data in a individual sample. The sampling automatically provided us number of subsampling to be performed  and mapped reads in each subsampling data based on threshold of mapped reads in original files(in the present study we set up 10 million as a threshold). We subsequently did differentially expression and gene ontology analysis on these subsampling data. And found that although there was significant in subsample 1 and subsample 4, however, we didn't find any significant increase in differentially expressed genes at FDR 0.05 and fold change > 1. 

One of probable reason for small increase in differentially expressed genes could be rRNA, tRNA mapping in our original mapped reads. In the retrospective, I would first of all remove all the reads that are mapped to tRNA and rRNA in human genome and carried out mapping to Reference genome. Additionally, in counting the reads to genomic features, I would make additional annotation filtering to remove the tRNA and rRNA genomic features in HTseq count data. This would have exactly given us total number of reads in mRNA genomic features in human genome. Also if time would have permitted I used additional Differential expression tools such as Edge to investigate true differential expressed genes. One thing that have to be noted is the number of mapped reads which dont have genomic features as shown in Fig below
 ![](https://raw.githubusercontent.com/aerugo/BB2490-RNASeq-Project/master/results/Screen%20Shot%202016-03-20%20at%206.04.16%20PM.png)

Above features clearly shows that although there is increase in mapped reads, the annotated genomic features dont increse significantly while around 60% of mapped reads goes to unannotated features which obviously could be far more interesting. 

Obviously, future step should be allele specific expression which I was originally interested and still interested in. As Allele specific expression would directly provide information regarding phenotypic state of cell. As I am interested and working on correlating genotype with phenotype, allele specific expression would have been perfect to finding functional SNPs from genome data. However, time constraints and large scale RNA data didn't helped the cause. But I think I have figured out analysis pipeline which I would work on my own (Because logically that would be next step in my project as well). The basic pipeline would be similar to mapping step as in our pipeline, Only difference be additional two pass step in STAR mapping as shown in [GATK RNAseq variant calling] (https://www.broadinstitute.org/gatk/guide/article?id=3891)

![](https://cdn.rawgit.com/aerugo/BB2490-RNASeq-Project/master/resources/RNASEQ_Variant_calling.png). After mapping we would call variant in RNA seq data. If only we could have figured out earlier about  variant calling in RNA seq data, I would have followed this pipeline and tools. However, it has to noted out that variant calling in RNA seq is still thriving research area and future projects could be based on this topic and certainly I would be interested in it. Having called the variants, next step would be to use Geneise tool to investigate allele specific expression in individual patients in two different conditions. It would be interesting to investigate whether there is same gene that would be identified by differential expression and allele specific expression as that would directly be proof of phenotype-genotype correlation between two conditions.

