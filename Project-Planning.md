# Project Aim
The aim of this project is to re-analyze the data from the paper "The draft genome of tropical fruit durian (_Durio zibethinus_)". To do this, I will describe a draft whole-genome assembly of the _Durio zibethinus_ Musang King cultivar using PacBio reads corrected with Illumina reads, and use transcriptomics to analyse differential expressions of different plant organs from two other _D. zibethinus_ cultivars. 

The DNA used for the genomic analysis was sampled from the Musang King cultivar. The RNA used for the transcriptomic analysis was sampled from fruit arils, stems, roots, and leaves from the different _Durio zibethinus_ cultivars Musang King, Monthong, and Puang Manee.

# Software and Analyses
The software Trimmomatic will be used for trimming the reads before the assembly. The genome assembly will then be done by the software Canu using PacBio reads. Canu will also be used for quality control of the PacBio reads, while FastQC will be used for quality control of the Illumina reads. Errors in the assembly will then be mapped using Illumina reads and the software BWA. Pilon will tehn be used to correct the assembly. Assembly quality assessment will done using Quast. Afterwards, RepearMasker will be used to mask repeats in the assembly. The assembly will then be mapped using STAR. EggNOGmapper will be used for functional annotation and BRAKER will be used for structural annotation. HTseq and DEseq2 will be used for differential analysis. 

![workflow image](https://github.com/evan2885/Genome_Analysis_2023/blob/main/GA.drawio%20final.png)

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
Metadata will be stored in a spreadsheet in Google docs. Code and data will be stored in separate from each other, and code will be kept in a repository with version control on GitHub. Files will have informative names in order to easily identify them, with a number in the beginning to show when in the workflow the analysis happened, and also the name of the program that was used. Data files will be stored compressed due to limited resources. 