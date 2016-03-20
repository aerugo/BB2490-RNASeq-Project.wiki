# 17/2/2016

Today we had the first meeting for our project. Hugi suggested us to use Github and PyCharm as the programming tool for this project. We all agreed to him. Using Github, all group members can share and edit the codes without messing them. Sometimes, we do not know which one is most updated version and Github can help us solve this problem. We scheduled several meetings afterhand so that we can discuss and exchange ideas. This is the first time for both Tobias and me to deal with Github, Hugi was really nice that he gave us a small tutorial about Github (pull and push request). This is also my first time dealing with programming, hopefully, I can make it and I believe I can learn many programming skills in this project.

# 18/2/2016

We had the project instuction from Olof, and the following is the brief summary of our project.

Title:The effect of subsampling of large RNA-seq data sets on gene expression analysis

Objective: 1. To find differentially expressed (DE) genes between inflammatory and noninflammatory human blood 2. Investigate the allelic bias for the individual samples

Data: Blood samples from 8 individuals, 2 samples per individual. For each individual, one part of each sample was treated by LPS and one part was left untreated, thus resulting in 16 samples. 8 samples treated with lipopolysaccharides (LPS) and 8 untreated in order to get an inflammatory response.

Hypothesis: Deep sequencing impairs the finding of the DE genes.

Random sub samplings will be performed where only ~30-75% of the total data will be used in order to see how it affects the results.

# 19/2/2016

We had meeting with Olof. TO reduce the memory and computational time required for mapping, we will only deal with three individuals but not 8. What we have to do before mapping to reference genome is to remove the adaptor from reads and check the quality of the reads so that we can remove the one with poor quality. We have little discussion about how to do subsampling and the idea is the sampling should be carried out after processing but before mapping.

# 23/2/2016

We had the data from Olof and started to look into and get familiar with them. Hugi and Sailendra came up with an idea how to do subsampling. We use the lane 1 from both flow cells, followed by lane 1 and 2, then 1,2,3 and finally all lanes. This allows us to perform and compare the result of using 25%, 50%, 75% and 100% of data.

# 25/2/2016

We ran TrimGalore with our data to autodetect and remove the adapters from the reads. It seems that it could remove some overrepresented kmer sequence at the end of the reads.


# 4/3/2016

We ran the remaining files today. After discussion, we came up the subsampling idea, that is we first combine the each lane from two flow cells into an lane so as to reduce the mapping time. After we mapped the lanes individually, we can know the number of reads in each lane. The first subsample would use the same number of reads for all lanes. For the second subsample, we would cutoff readnumber for all lanes at the number of reads in the largest subset of SN10, and for the third subsample, we would cutoff readnumber for all lanes at the number of reads in the larfest subset of SN12 and the last subsample would include all reads. This can allow us to perform and compare the result of using 25%, 50%, 75% and 100% of data. We have listed all the tasks we have to achieve in this moment and each of us is responsible for one of the task. I am less familiar with programming so I will focus more on making the draft of the poster. I am going to use Affinity Designer to make the poster.
![](https://raw.githubusercontent.com/aerugo/BB2490-RNASeq-Project/master/results/Subsample.idea.reads.png)

# 5/3/2016

This is my first time to use software to make poster. Today I watched many tutorial videos so as to get familiar with Affinity Designer and tried a bit to make a poster. I found that making poster with graphic software is not that hard.

# 7/3/2016

Today I started to make the poster template. It likes this. Up till now, we have did trimming. I have tried adding some description of our project in the project. Subsampling and mapping are still being processed, we can later add the result of subsampling and mapping after we finished.
![](file:///Users/amy/Desktop/BB2490%20Poster%20.png)

# 15/3/2016

Meeting with Hugi and Sailendra. We removed all the unneeded file from Uppmax and moved some to nobackup so as to not overdraft the main project catalog. All mapping have been done. Sailendra also processed HTSeq, what we need to do is to look into the data we got. We have listed what we got from now.

Results
1.Mapped reads                        
2.subsampling Algorithm  
3.subsampling of mapped reads  
4.gene to read counts for subsamples 
5.differential expression 
6.gene ontology 

We have divided the results into 6 parts and each of us takes one or two to deal with. I am going to look into gene ontology. Start with some background. It classifies functions along three aspects: molecular function molecular activities of gene products cellular component where gene products are active biological process pathways and larger processes made up of the activities of multiple gene products. Sailendra had sorted out the differentially expressed gene from subsamples, I searched for their coding protein and study gene-associated response and disease so as to related the DE result to inflammatory response elicited by LPS. I found out that there are six kinds of feature associated with phenotype LPS, they are cellular response to lipopolysaccharide, LPS binding, lipopolysaccharide-mediated signaling pathway, positive/negative regulation of lipopolysaccharide-mediated signaling pathway and tolerance induction to lipopolysaccharide. From the sabsamples, I could only find features associated with phenotype cellular response to lipopolysaccharide, positive regulation of lipopolysaccharide-mediated signaling pathway and tolerance induction to lipopolysaccharide.  

# 16/3/2016

This is our final poster.
![](https://raw.githubusercontent.com/aerugo/BB2490-RNASeq-Project/master/doc/poster/BB2490%20Poster_SP%20Final.jpg)   

# 18/3/2016

Today is the show time. This is my first time to have poster presentation. I did not expect there are snacks and beverage, this is more causal than what I expected. 

From this presentation, I found that sometimes it is difficult to make a graph which is easy for audiences to get we have and want to present. We are the one who do research so we know what they means. During the poster presentation, fews people ask for further explanation of the graphs, I think maybe we need some improvement on graph so as to make it more reader-friendly and understandable.

Compared to other groups, I think we have much more data to deal with, and yes this is challenge to us because the project takes so many computational time to do the trimming and mapping. But, we have try to do something to reduce the computational time, like combining reads from same lanes in two flowcells so that we have 48 samples rather than 96 samples to do mapping. 

We do not have enough time to do whole samples, but with the pipeline we made for this project, I think we can try full 16 samples from 8 individuals next time, and hence we may have enough biological variance enough to look into the impaired ability when the sequencing depth is to high.

As I said before, I did not have any experience with programming before, but from the course, I realize how effective and efficient programming tool can bring to us. Thanks my lovely groupmates to take care me and forgive all the mistakes I made and also my poor programming background. Last but not least, this is also my first time to type logbook, this is a nice method to record thoughts and what I did, and most important is it is much more easier for me to catch up what my groupmates have done. It is a excellent idea to introduce this logbook writing habit to my groupmates when we are doing the final year project, I believe this can facilitate communication and exchange of idea in group.

The End... 

 