# Information/reflection on Annotation
This page contains information about the annotation part of the project.

## Maker
Maker was run to annotate the genome using the genome assembly and the transcriptome assembly. The guide/pipeline used to run maker can be found here: https://reslp.github.io/blog/My-MAKER-Pipeline/. 

**Step 1.**
The first step of the pipeline was to use the assembled RNAseq for first preliminary predictions. Control files were created in the directory '04_annotation' under 'maker_annotation' using the following command:
- maker -CTL

This created 4 different files telling maker how to run. I edited the file 'maker_opts.ctl' in nano. By putting the path to the genome assembly file, path to the transcriptome assembly and set the flags to enable gene prediction solely on RNA. 

After this a batch script was written to run maker in the same directory as the control files. The script can be found under 'batch scripts'.  