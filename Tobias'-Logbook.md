# Logbook - Tobias Frick

## Week one

### Captains log, stardate 1602.17 - Startup

Today we planned some meetings for the coming weeks and later, Hugi introduced me and Amy to PyCharm ans GitHub.
We set up a working directory and also tried to push/pull to the working directory on GitHub. I had some minor problems
with setting the rig up since I'm using Windows but with a little bit of work it got sorted out. We (aka Hugi) also 
checked that GitHub is compatible with UppMax, which it seemed to be. As a last thing to mention, I briefed the group I will be busy taking a lab course the next week which will be occupying most of my time unfortunately.

### Captains log, stardate 1602.18 - Project Description

Today I've created a facebook group for communicating with the group. More importantly the project description and (preliminary) title arrived today so I created a draft of the presentation using the project description and google drive. I also made it clear to the group that they are free to edit it if they wish. PS: Ideally the group would have created the presentation from scratch together, however lack of time before the presentation in combination with poorly matching schedules did not allow this according to me.

### Captains log, stardate 1602.19 - Project Presentation

Today we've presented our projects to the other groups and also listened to the other group presentations about their project. After that rather short session we had a meeting with Olof (our supervisor) and discussed the project description a little more. As a last thing for the group today, we talked a little about what I can do this weekend to make up for my upcoming lab week. It was decided I should look into studies regarding what software to use ans also I should try to find out more about the hypothesis about reaching sequencing saturation.

**Supplemental:** I did some minor searching on PubMed to try and find out more about the hypothesis of depths saturation but did not find anything relevant. 

### Captains log, stardate 1602.21 - Literature study

I have been searching and reading articles regarding the project, mainly focused on finding comparative studies for software (both for DE analysis and allelic bias). Unfortunately I still have not found any documentation of the saturation hypothesis. This is what reasonable studies I've found so far:

**DE software comparison studies:**
doi: 10.1186/1471-2105-14-91
doi: 10.1093/bib/bbt086
doi: 10.1371/journal.pone.0103207
doi:10.3390/bios3030238
doi: 10.3732/ajb.1100340

**ASE software articles:**
doi: 10.1038/nmeth.3582
doi: 10.1093/bioinformatics/btu802
doi: 10.1186/s13059-014-0405-3
doi: 10.1038/srep21134

## Week two

**NB:** I've been busy cultivating cells this week so I havn't had time to work on the project and therefore worked the weekend before and will also put in some extra work the coming weekend.

### Captains log, stardate 1602.26 - Seminar, project discussion and initial runs

The first thing today was attending to the seminar and also presenting our progress since last Friday. During this time, Sailendra also briefed me on what he and Hugi did last Tuesday to make sure I did not miss anything important when reading their results/diaries. We had some minor discussion regarding our problems with Johannes Alneberg.

After lunch Sailendra and I met up to work on the project. We started by discussing what questions we actually wanted to answer with this project, mainly focused around the random sampling and the problems of the unevenly distributed reads in different flow cells. Somewhere around here, Hugi arrived and he joined the discussion. We ended at the point where we were unsure of whether we were supposed to run the analysis on the **pooled genome sub samplings**, **individual sub sampling tests** or if we should try to make all the reads have an **even distribution** by **discarding data**. We decided that we should talk to Olof regarding our problems regarding which question to answer and the "strangeness" of the unevenly distributed reads in the flow cells. We also asked about the hypothesis about saturation in hopes of being provided with some articles on the subject.

![](https://rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/Readcounts.png)

When the email to Olof was sent we started working. Sailendra and Hugi started on the mapping and also looked a little bit at running STAR whilst I looked further into the DE software analysis. After some time of reading I recommended DESeq as a suitable tool for our analysis since it had been recommended by studies and seemed to perform very well. Granted, there was several suitable software but there were only a few which performed at the top level and of these few top-performers (**DESeq**, **edgeR** and **limma**) DESeq was the most commonly mentioned. Being the most common software compared might not be a merit in itself but it also showed to be more documented and therefore I thought that to be a good tiebreaker as for now. Furthermore, edgeR was shown to be more liberal than DESeq but also accepting more FP and having an increased FPR (FP rate) than DESeq which is according to my opinion something that shows it is not as good as DESeq (but it should be noted that is just my personal preference but the group seemed to agree).

https://rawgit.com/aerugo/BB2490-RNASeq-Project/master/resources/DE.comparative.study.PDF
https://rawgit.com/aerugo/BB2490-RNASeq-Project/master/resources/DESeq.comparative.study.2.pdf

One of the articles also mentioned some things about sequencing depths and more specifically what they called **unbalanced sequencing depths**, which seemed to be what we have in our situation. In this study they showed that DESeq (and other DE-software) handled in group variations which would mean that potentially our in group variation will not affect the DE results, which would be nice. It should be noted that a **between group variation** seemed to impact the DE analysis negatively which would mean our current 2:nd sample  (high sequencing depths) sample would be impaired in its ability to find DE genes (DEG).

The last thing I did was to star looking at how GeneiASE works, what it does and what makes it interesting. So far I've gotten some information like: it **compensates for mapping bias** by using a modified binomial distribution, it analyses the icd-ASE which means it cannot only see which allele is expressed more but also make a comparison between two individual conditions. So basically it produces the allelic inbalance for a specific alles whilst also seeing how that balance changes between conditions. By now I have to start to dig into the supplemental information in order to find out more about the method GeneIASE uses to counteract the mapping bias and hopefully we can have a discussion about it at our next meeting with Olof.

### Captain's log, stardate 1602.29 - No meeting

Olof was sick today and therefore could not have a meeting with us, so we postponed the meeting to tuesday.

### Captain's log, stardate 1603.01 - No meeting this time either

Olof is still sick but he urged us to have email any questions and he also put us in contact with one of his master thesis students, Ron. We'll probably talk about that on Wednesday.

## Week three

### Captain's log, stardate 1603.02 - Sub sampling strategy and automating graph generation

When we met today we decided for a meeting with Ron (which neither me nor Hugi could attend to so Sailendra will be going, he had already talked to Ron and decided on a time to meet) and started going over our strategy for sub sampling. We discussed a lot of different options and also a lot about when to actually perform the sub samplings and in that discussion included the computational time needed in order to go for that workflow. In the end we decided that we cannot sub sample before mapping since it would take too much time (based on the initial run of mapping 15 million reads). Something that also had a large impact on this decision was that it was believed that the **mapping should not skew the results** since the mapping is performed individually for each read and so, the amount of reads should have no effect if or where a specific read gets mapped. We also decided on the sub sampling strategy, to take **"absolute"** limits based on where there are imbalances in the sequencing depths, see the picture below. The first sub sample maximum read limit corresponds to **10 000 000** reads (an **arbitrary number**), the second corresponds to the highest amount of reads in the first sample (aka the **sample  with the lowest sequencing depths**), the third corresponds to the highest amount of reads in the second sample (aka the **middle ground in the most unbalanced sample**) and the fourth correspond to **100 %** of the reads.

![](https://rawgit.com/aerugo/BB2490-RNASeq-Project/master/results/Subsample.idea.reads.png)

So by now, Hugi and Sailendra started working on the script for running the trimming and mapping. Meanwhile I worked in excel to automate the calculations and graph generation for the sub sampling for when we can create a graph like the one above but for the number of **mapped reads** in every lane instead of reads. I based that automation on taking the read data and Sailendras original graph, modding it and calculating some extra good-to-have information like the percentage of total reads used for each sub sample. I also made some graphical things like color code the bars according to samples so it is ready to be used on the poster when that time comes.

### Captain's log, stardate 1603.04 - Python coding, log file information retrieval

The first thing we did today, as every day was to go over our strategy and our planning. We could conclude that the project has now reached the point where we can divide the project and code on our own for a while. I ended up with the task to retrieve the number of mapped reads from the STAR output log file and associate that to the corresponding bam file. Hugi (who started working on the sub sampling script) also wanted a header and layed out a good structure for the output file:

```
#SAMPLE+TREATMENT
BAM_file_name     NUMBER_OF_MAPPED_READS
BAM_file_name     NUMBER_OF_MAPPED_READS
#SAMPLE+TREATMENT
BAM_file_name     NUMBER_OF_MAPPED_READS
BAM_file_name     NUMBER_OF_MAPPED_READS
```

So I started dusting of my programming skills which I have used very sparely since applied bioinformatics. I started working in PyCharm on my computer and after an hour of really irritating problems I switched to Sublime on the school computers with Linux. One drawback to that is that I won't update my git history as i program so I'll have to be weary of making any hastily changes. **NB:** I started out in bash and then realised I had to had to read, write, find files and what-not so I switched to python which better suits my programming skills.

Writing this program was kind of hard and I had to learn a lot of new functions, mainly having to do with how to taking a **directory input** instead of just a file name and then **automatically search for bam/log files**. So now, about 5 hours later I have a finished script and have done some bug fixing from when putting the program on Uppmax where the program had some issues (or rather a mistake in my code which lead to reading bam files instead of looking into log files). I made some not-so-elegant solutions in my code which are not that robust to changes in structure and so on but to our purpose they should be sufficient and I also marked them with "### UNSTABLE SOLUTION, [comment]" so I can easily locate them and search for errors if (when) we run into problems later. 

Script: https://rawgit.com/aerugo/BB2490-RNASeq-Project/master/src/subsample_workflow/mapped_read_count.py

Supplemental: The last thing I did was some testing on the Uppmax server and asked Hugi to push the scripts from Github to Uppmax. It went really slow and the number of mapped reads where weird (strange signs and no numbers) but that was an easy fix when I discovered a loop was looping over the bam file list instead of the log file list. I also noted that for this mapping run (29th of February), the headers got messed up since the script assumes the structure is e.g. "SN10_UNST..." which was no the case. It was mixed between the previous example and "SN_10_LPS..." which lead to the header being "SN 10" instead of "SN10 LPS". However, this i decided was a problem best suited to solve upstream in our pipeline so I told Hugi about and left it there. I wanted to test if this updated version was functioning correctly but Hugi wasn't online anymore so I had no one to help me with pushing to Uppmax which lead me to decide that I should check in later this weekend if the script works.

PS. I also found and installed MobaXterm on my computer which allows me to start a local terminal in windows \=(^.^)=/

### Captain's log 1603.06 - Minor update

This evening I checked in on my script in order to see if I missed something when I wrote it. I discovered some minor errors/unclear things in my documentation so I fixed them. I also tested the script on the same mapping directory as two days ago and this time it was back to an anticipated speed (more or less instant) and that it also retrieved the correct data.

## Week four

### Captain's log 1603.09 - Project (official) turnaround

Today I attended the seminar for the posters and afterwards we had a meeting with Olof discussing the conclusion of our project. He presented an idea and we presented our view of the current state of the project. We settled on pursuing the full DE part of the project since that fits better into our current view of the project (Someone got less hits than anticipated for high sequencing depths => we try to sub sample as presented the figure we did a couple of weeks ago in order to see if it is the distribution of the reads making the hits decrease). We also discussed the final analysis and the problems regarding not knowing the golden truth when we finally get our DE results and more or less just stated that we won't have time to make a thorough investigation and our samples do not have any additional information which could be used to assess the golden truth. After this we briefed each other on the sub sampling scripts and how they work, although I had to leave before Hugi was able to explain his whole script. I also said to the group that my next aim should be to start looking at the actual poster design where I'm currently thinking about a something along the lines of "Is less more? - A Unix story" (haha). Also I was thinking we might gain some more attention at the poster session if we decide to make something out-of-the-box thing, like maybe a patch over the results which you open after being presented with the project, our idea and **then** you can look at the results under the patch. This would probably sacrifice some scientific credits while gaining attention and I'm so far positive to the idea of making a **unique poster** in front of making a super-serious poster since that can be delivered by the persons presenting the poster at the session.

Supplemental: My documentation of my script seem to be sufficient since Sailendra did some changes to it's function without needing my help or instruction. Nice.

### Captain's log 1603.10 - Helping from a distance

I helped Sailendra who was wondering a little bit if the results he was getting from my script seemed to be fine for putting into Hugis script. Both me and Hugi agreed that the data would probably be fine. I looked a little bit into the DE results uploaded to git (in the form of volcano plots). They seemed to make sense so I got curious of how the number of found DEGs would be found for the different sub samplings. I guess I'll have to wait for the results before we can compare the numbers. 

## Week five 

**NB:** I've got upcoming exams this week so much of my time will go to studying the final bit in preparation of those. Unfortunately they are both on the day before the project presentation. However, I mentioned this to the group on our first meeting so it won't be a surprise at least but it is a pity when deadlines line up.

### Captain's log 1603.14 - Full sub sampling results

Today the full sub sampling results came in. Sailendra said they seemed to have no negative effect on the DEGs which means they (probably). This was not the results we were "hoping" for, since our hypothesis would have been strengthened if the sub sampling would have been affected by some or several of our sub samplings. As of now it seems like that the data behaves as a saturated DE experiment where  further sequencing depths does not add anything as have been discussed in many articles looking for the most efficient sequencing depths. This intuitively makes sense but at the same time the starting point of this analysis was that we should be getting too few DE so we should probably compare our results to the results obtained back then. There is a possibility our experiment has been scewed towards finding more DE since we only use 3 biological replicates and not 16. 16 biological replicates would mean a less powerful analysis but the DEGs found would also be more general in the sense that they are present in a larger biological variation (more "general" DE genes for this treatment). So by now I would like to find out more about the exact analysis performed initially to give rise to our project with things as with **which programs were used** aka the pipeline, **if the replicates were pooled for the DE tests**, **if all 16 samples were pooled**, **how large variation is expected from going from 3 to 16 biological replicates** from literature and I should also probably look into what exact analysis we performed. When these factors (maybe some more) have been compared we might be able to see some possible connections to recommend some future work on the data.

**Supplemental:** Apparently we did both individual DE experiments as well as grouped with biological replicates. This was done by providing HTSeq with the three BAM files and supposively marking them as replicates. I did not know this could be done with HTSeq so I'm currently a little bit skeptical if it is able to mark them as replicates in order to test for the differences in distributions between and within the groups. However, this would also be a very useful feature for a software made for counting data so it is definitely not something that would surprise me if they incorporated in their program. I'll have to look into HTSeq and see what it is capable of in order to make sure our DE experiment has had properly marked groups. 

### Captains log, stardate 1603.16 - Keeping an eye out

I've been keeping an eye on the project while studying, mostly trying to keep updated on the status of the project and too see if they needed answers from me (or if I could provide any answers). I also looked through Amy's Ontology work and it seemed fine. When the final poster was done I looked through it and it was really good.

![](https://raw.githubusercontent.com/aerugo/BB2490-RNASeq-Project/master/doc/poster/BB2490%20Poster_SP%20Final.jpg)

### Captains log, stardate 1603.19 - Poster session & Conclusion

Today we presented the project and it went fairly well. I have learned it can be quite hard to give a good picture of what  you have been doing in a project whilst not confusing your audience. Something which I had not anticipated was that the session also gave us room to reflect on our project and future work. The other posters were also very interesting and I got a chance to see what posters I liked, what I liked about them (etc.) and how this reflected on our poster. I have to say, it stood up quite well to my internal feedback with only one drawback, maybe some more effort should have been put into explaining the pictures (and it should say FDR < 0.05 and not 0.05 %). They were sometimes a little bit tricky to show what they depicted. Now I thought I should share some final thoughts about the project and where I leave it.

The project ended up giving a "negative" result, that is to say the anticipated effect did not happen. The DE results seemed to be in accord to what is expected in a normal DE experiment (we got ~1000 DEGs for high sequencing depths and normal numbers have seemed to be around 1000-2000 DEGs when I've looked in literature, one of them on LPS treatment i think). It should also be noted that the smallest sub sample found less but it had ~30 000 000 mapped reads per flow cell which I've gotten the picture is corresponding more to medium sequencing depths which should impair the ability to find lowly expressed DEGs. There are some biological relevance to the results but I think more analysis should be performed before stating anything about this since a more in depths study should be needed to be sure (according to me). 

So what should be done if this project were to continue? A lot of our work went into automating the process in order to have a very easily replicated pipeline and furthermore it would also make it easier to scale the project up to the full 16 samples. The sub sampling script is also highly adaptable and can work for many kinds of sub sampling if some basic knowledge of python is available. So for me personally, I would scale up the process and see if the full sample size would increase the biological variance enough to see the impaired ability to find DEGs which gave rise to this project. If it was found again the full sub sampling should be done to see if the sub sampling effects the results here or if it only is the biological reference. 

How should our results be validated further? Well a lot of things can be improved, most notably one should probably try different software for the DE, where I suggest limma (see earlier in the project for motivation). This could provide us with the answer if it only is DESeq which seems to handle the unbalanced sequencing depths or if it is fixed with normalization. Another thing is that the sub sampling should preferably be done before the mapping since it would replicate the situation we were trying to model better, which was not done mainly due to time constrictions. As mentioned before, more effort should also be put into the actual biological analysis to answer the questions "What did we find of what we would expect to find? What did we not find of what was to be expected? How much of the DEGs could not have been anticipated from a LPS treatment?".

I can go on and on about this and get in to greater detail about further work and flaws in our method but I think I've covered the most relevant parts of them above. So that concludes this project for me,

Captain signing off at 22:03. Computer, terminate log entry.

[id]:http://cdn.wccftech.com/wp-content/uploads/2015/06/Patch_starfleet_command_2000.png