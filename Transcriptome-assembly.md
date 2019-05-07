# Information/reflections on the Transcriptome assembly
This page contains information about the transcriptome assembly part of the project.

## Preprocessing
### FastQC
For the transcriptome assembly we were provided with both trimmed and untrimmed RNA-reads and were supposed to trim a forward and reverse read by using 'Trimmomatic'. But before running the software I started with taking a look at the quality of the reads by using FastQC. The program was run by first loading the "bio-info tools" module and then the module "fastqc". Following command was used to run the program:
- "fastqc -o ~/genome_analyses/analyses/01_preprocessing/fastqc_raw/ SRR6040095_scaffold_11.1.fastq.gz SRR6040095_scaffold_11.2.fastq.gz"

The result was put in the folder fastqc_raw under 01_preprocessing. The result was viewed by copying the html files to the local computer.

By viewing the FastQC report it was possible to see that the two reads were already of quite good quality, with the inter-quartile range all in the green area and only the lower whisker (90% point) for the last position in read being in the yellow area. No Illumina adapters were present. 

After running Trimmomatic FastQC was run again to check the quality of the reads again. They had improved and whiskers were only now in the green area. 

### Trimmomatic
For Trimmomatic I decided to use default values of in a paired-end mode. I found that the reads was already of such good quality i did not need to use any additional parameters. Bases below a certain threshold (3) was cut of in the beginning and end of the reads, reads below a certain length (36) were dropped. 
The command run was: 
- ' java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE -threads 2 /home/seed5004/genome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffold_11.1.fastq.gz /home/seed5004/genome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffold_11.2.fastq.gz output_forward_paired_SRR6040095_scaffold_11.1.fastq.gz output_forward_upaired_SRR6040095_scaffold_11.1.fastq.gz output_reverse_paired_SRR6040095_scaffold_11.2.fastq.gz output_reverse_unpaired_SRR6040095_scaffold_11.2.fastq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36'

The result was put in the folder trimmomatic under the folder 01_preprocessing. After running Trimmomatic the quality of the reads were checked again, see FastQC. 

### Bowtie2
Bowtie2 was run to index the reference genome provided from the genome assembly. This was done to be able to run the program TopHat, which mapps reads to a reference genome. 
For running Bowtie the modules 'Bioinformatics-tools' and 'bowtie2' was loaded. The command used to run the program was:
- bowtie2-build /home/seed5004/genome_analyses/analyses/02_genome_assembly/pilon_correction/pilon_assembly_correction_scaffold_11.fasta /home/seed5004/genome_analyses/analyses/03_transcriptome_assembly/tophat_alignment/genome_assembly_index

## Assembly
### TopHat
TopHat was run to align the RNA-reads against the reference genome. The reads trimmed using Trimmomatic and the already trimmed reads that we were provided was put in the same folder. TopHat was then run on all the 9 forward and reverse read and the indexed reference genome. The batch script for running TopHat can be found under 'batch scripts'. 
It was run using 4 cores and took 1h to run. The result was 9 .bam files. 

For being able to run Trinity to assemble the reads these .bam files were merged and then sorted using the module samtools. 
Command for merging the files:
- samtools merge merged_tophat_output.bam tophat_out_SRR6040092_scaffold_11.1/accepted_hits.bam tophat_out_SRR6040093_scaffold_11.1/accepted_hits.bam tophat_out_SRR6040094_scaffold_11.1/accepted_hits.bam tophat_out_SRR6040095_scaffold_11.1/accepted_hits.bam tophat_out_SRR6040096_scaffold_11.1/accepted_hits.bam tophat_out_SRR6040097_scaffold_11.1/accepted_hits.bam tophat_out_SRR6156066_scaffold_11.1/accepted_hits.bam tophat_out_SRR6156067_scaffold_11.1/accepted_hits.bam tophat_out_SRR6156069_scaffold_11.1/accepted_hits.bam

Command for sorting files:
- samtools sort merged_tophat_output.bam -o sorted_merged_tophat_output.bam

After this the the result was one merged and sorted .bam file that was ready to be used in Trinity. 

### Trinity
Trinity was run to assemble the RNA reads against the reference genome that were assembled in the genome assembly. Therefore Trinity was run in 'Genome guided' mode using .bam file output from TopHat. After talking to the TAs and reading in on Trinity the parameters/flags used were:
- --genome_guided_bam, using the output from TopHat
- --maxmemory 30G
- --genome_guided_max_intron 10000, this was taken from the maximum intron length of the related species cotton
- --CPU 4

The batch script for the run can be found under 'batch scripts'. The analysis took 4h and 2 minutes. 