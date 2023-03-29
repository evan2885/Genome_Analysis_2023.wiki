# Project Aim
The aim of this project is to re-analyze the data from the paper "The draft genome of tropical fruit durian (_Durio zibethinus_)". To do this, I will describe a draft whole-genome assembly of the _Durio zibethinus_ Musang King cultivar using PacBio reads corrected with Illumina reads, and use transcriptomics to analyse differential expressions of different plant organs from two other _D. zibethinus_ cultivars. 

The DNA used for the genomic analysis was sampled from the Musang King cultivar. The RNA used for the transcriptomic analysis was sampled from fruit arils, stems, roots, and leaves from the different _Durio zibethinus_ cultivars Musang King, Monthong, and Puang Manee.

# Software and Analyses
The software Trimmomatic will be used for trimming the reads before the assembly. The genome assembly will then be done by the software Canu using PacBio reads. Canu will also bes used for quality control of the PacBio reads, while FastQC will be used for quality control of the Illumina reads. Errors in the assembly will then be corrected using Illumina reads and the software Pilon. Mapping will be done by the software BWA. Assembly quality assessment will done using Quast.

To make the transcriptome assembly, the software Trinity will be used.


Paper IV - Tean Teh et al. 2017
Basic analyses:
● Reads preprocessing: trimming + quality check (before and after)
● Genome assembly of PacBio reads.
● Correct the assembly with Illumina reads.
● Assembly quality assessment.
● Structural and functional annotation.
● Differential expression analyses.

Ser ut som att man ska köra Canu, Pilon, och/eller (?) RepeatMasker för DNA assembly, Trinity för RNA assembly, Quast för Assembly evaluation, BRAKER för Annotation, BWA och/eller (?) STAR för Aligner


Extra analyses:
● Assembly with different parameters.
● Assembly evaluation with more than one method.
● Deeper analyses of differential expression analyses: e.g. different comparisons.
● Transcriptome assembly.

# Time Frame

| Date | Step |
| ------------- |:-------------:|
| 29/3      | Project Planning |
| 13/4 | Genome Assembly     |
| 14/4 | Compulsatory computer lab    |
| 25/4 | Annotation     |
| 2/5 | Compulsatory computer lab    |
| 10/5 | RNA mapping     |
| 17/5 | Hand in presentation and GitHub respository      |



# Data Management Plan