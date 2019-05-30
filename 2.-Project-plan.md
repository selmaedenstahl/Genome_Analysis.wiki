# Project plan - Paper V

## Introduction
This is a project plan of re-analyzing data in a similar way as the in the article ‘The draft genome of tropical fruit durian (_Durio zibethinus_)’ (Teh BT _et al._ Nat Genet. (2017)). The project is part of the course Genome Analysis (1MB462). 

## Project Overview
### Goals
The aim of this project is to, in a similar way as the authors of the article, analyse the durian fruit data provided from https://www.ncbi.nlm.nih.gov/sra/?term=durian in different ways. The goals of the project can be divided into two sections; personal goals and research goals.

Personal goals:
- Get a better understanding of how to use bioinformatic tools and when to apply them
- Interpret and understand information from a scientific article to re-analyze data in a similar way

Research goals: 
- Produce/annotate a draft genome assembly of a part of durian fruit
- Produce a transcriptome assembly and from different plant organs examine differential gene expression related to durian fruit traits 

### Research questions
-  What does the durian fruit genome look like?
-  How does the transcriptome data vary between different plant organs?

### Type of sample
Genome assembly:
The samples used in the genomic analysis are DNA from the stalk in D.zibethinus Musang King durian fruit. These samples were taken from a plantation in West Malaysia. 

Transcriptomics and differential expression:
The samples used in the transcriptomics analysis are from stem, root and leaf from D.zibethinus Musang King durian fruit. 

### Type of data
Genome assembly: 
For the genomic analysis PacBio reads corrected with Illumina reads are used

Transcriptomics and differential expression: 
For the transcriptomics analysis Illumina RNA-seq data is used

## Analyses/Softwares
Different softwares and analyses will be applied for the different stages/parts of the project. These are listed below. 

### Genome assembly
For the genome assembly the software **Canu** will be applied. As the data that is going to be used for the assembly is PacBio single molecule long-reads Canu was the choice of software since it is an assembler that is designed for long-read sequences. 

For the correction of this assembly Illumina reads will be used. This will be done by **Pilon** as it uses short reads alignment and long reads assemblies to look for inconsistencies in assembly.

### Assembly quality assessment
### Structural and functional annotation
### Reads preprocessing: trimming + quality check
### Transcriptome assembly
### Differential expression analyses

## Time frame
Table 1 shows a time frame table for the estimated times of each analysis and the planned days of running softwares/analyses. The plan is to be done with running softwares on the data by 24/4, to then start analysing the data and have a good amount of time to interpret the results.

_Table 1 - Time frame of the project_

| Analysis | Estimated time | Days |
|---|---|---|
|Reads preprocessing - FastQC, Trimmomatic |3min, 10min (2 cores)| 12/4|
|Genome assembly - Canu | 17h | 5/4, 11/4 |
|Alignment - BWA | 1h (2 cores)| 12/4 |
|Assembly correction - Pilon | 30min (2 cores)| 11/4, 12/4|
|Assembly quality assessment - MUMmerplot, DCFtools | 5min (1 core), 1h (1 core)| 12/4 |
|Transcriptome assembly - Trinity|5.5h (4 cores)|12/4, 24/4|
|Structural and functional annotation - Marker2 |12h (4 cores), 6h (4 cores)| 25/4, 2/5|
|RNA mapping - Tophat| 5h (2 cores)| 2/5, 7/5|
|Differential expression analyses- Htseq | 5min (1 core)| 7/5|


### Attention to checkpoints
Table 2 shows the timeline and planned milestones in the project. As by right now the time after 13/5 are free from activities. This is to allow for unexpected events during the project, such as longer running times than estimated or need to redo a part of the lab. 

_Table 2 - Milestones of the project_

||5/4|11/4|12/4|24/4|25/4|2/5|7/5|13/5|16/5|17/5|23/5|24/5|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|Genome assembly|||Done|
|Alignment|||Done|
|Assembly correction|||Done|
|Assembly quality assessment|||Done|
|Reads preprocessing||||Done|
|Transcriptome assembly||||Done|
|Annotation||||||Done|
|RNA mapping|||||||Done|
|Differential expression analyses|||||||Done|
|Biological interpretation of the results||||||||Done|

### Plan for long running times
The plan for long running times is, for very long running times, to try and run the analyses over the night or the weekend i.e by sending batch jobs. This to have more time to handle/prepare data and discuss different parameters of analysis during the labs. I'd like to take as much advantage of the lab assistants expertise of the softwares/analysis as possible. I will also take the time to log/document project events and what I have done. 

One long running time will be the Genome assembly with Canu (estimated time 17h). During this time I will try to read about and discuss the upcoming analyses such as Pilon and DCFtools. This because I want to be prepared when it is time to run those softwares. If possible I will also try to do the preprocessing of the data in transcriptome analysis since this data is not involved in the genomic analysis. 

More generally my plan for long waiting times is to:
- look into/understand upcoming analyses in the project
- document how I have done analysis/methods and project progression
- start preparing data for next analysis


## Data management plan
The data used in this project will be the real data from  the article ‘The draft genome of tropical fruit durian (_Durio zibethinus_)’ (Teh BT _et al._ Nat Genet. (2017))and will be taken from NCBI Sequence Read Archive (SRA). Even if it is just a part of the durian fruit genome that will be used in this project, the genome of an eukaryotic organism will require some space. This will be handled continuously as the project proceeds by managing the available space. Big data files will be compressed/made to soft links.

The data will be stored and analysed in UPPMAX since UPPMAX offers large storage space and high computational power. The data will be stored in my UPPMAX home directory in different directories such that data, code and analysis are separated. E.g the data directory will contain directories; metadata, raw data and trimmed data so that these are never confused or mixed up and always on the same place. 

The analyses will be run at my home directory in UPPMAX
using the working nodes. 

All code written in the project will be hosted in GitHub. Github will also be the place where all documentation of analysis, methods and results will be gathered. I.e. GitHub will consist of commented code, all documentation related to the project and the project plan.  








