# Information about the genome assembly 

## Running Canu
The program used for performing the genome assembly was Canu. This because the data used were PacBio reads and Canu is an assembler designed for long-read sequences. By default, Canu corrects, trims and assemble the reads. Therefore I did not perform any pre-processing of the PacBio reads before running Canu. 

After reading about Canu I decided to perform the assembly using default parameters. The default values does also vary in Canu depending on genome size and input data type. If that would not give a good result, I would try to run the program with adjusted parameters after discussing with the TAs. 

The required parameter "genomeSize" was set to 24m after finding information about the genome size of scaffold 11 on NCBI searching for durian WGS. Another parameter set was "-pacbio-raw" since I used PacBio that had no processing done to them. 

The program was run using 4 cores and took 12h,14min.  

## BWA alignment

After the assembly the program BWA was used to align the Illumina reads. 
Command for creating index file in BWA:
bwa index -a bwtsw /home/seed5004/genome_analyses/analyses/02_genome_assembly/pacbio_assembly_20190411_scaffold_11.contigs.fasta bwa_indexfile_20190412_scaffold_11

For running the BWA a batch script was produced. It can be found under "batch scripts" in GitHub.

## Pilon
Command for .sam to .bam:
samtools view -S -b bwa_alignment.sam > bwa_alignment.bam



