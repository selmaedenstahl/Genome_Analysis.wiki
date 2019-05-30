# Information/reflection on Annotation
This page contains information about the annotation part of the project.

## Maker
Maker was run to annotate the genome using the genome assembly and the transcriptome assembly. The guide/pipeline used to run maker can be found here: https://reslp.github.io/blog/My-MAKER-Pipeline/. 

**Step 1.**
The first step of the pipeline was to use the assembled RNAseq for first preliminary predictions. Control files were created in the directory '04_annotation' under 'maker_annotation' using the following command:
- maker -CTL

This created 4 different files telling maker how to run. I edited the file 'maker_opts.ctl' in nano. By putting the path to the genome assembly file, path to the transcriptome assembly and set the flags to enable gene prediction solely on RNA. 

After this a batch script was written to run maker in the same directory as the control files. The script can be found under 'batch scripts'.  

**Step 2.**
The second step was performed in the same way as in the guide mentioned in step 1. In the second step the output from the first Maker run was extracted. The extracted files 'genome.ann' and 'genome.dna' were investigated. 1005 genes had been identified. Talking to the TA this amount of genes seemed to be a lot. In the article the number of genes were about 50. A Snap Hmm file was created, going to be used for training snap.

**Step 3.**
The path to the created .hmm-file was put in the controle file 'maker_opts.ctl' in the line 'snaphmm='. After this maker was run a second time in the directory of the controle files and the first maker output. 

**Step 3.**



 