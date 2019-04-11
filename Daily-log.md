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





