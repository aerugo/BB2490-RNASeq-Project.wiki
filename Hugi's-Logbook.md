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

This is the TrimGalore report when auto detecting adapters.

````
AUTO-DETECTING ADAPTER TYPE
===========================
Attempting to auto-detect adapter type from the first 1 million sequences of the first file (>> /proj/g2015056/BB2490/proj5_ASE/130104_SN866_$

Found perfect matches for the following adapter sequences:
Adapter type    Count   Sequence        Sequences analysed	Percentage
Illumina        6431    AGATCGGAAGAGC   1000000 0.64
Nextera 9	CTGTCTCTTATA    1000000 0.00
smallRNA        7	ATGGAATTCTCG    1000000 0.00
Using Illumina adapter for trimming (count: 6431). Second best hit was Nextera (count: 9)

Writing report to '/proj/g2015056/BB2490/proj5_ASE/BB2490-RNASeq-Project/data/preprocessed_reads/20160225-trimgalore/SN10_UNST_ATCACG_L001_R1$

SUMMARISING RUN PARAMETERS
==========================
Input filename: /proj/g2015056/BB2490/proj5_ASE/130104_SN866_0197_AC1DLVACXX/Sample_SN10_UNST/SN10_UNST_ATCACG_L001_R1_001.fastq.gz
Trimming mode: paired-end
Trim Galore version: 0.4.0
Cutadapt version: 1.8
Quality Phred score cutoff: 25
Quality encoding type selected: ASCII+33
Adapter sequence: 'AGATCGGAAGAGC' (Illumina TruSeq, Sanger iPCR; auto-detected)
Maximum trimming error rate: 0.1 (default)
Minimum required adapter overlap (stringency): 1 bp
Minimum required sequence length for both reads before a sequence pair gets removed: 25 bp
Output file(s) will be GZIP compressed

Writing final adapter and quality trimmed output to SN10_UNST_ATCACG_L001_R1_001_trimmed.fq.gz

  >>> Now performing quality (cutoff 25) and adapter trimming in a single pass for the adapter sequence: 'AGATCGGAAGAGC' from file /proj/g201$
10000000 sequences processed
This is cutadapt 1.8 with Python 2.7.6
Command line parameters: -f fastq -e 0.1 -q 25 -O 1 -a AGATCGGAAGAGC /proj/g2015056/BB2490/proj5_ASE/130104_SN866_0197_AC1DLVACXX/Sample_SN10$
Trimming 1 adapter(s) with at most 10.0% errors in single-end mode ...
Finished in 312.14 s (21 us/read; 2.85 M reads/minute).


=== Summary ===

Total reads processed:              14,841,304
Reads with adapters:                 5,012,596 (33.8%)
Reads written (passing filters):    14,841,304 (100.0%)

Total basepairs processed: 1,484,130,400 bp
Quality-trimmed:              54,195,694 bp (3.7%)
Total written (filtered):  1,419,196,446 bp (95.6%)

=== Adapter 1 ===

Sequence: AGATCGGAAGAGC; Type: regular 3'; Length: 13; Trimmed: 5012596 times.

No. of allowed errors:
0-9 bp: 0; 10-13 bp: 1

Bases preceding removed adapters:
  A: 30.1%
  C: 32.7%
  G: 22.1%
  T: 15.0%
  none/other: 0.2%
```

## February 26th 2016

I met with Tobias and Sailendra in the afternoon. We went forward with letting TrimGalore auto detect the adapter sequences and Sailendra wrote a script to run this on all read files, followed by a FastQC analysis. We changed the trimming script to include subsequent FastQC analysis. We will run this for all of the data 

Sailendra noticed a strange issue with a very uneven sequencing depth between the samples. It looks like some samples were sequenced to around 40 M reads, while other were sequenced to over 100 M reads. We don't know how this will affect us and we might need to reconsider how we do subsampling.

I started reading up on how to run STAR. The [manual](https://cdn.rawgit.com/alexdobin/STAR/master/doc/STARmanual.pdf) provides good documentation.

To map the reads with STAR, we first need to generate a genome index for a reference genome. We decided to use GRCh38, which we downloaded [from the Ensembl FTP server](http://ftp.ensembl.org/pub/release-77/fasta/homo_sapiens/dna/). We then ran an sbatch [script to generate the index](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/star_generate_index.sh) with STAR using these parameters:

`STAR --runMode genomeGenerate --genomeDir ${output} --genomeFastaFiles ${input}Homo_sapiens.GRCh38.dna.primary_assembly.fa --runThreadN 8`

Generating the index will take some time. We prepared the [script for mapping](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/src/star_mapping.sh) using the generated index, which we will start tonight or tomorrow. We decided to pretty much go with the default parameters of STAR, and to not enable detection of chimeric transcript. Out rationale was that chimeric transcripts do not influence our research question of optimal sequencing depth. We will run mapping with the following parameters:

`STAR --genomeDir ${reference}CHANGETOINDEX --runThreadN 8 --readFilesIn ${input}SN10_UNST_ATCACG_L001_R1_001_val_1.fq.gz ${input}SN10_UNST_ATCACG_L001_R2_001_val_2.fq.gz --readFilesCommand gunzip -c --outReadsUnmapped Fastx --outFileNamePrefix ${output}/SN10_UNST_ATCACG_L001/`

## March 2d 2016

Full day of work with Sailendra and Tobias. We're moving pretty slowly at this this point. It turns out that with the amount of data we have, it takes a LONG time to do the analysis, even on Uppmax. Since we're not all that adept at bash scripting, we waste time starting jobs that fail many hours later. Very frustrating.

Olof came back to us about the unbalanced read counts. This is his email:

```
This is not a big problem, and it's not uncommon that situations like
this arise. For the ASE this doesn't matter since you perform the ASE
detection within a single sample. For the differential expression, the
tools you're using should be robust to situations like this. For the
down-sampling, well it's of course a bit strange that if you downsize
the LPS sample to 50% it's about as many reads as 100% of the untreated
sample. I suggest that when you report the down-sampling, use actual
number of reads (e.g. in a plot, for each sample: number of ASE genes
vs. number of reads), not the percentage of reads kept.
```

We still had to solve how to do the subsampling. Using lanes as subsamples becomes a bit strange so I came up with an idea to subsample based on the graph that Sailendra had generated. My thinking was that since there is sequencing depth is uneven, it could be interesting to subsample with that in mind. First subsample would then use the same number of reads for all lanes, second subsample would cutoff readnumber for all lanes at the number of reads in the largest subset of SN10, third subsample would to the same for SN12 and fourth would include all reads. 

![Subsampling](https://raw.githubusercontent.com/aerugo/BB2490-RNASeq-Project/master/results/Subsample.idea.reads.png)

To slightly reduce mapping time, we will pool each lane from two flowcells into a single pooled lane. We will then map each lane individually, generate a new plot as above and subsample the mapped reads before doing the rest of the analysis. We will subsample randomly based on fractions in the plot above, as calculated in [this excel file](https://github.com/aerugo/BB2490-RNASeq-Project/blob/master/resources/Report_Reads_RNA_sequencing.xlsx?raw=true). 

We then had to write scripts to combine the two flow cell lanes and then to trim the data. I worked on those scripts while Sailendra worked on the downstream mapping script and Tobias worked on automating the excel document we will use to calculate percentages based on number of trimmed, QC:d and mapped reads per flow cell.

```
# section of bash script to combine files 

output=/proj/g2015056/BB2490/proj5_ASE/BB2490-RNASeq-Project/data/preprocessed_reads/20160302/combined/
input_fc1=/proj/g2015056/BB2490/proj5_ASE/130104_SN866_0197_AC1DLVACXX/
input_fc2=/proj/g2015056/BB2490/proj5_ASE/130104_SN866_0198_BC1DAYACXX/

cd ${output}

for directory in ${input_fc1}/S*; do
    cd ${directory}
    for file in *.fastq.gz; do
        file1=$(basename "$file")
        file2=${input_fc2}$(basename "$directory")/$(basename "$file")
        cat ${file1} ${file2} > ${output}${file1}
        gunzip ${output}${file1}
    done
done
```

##March 3d 2016
Late night of project work after work-work. Battled with the trimming script and learned some bash syntax along the way. I'd drafted a script which looped over the files that was kind of inefficient because it just ran one job at a time, but me and Sailendra worked out the kinks over chat while pushing and pulling on git to get four jobs to run in parallell. In the end, we came up with this:

```
## Trimming

module load bioinfo-tools
module add python/2.7
module add FastQC
module add cutadapt
module add TrimGalore

input=/proj/g2015056/BB2490/proj5_ASE/BB2490-RNASeq-Project/data/preprocessed_reads/20160302/combined/
output=/proj/g2015056/BB2490/proj5_ASE/BB2490-RNASeq-Project/data/preprocessed_reads/20160302/trimmed/

SAMPLES=(SN_10_LPS_CGATGT SN10_UNST_ATCACG SN_11_LPS_TGACCA SN11_UNST_TTAGGC SN_12_LPS_GCCAAT SN12_UNST_ACAGTG)

cd ${input}

for i in "${SAMPLES[@]}"; do
    for file in ${i}*"R1_001.fastq"; do
        substring=${file:0:22}
        paired_read1=${substring}"R1_001.fastq"
        paired_read2=${substring}"R2_001.fastq"
        echo "trim_galore -q 25 --stringency 1 --paired --length 25 --fastqc -o "${output}" "${paired_read1}" "${paired_read2} &
    done
    wait
done
```

Sailendra had already run a script for SN_10 though, so we ended up removing it from the array before we submitted it to sbatch. Now we have a nice looping script that runs all lanes in parallell and can be adapted to any samples by just changing the data in the array (and possibly the substring logic). Smooth!

##March 4th 2016
We ran mapping on the rest of the files today. We also decided on a strategy for how to actually do the subsampling. I'm writing a script in python that can apply our subsampling strategy to any number of samples. Why are we doing this? Because we want to build a script that could be useful for finding different subsampling strategies for unevenly sequenced samples. Instead of manually subsampling based on out excel sheet, we could figure out the algorithm we're actually applying here. When I described how I though we could generalise the method we're using to be able to handle any similar dataset, Sailendra though that it might be useful and that he might be able to apply it to his project. Basically, the idea is to list the samples by average number of reads per replicate, then figures out where to apply a "cut" by comparing the averages. If averages of two samples differ by more than some predetermined number of reads, it "cuts" there based on the highest number of reads in the lower of the two sample groups. Here is a part of the script that describes the method, where the input is a list of bam files and read counts.

I'll describe it in more detail later, but more coding will have to wait. Now it's Friday night, and I need a beer.

## March 5th - March 8th
Worked on the subsampling scripts in short bursts. I've had a lot of other work to do, so could only do short sprints of coding.

## March 9th
Discussed current state of project with Olof and the group. We will scrap ASE part of the project and focus on how subsampling affects differential expression analysis instead. In the afternoon, I finished the script.
Basically, it's a three part affair: A python script does the calculations and string mangling to generate the subsampling schemes, a config.ini file takes arguments (should be done through command line later), and a bash script takes the python output and generates directories of subsampled bam files. Subsampling is done with samtools view. Because we don't want to copy large bam files unnecessarily, we use links to refernce files between subsample directories. Scripts in their current form are presented below:

**Example data for bam files and mapped read counts:**
```
#person_1_treated_sample
person_1_treated_sample_lane_1.bam 39000000
person_1_treated_sample_lane_2.bam 34000000
person_1_treated_sample_lane_3.bam 38000000
person_1_treated_sample_lane_4.bam 29000000

#person_1_untreated_sample
person_1_untreated_sample_lane_1.bam 39000000
person_1_untreated_sample_lane_2.bam 30000000
person_1_untreated_sample_lane_3.bam 41000000
person_1_untreated_sample_lane_4.bam 29000000

#person_2_treated_sample
person_2_treated_sample_lane_1.bam 130000000
person_2_treated_sample_lane_2.bam 144000000
person_2_treated_sample_lane_3.bam 168000000
person_2_treated_sample_lane_4.bam 121000000

#person_2_untreated_sample
person_2_untreated_sample_lane_1.bam 60000000
person_2_untreated_sample_lane_2.bam 70000000
person_2_untreated_sample_lane_3.bam 75000000
person_2_untreated_sample_lane_4.bam 80000000

#person_3_treated_sample
person_3_treated_sample_lane_1.bam 60000000
person_3_treated_sample_lane_2.bam 63000000
person_3_treated_sample_lane_3.bam 65000000
person_3_treated_sample_lane_4.bam 61000000

#person_3_untreated_sample
person_3_untreated_sample_lane_1.bam 60000000
person_3_untreated_sample_lane_2.bam 65000000
person_3_untreated_sample_lane_3.bam 63000000
person_3_untreated_sample_lane_4.bam 68000000
```

**config.ini file**
```

{

#INSTRUCTIONS

# Cut given in millions of reads, ie 20 for 20 M.
# Smallest fraction is fraction of highest readcount in lowest cluster to be used for smallest subsample.
# Bam list is a text file with bam file names and read counts, divided into samples.
# Bam files must be listed as follows
#               # Subsample_name_1
#               # filename_1.bam    number_of_reads
#               # filename_2.bam    number_of_reads
#               ...
#               # Subsample_name_2
#               # filename_1.bam    number_of_reads
#               # filename_2.bam    number_of_reads

#VARIABLES

"cut": '20',
"smallest_fraction": '0.5',
"bam_list": 'test_counts.txt'

}

```

**Python script:**
```
# Python code that will be called in a bash script container.
# Clustering is calculated by first generating a dictionary of the bam files and then applying the algorithm.

#! /usr/bin/env python3
import os
import sys


# Parse arguments and get config data


def read_config():
    s = open(os.path.join(__location__, './config.ini'), 'r').read()
    return eval(s)


# Clustering is calculated by first generating a dictionary of the bam files and then applying the algorithm
# generate_bam_dict returns two collections.
# Bam_dict used by calculate_clustering, file_list used by return_subsample_data.

def generate_bam_dict():
    bam_dict = {}
    file_list = []
    with open(bam_list) as f:
        sample = ""
        read_counts = []
        for line in f:
            line = line.strip()
            if str.strip(line) != "":
                if line[0] == "#":
                    sample = line[1:]
                    bam_dict[sample] = {}
                    bam_dict[sample]["file_list"] = []
                    read_counts = []
                else:
                    file_name = str.split(line)[0]
                    read_count = int(float(str.split(line)[1]))
                    read_counts.append(read_count)
                    file_list.append([file_name, read_count, sample])
                    bam_dict[sample]["file_list"].append([file_name, read_count])
                    bam_dict[sample]["average_read_count"] = sum(read_counts) / len(read_counts)
                    bam_dict[sample]["lowest_read_count"] = min(read_counts)
                    bam_dict[sample]["highest_read_count"] = max(read_counts)

    return bam_dict, file_list


# Calculates maximum read_count cut-off for each subsampling and outputs a list.

def calculate_clustering(bam_dict, cut, fraction):
    cut *= 1000000
    tuples = []
    cut_list = []
    max_read_count = 0
    for i, k in bam_dict.items():
        tuples.append((k["average_read_count"], k["highest_read_count"]))
    tuples.sort(key=lambda tup: tup[0])
    last_average = tuples[0][0]
    first_cut = float(fraction)*tuples[0][1]
    cut_list.append(first_cut)  # First cut based on smallest_fraction in config file.
    for i in tuples:
        if i[0] - last_average > cut:
            cut_list.append(max_read_count)
        last_average = i[0]
        max_read_count = i[1]
    cut_list.append(max_read_count)
    return cut_list


# Outputs an array of arrays. Each array is a subsample scheme.
# Each subsample scheme array contains one tuple per bam file.
# Each tuple contains (filename, original read count, sub sample read count, sample name)
# Writes subsample scheme to a file which is read downstream in bash script.

def return_subsample_data(cut_input, fraction_of_smallest_cut):
    bam_dict, file_list = generate_bam_dict()
    cut_list = calculate_clustering(bam_dict, cut_input, fraction_of_smallest_cut)
    subsample_data = []

    output = open(os.path.join(__location__, './subsample_scheme.txt'), 'w')

    for i, cut in enumerate(cut_list):
        output.write("@" + "subsample_" + str(i+1) + "\n")
        subsample = []
        for file in file_list:
            if file[1] <= cut:
                bam_file = [file[0], file[1], file[1]]
                output.write(bam_file[0] + " " + str(bam_file[1]) + " " + str(bam_file[2]) + " " + str(file[2]) + "\n")
            else:
                bam_file = [file[0], file[1], cut]
                output.write(bam_file[0] + " " + str(bam_file[1]) + " " + str(bam_file[2]) + " " + str(file[2]) + "\n")
            subsample.append(bam_file)
        subsample_data.append(subsample)

    return True


if __name__ == "__main__":

    __location__ = os.path.realpath(
        os.path.join(os.getcwd(), os.path.dirname(__file__)))

    # Loading config
    CONFIG = read_config()
    smallest_cut = int(CONFIG['cut'])
    bam_list = str(os.path.join(__location__, CONFIG['bam_list']))
    smallest_fraction = CONFIG['smallest_fraction']

    data = return_subsample_data(smallest_cut, smallest_fraction)
    if data:
        sys.stdout.write("success")
```

**Wrapper bash script:**
```
#! /bin/bash -l
#SBATCH -A g2015056
#SBATCH -t 40:00:00
#SBATCH -J subsample
#SBATCH -p core -n 4
#SBATCH -C thin
#SBATCH -e /proj/g2015056/nobackup/Subsample/subsample_err.txt
#SBATCH -o /proj/g2015056/nobackup/Subsample/subsample_out.txt
#SBATCH --mail-type=All
#SBATCH --mail-user=sailendra.pradhananga@scilifelab.se

# ------------------------
# This script generates subsamples of a set of bam files in the input directory.
# Subsamples and a log file are generated in the output directory.
# Files to be processed must be listed in a separate file formatted as follows
#               # Subsample_name_1
#               # filename_1.bam    number_of_reads
#               # filename_2.bam    number_of_reads
#               ...
#               # Subsample_name_2
#               # filename_1.bam    number_of_reads
#               # filename_2.bam    number_of_reads
#               ...
# Settings and path to list of bam file given in config.ini, which must be present in same file as python script.
# ------------------------

module load bioinfo-tools
module add samtools

output=/proj/g2015056/nobackup/Subsample/
input=/proj/g2015056/proj5_ASE/BB2490-RNASeq-Project/data/star_mapping/20160304-starmapping
output_subsample=${output}

rm subsample_scheme.txt
subsample_status=$(python generate_subsampling.py)

if [ ${subsample_status} = "success" ]
then
    echo "Do you want to generate subsample files? Choose list to see overview."
    select yn in "Yes" "No" "List"; do
        case $yn in
            Yes ) :; break;;
            No ) exit;;
            List ) less -FX subsample_scheme.txt; echo; echo "Do you want to generate subsample files? Choose list to see overview." ;;
        esac
    done
else
    exit
fi

now=$(date +"%m_%d_%Y")
mkdir -p ${output}/${now}

touch tempfile.txt
printf "\n \n" >> tempfile.txt
printf "Subsampling log\n" >> tempfile.txt

while read p; do
  if [[ $p == @subsample* ]]
  then
    mkdir -p ${output}/${now}/${p#?}
    output_subsample=${output}/${now}/${p#?}
  else
    IFS=' ' read -ra line <<< "$p"
    name=${line[0]}
    original_count=${line[1]}
    sample_count=${line[2]}
    if [[ ${original_count} == ${sample_count} ]]
    then
        fraction=$(bc <<< "scale=4;$sample_count/$original_count")
        echo "ln -s ${input}/${name} > ${output_subsample}/${name}"
        printf "ln -s ${input}/${name} > ${output_subsample}/${name} \n" >> tempfile.txt # Should print command to tempfile
    else
        fraction=$(bc <<< "scale=4;$sample_count/$original_count")
        echo "samtools view -b -s 0${fraction} ${input}/${name} > ${output_subsample}/${name}"
        printf "samtools view -b -s 0${fraction} ${input}/${name} > ${output_subsample}/${name} \n" >> tempfile.txt
    fi
  fi
done <subsample_scheme.txt

cat subsample_scheme.txt tempfile.txt > ${output}/${now}/subsample_log.txt
rm tempfile.txt
```


## March 15th - March 16th
Was busy with other projects from March 9th to March 14th, but could work again now.
I met with Sailendra and Amy on Tuesday to discuss how to finish the project. We came up with this strategy:
![](https://raw.githubusercontent.com/aerugo/BB2490-RNASeq-Project/master/resources/blackboard.jpg)
During the rest of Tuesday, I worked on methods section for poster and on the charts. On Wednesday, I spent most time on putting the poster together and fixing some design issues. As for results... well, our subsampling didn't really do much. So much for that idea. I guess negative results are results too. Hooray for negative results. I'll write a post-mortem about this whole project tomorrow or something. This diary is completely lacking all the nonsense we've had to deal with regarding that working with subsampling data like this ends you up with TERRABYTES of data, and we had to spend a lot of time restructuring our project last minute on Uppmax. Talk about big data... Now I'm kind of tired and frustrated after having to put much of the poster together as well. I need some sleep, and Sailendra does too (if you're reading this, go to sleep man!). 

We have a poster now though. That's always something.

![](https://raw.githubusercontent.com/aerugo/BB2490-RNASeq-Project/master/doc/poster/BB2490%20Poster_SP%20Final.jpg)

## March 17th
Alright, lets do a little post mortem on this project.
First things first, it turned out to be a different project than we originally planned. In the initial instructions, were were supposed to do the following:

1. Detect differentially expressed genes in human blood, between a set of inflammatory and a set of non-inflammatory samples.
2. Detect genes that exhibit allele-specific expression in individual samples.

In addition to these two research questions, there was a third objective, described as follows:
"In initial studies, we have seen that these data sets behave rather oddly (e.g., there are surprisingly few differentially expressed genes), and one hypothesis is that the sequencing has reached a depth such that it impairs the ability to find differentially expressed genes and genes with allele-specific expression. Thus, we would like to try a sub-sampling strategy where only a certain percentage of the reads are used."

We set out to find a way to do all of these things. Once we got started however, it quickly became evident that the size of the dataset was a challenge in and of itself. We had around 200 GB of raw reads in compressed text files in fasta format. For each sample, we effectively had 8 technical replicates, two flow cells with four lanes in each. In order to get this data ready for analysis, we had to:

1. Trim adapters and eliminate low quality reads
2. Generate index for STAR RNA-seq aligner based on Hg38.
3. Map reads to indexed reference genome.
4. Subsample the data in some way.

As we started to work on this, it became evident that processing took a long a long time due to the quantity of reads. And every time we processed the data in some way, our total data footprint grew as we didn't want to throw away intermediary data in case we had to backtrack. Once we had mapped the reads to the indexed reference, we then had to generate a number of subsampled datasets, further expanding our already humongous dataset. In the end, we were dealing with terrabytes of data, which put us in a bind once Uppmax implemented a stricter policy on overdrafting hard disk quotas. 

As we were running out of time, we decided to focus on differential expression and abandon the allele-specific expression analysis. We wanted to investigate weather differential expression would change once we subsampled the dataset. In order to do something a bit more general, we developed an algorithm and python/bash script that could be used to generate subsample schemes for any dataset which is sequenced unevenly in a similar fashion as ours. This algorithm worked as expected.

So what about our results? Well, it turns out that subsampling didn't really do much. Only the smallest subsampled dataset behaved differently, which is to be expected as the the coverage is pretty low in that case. It does however also show that coverage seems to become saturated at some point, after which deeper sequencing is not really beneficial, which is also an expected results. So yeah, results are mostly negative, and mostly expected. Very exciting science.

So what could we have done differently? For a start, we could have grasped from the start how much work the data wrangling and logistics of this project would be. It would be easier to do this now that we've developed some familiarity with the tools at hand, and mastered bash scripting with parallell processess. We could also have focused our project more from the beginning, aiming at answering one research question rather than three.

In general, it's been an interesting experience, especially since since we did a lot of our work on Uppmax. I've also become pretty decent at bash scripting, and I even managed to sneak in some python. And I got to try out STAR, which was pretty cool.

Poster session tomorrow. Tobias and Amy are bringing some info on differentially expressed genes on printouts, which we will present as auxiliary material with the poster, that I'll go pick up tomorrow.