# Information/reflections on the Genome assembly 
This page contains information about the genome assembly part of the project.

## Canu
The program used for performing the genome assembly was Canu. This because the data used were PacBio reads and Canu is an assembler designed for long-read sequences. By default, Canu corrects, trims and assemble the reads. Therefore I did not perform any pre-processing of the PacBio reads before running Canu. 

After reading about Canu I decided to perform the assembly using default parameters. The default values does also vary in Canu depending on genome size and input data type. If that would not give a good result, I would try to run the program with adjusted parameters after discussing with the TAs. 

The required parameter "genomeSize" was set to 24m after finding information about the genome size of scaffold 11 on NCBI searching for durian WGS. Another parameter set was "-pacbio-raw" since I used PacBio reads that had no processing done to them. 

The program was run using 4 cores and took 12h and 14min.  

## BWA alignment

After the assembly the program BWA was used to align the Illumina reads with the PacBio assembly.
Command for creating index file in BWA:
- bwa index -a bwtsw /home/seed5004/genome_analyses/analyses/02_genome_assembly/pacbio_assembly_20190411_scaffold_11.contigs.fasta bwa_indexfile_20190412_scaffold_11

For running the BWA a batch script was produced. The program was run with default parameters in mem, using the Illumina reads. The script can be found under "batch scripts" in GitHub. The output file from BWA was in the file format .sam. 

The program was run using 2 cores and took 50min. 

## Pilon
The program Pilon was used for correction of the assembly. For this, the .sam file from the BWA output had to be converted to .bam. This was done by loading the module samtools and running following command. 
Command for .sam to .bam:
- samtools view -S -b bwa_alignment.sam > bwa_alignment.bam

After this, the alignments were sorted and indexed using the module samtools and following commands.
Command for sorting:
- samtools sort bwa_alignment.bam -o bwa_alignment.sorted.bam

Command for indexing:
- samtools index bwa_alignment.sorted.bam

After this the file was ready to be used in Pilon. The Pilon program was run using parameters --diploid and threads --4. The batch script for the run can be found under "batch_scripts" in GitHub. 

The program was run using 4 cores and took 29min. 






