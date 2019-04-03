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

For the correction of this assembly Illumina reads will be used. This will be done by **Pilon** as it uses short reads alignment and long reads assemblies to look for inconsistencies

### Assembly quality assessment
### Structural and functional annotation
### Reads preprocessing: trimming + quality check
### Transcriptome assembly
### Differential expression analyses

## Time frame
### Attention to checkpoints
### Plan for long running times

## Data management plan


