# W. 14
## Thursday 4/4-2019
At home sick

## Friday 5/4-2019
At home sick

# W. 15
## Thursday 11/4-2019
- I started with organizing my working directory by creating separate folders for analyses, code and data. 
- Soft links to the different kind of raw-data; Illumina reads, PacBio reads and trimmed/untrimmed transcriptome reads were created and put in my working directory under the folder raw_data
- After looking at the PacBio reads, reading about Canu and talking to people in the lab I realized that Canu performs both correction, trimming and assembly. Trimming of the PacBio reads was not needed before running Canu.
- I wrote a batch script to perform Canu since the assembly would take about 17h to perform. Canu was run for the PacBio reads in default mode with the parameter "genomeSize" set to 24M. The size for scaffold 11 was found at NCBI (https://www.ncbi.nlm.nih.gov/Traces/wgs/NSDW01?display=contigs). The batch script can be found in GitHub in the directory "batch scripts".
- The script was successfully committed and started running over the night.   
- Next I started reading about the next steps in the project BWA and Trimmomatic to understand how to run the programs and what parameters to use. 

## Friday 12/4-2019
- Started with taking a look at the output from the Canu assembly that had been finished over the night. There were a lot of output files. Put the fasta output file could be identified as "pacbio_assembly_20190411_scaffold_11.contigs.fasta". 
- BWA was run using the fasta output form the Canu assembly and the paired-end Illumina reads. This using a batch script that can be found under "batch-scripts" in GitHub. More information about the BWA analysis can be found under the Wiki page "Genome Assembly" under "BWA". 
- After receiving the output file from BWA and reading about the Pilon assembly correction analysis, a batch script for the Pilon correction was written and started. More information about the Pilon analysis and the files/parameters used can be found under the Wiki page "Genome Assembly" under "Pilon".

# W. 17
## Wednesday 24/4-2019
- Started with organizing the 02_genome_assembly folder in Uppmax such that the results from the different analyses (canu, bra, pilon) were kept separately.
- I continued with taking a look at the output from the Pilon analysis which looked good. I decided to start with the preprocessing of RNA-seq using Trimmomatic before starting with the annotation of the genome assembly. By looking at the RNA reads I could see that we had two fastq files that needed trimming before transcriptome assembly. These were in the "untrimmed" file in the folder raw_data and were forward and reverse strands. 
- I started with checking the quality of the reads before trimming by using FastQC. The command used on the transcriptome reads while standing in the raw_data folder was: "fastqc -o ~/genome_analyses/analyses/01_preprocessing/fastqc_raw/ SRR6040095_scaffold_11.1.fastq.gz SRR6040095_scaffold_11.2.fastq.gz". The result was put in the folder fastqc_raw under 01_preprocessing. The result was viewed by copying the html files to the local computer. 

## Thursday 25/4-2019
- I continued from yesterday by taking a look at FastQC result, and I could see that the reads already were of good quality and that the reads did not contain any adapter sequences. But I needed to remove some trailing low quality or N bases. 
- I loaded the module Bioinf-tools and then the module Trimmomatic/0.36
- I ran trimmomatic on the reverse and forward strand and with following parameters and following command:' java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE -threads 2 /home/seed5004/genome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffold_11.1.fastq.gz /home/seed5004/genome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffold_11.2.fastq.gz output_forward_paired_SRR6040095_scaffold_11.1.fastq.gz output_forward_upaired_SRR6040095_scaffold_11.1.fastq.gz output_reverse_paired_SRR6040095_scaffold_11.2.fastq.gz output_reverse_unpaired_SRR6040095_scaffold_11.2.fastq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36'. The result was put in the folder trimmomatic under the folder 01_preprocessing. 
- After this FastQC was ran again on the output from trimmomatic to see if the quality of the reads had improved.
- Before the transcriptome assembly could be run, the RNA-reads needed to be mapped against the reference genome. For this I was going to use TopHat. But, before TopHat could be run the reference genome needed to be indexed. This was done using the module Bowtie2. The batch script including the command for indexing the reference genome can be found under 'batch scripts'. 

# W. 18
## Wednesday 1/5-2019
- I moved the trimmed RNA-reads from Trimmomatic to the same directory as the already trimmed reads.
- Continued with running TopHat using the indexed reference genome an all the trimmed RNA reads. In the script I used a loop with the help of one of the TAs. The script and command for running TopHat can be found under "batch scripts". The run used 4 cores and took 1h.
- Now Trinity - RNA assembly was next. 

## Thursday 2/5-2019
- Before being able to run Trinity, the .bam-files from the TopHat output needed to be merged and then sorted. This was done using the module samtools merge and samtools sort. 

The merging was done using following command:
"samtools merge merged_tophat_output.bam tophat_out_SRR6040092_scaffold_11.1/accepted_hits.bam tophat_out_SRR6040093_scaffold_11.1/accepted_hits.bam tophat_out_SRR6040094_scaffold_11.1/accepted_hits.bam tophat_out_SRR6040095_scaffold_11.1/accepted_hits.bam tophat_out_SRR6040096_scaffold_11.1/accepted_hits.bam tophat_out_SRR6040097_scaffold_11.1/accepted_hits.bam tophat_out_SRR6156066_scaffold_11.1/accepted_hits.bam tophat_out_SRR6156067_scaffold_11.1/accepted_hits.bam tophat_out_SRR6156069_scaffold_11.1/accepted_hits.bam" 

The sorting was done using following command:
"samtools sort merged_tophat_output.bam -o sorted_merged_tophat_output.bam"

- After this I wrote a script for running Trinity. Trinity was run to do the RNA assembly against the reference genome. To read more about the transcriptome assembly and Trinity look in the folder 'Transcriptome assembly' here in this Wiki.

# W. 19
## Tuesday 7/5-2019
- Trinity was run successfully and was finished after 4h.
- Before running Maker I decided to remove some data from my home directory to create space for new files. I removed duplicated files that I created for FastQC.
- To get started with genome annotation and maker I followed this guide: https://reslp.github.io/blog/My-MAKER-Pipeline/. And created a batch script for step 1 in the pipeline. More information about the genome annotation and the different steps can be found under 'Annotation' in this Wiki.

# W. 20
## Monday 13/5-2019
- Started with the second step of maker. Talked to the TA who said that I have to be careful when running maker and make sure that I always have a backup from the result of the previous step. This because if maker crasher this can cause total loss of information from the analyses. 
- I continued following the maker guide: https://reslp.github.io/blog/My-MAKER-Pipeline/ for the second step of the analyses. The number of genes found from the output was 1005. I had zero errors. 
- A .hmm file was created and maker was run again. For more information look in the directory "Annotation" in this wiki. Also, a backup of the output was also created before maker was run again.  
 
# W. 20
## Thursday 16/5-2019
- Maker was run again using the snap hmm file provided from the last step snap. When running step 2 again/training snap from the new maker output, it said that I had 0 genes. Something had gone wrong. 
- While talking to the TA he said that this was an error that they also saw last year and that he does not know what to do about it. He said that it probably has something to do with Uppmax. He said that I could try and run it again and see if it crashes again otherwise just continue doing the other steps and not train Snap. He also said to exclude GeneMark, so the last part of Maker will be Augustus and then run Maker one last time with all the flags from Snap, Augustus and so on.
- I tried running the Maker Snap step a second time from the backup to see if the result would be any different.

## Friday 17/5-2019
- This time Maker finished after 7h. I started with taking a look at the output by redoing step 2, to extract the output and see if the number of annotated genes were still zero or if I actually got I good result. 
- The result was the same as last time, 0 genes were annotated. I decided to proceed the pipeline of Maker without training snap.
- The next step in the pipeline was to run Augustus. For this I needed to convert the ZFF files to GBK files. This was done by copying a script 'zff2augustus_gbk.pl' that could be found using the guide. I put the code in the same directory as the files I wanted to convert and then run the script.
- After this I followed the guide, step 6, to run augustus I used Arabidopsis as my_species. I also had do make a config file. Read more under "Annotation".
- I ran the different steps for Augustus, copied the config file from project augustus folder, and then run the step of augustus optimization in batch, the script for this can be found under "batch_scripts".
- I tried running augustus one time and got time out after 10h. I ran it a second time for 20h hours and again got failed in time out. By now I did not know what to do and I had to ask for help on how to proceed with the maker step. 

# W. 21
## Monday 20/5-2019
- After talking to TA I decided to start over with the maker step since my genome was totally splitted up and it found so many more genes that was expected, probably because of the bad genome assembly
- I started over with Maker from step one with a the downloaded scaffold 11 from NCBI. But the same thing happened again at step 2, it showed zero genes. The same thing also happened when I tried to run Augustus I got failed because of time out after 10h. 

## Thursday 23/5-2019
- After several steps of trying to make SNAP and Augustus to work, I asked the TA for advice and he said to proceed with the differential expression with the help of the annotated scaffold from NCBI, it could be found in the following link 'https://www.ncbi.nlm.nih.gov/nuccore/1243892975'.
- Before proceeding with the differential expression, the software EggNOG was run to see what kind of proteins were present in the scaffold. I took the proteins from the same page as before and downloaded both the proteins and the annotation for scaffold 11 in NCBI.
- EggNOG was run online here 'http://eggnogdb.embl.de/#/app/emapper'. 
- In HtSeq I had to use mapped RNA-seq reads against my reference genome. I had to redo the mapping using TopHat, but this time against the NCBI-scaffold genome in order for it to give a understandable result in the differential expression. 
- For this I removed all the TopHat files to my local computer and started over with the TopHat step. Then I indexed the scaffold 11 taken from NCBI. Then I ran the topcoat_alignment batch script with new paths to the files.

## Friday 24/5-2019
- 

 