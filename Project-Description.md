**Student project BB2490 – spring 2016**

**Preliminary title:**
The effect of sub-sampling of large RNA-seq data sets on gene expression analysis

**AIM: **
To find differentially expressed genes, and genes exhibiting allele-specific expression, by using a sub-sampling strategy of a very large RNA-seq data set.

**BACKGROUND **
This is a study aimed at detecting (i) differentially expressed genes in human blood, between a set of inflammatory and a set of non-inflammatory samples, and (ii) genes that exhibit allele-specific expression in individual samples. To this end, we have collected blood samples from 8 healthy volunteers (numbered 10, 11, 12, 14, 15, 16, 17, 18). White blood cells were extracted, and for each individual, one part of each sample was treated by LPS and one part was left untreated, thus resulting in 16 samples. LPS (lipopolysaccharide) stimulus is known to elicit an inflammatory response. Inflammation processes have been implicated in several diseases, e.g., cardiovascular disease. 
In initial studies, we have seen that these data sets behave rather oddly (e.g., there are surprisingly few differentially expressed genes), and one hypothesis is that the sequencing has reached a depth such that it impairs the ability to find differentially expressed genes and genes with allele-specific expression. Thus, we would like to try a sub-sampling strategy where only a certain percentage of the reads are used.

**DATA**
The data consists of Illumina HiSeq2000 sequence reads of length 2x100 bases (paired-end) from an RNA-seq experiment. In total there are 16 samples (8 with LPS, 8 without) with raw number of reads (before quality controls) >100 millions per sample. The data are currently not released to the public domain, but owned by us and our collaborators at Karolinska Institutet. Data are on UppMax. Further instructions as to how to access the data will be provided.

**DIFFERENTIAL EXPRESSION OF GENES**
You should use suitable methods to find the differentially expressed genes comparing the set of 8 LPS-treated samples with the set of 8 untreated samples. It is advisable to use programs already installed and available (as modules) at UppMax. Before the actual differential expression analysis, you should check the quality of your data and remove bad quality reads. Use e.g., fastqc, cutadapt, etc. to do this.

**ALLELE-SPECIFIC EXPRESSION OF GENES**
The second part of the project is to investigate allele-specific expression (ASE), with focus on the "static ASE" (see Edsgärd et al (2016) for a definition). This is done individually for each sample, i.e., for all 16 samples; however, it is advisable to start off with, say, 2 samples in order to test that everything works as intended, and then scale up to all 16 samples. Here you should use the method GeneiASE (v1.0.0), https://sourceforge.net/projects/geneiase/.  

**SUB-SAMPLING**
Before performing the differential expression and ASE analyses, you should sub-sample the available data. The suggested range is to randomly pick ~30-75% of the data. Given time constraints for the project, you should pick 3, maybe 4, points within this interval. The subsampling should either be performed on the fastqc files where all quality controls have been performed, or directly on the files with mapped reads (. There might be programs/scripts available that performs the sampling, otherwise you could write your own script.


Part of the project is to locate the proper tools and to learn how to use them. We don't expect you to come up with publication-ready high-impact results, and you may not be able to perform each and every analysis outlined above, but we do expect you to perform a reasonable analysis of the data and to present it, along with your interpretations, on your poster. Your individual project diaries would be the perfect place to put the documentation of your efforts: plots made, commands executed, files downloaded etc.

**SUGGESTED LITERATURE AND WEB RESOURCES:**

In addition to the literature provided during the course, one suitable start is:

Edsgärd et al, "GeneiASE: Detection of condition-dependent and static allele-specific expression from RNA-seq data without haplotype information" Scientific reports 6:21134 (2016), http://www.nature.com/articles/srep21134, and references within this paper.

Note: these suggestions are merely starting points for your continued literature and web search.
