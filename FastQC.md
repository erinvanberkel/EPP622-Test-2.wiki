Welcome to the EPP622-Test-2 wiki!

FASTQC

Making a directory for analysis

    `mkdir evanberk`
    `cd evanberk`
    `mkdir 1_fastqc`
    `cd1_fastqc`

Linking datasets

    `ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/SRR6922236_1.fastq`

Loading and running fastqc

    `spack load fastqc`
    `fastqc SRR6922236_1`

I used secure copy to view the fastqc output on my computer since you can't view it on Sphinx.

    `scp evanberk@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/evanberk/1_fastqc/\*html .`
![image](https://github.com/user-attachments/assets/e6b07a87-ba13-4f5d-bec0-a5a422654159)

Trimming with Skewer

First, I made a new directory called 2_skewer

    mkdir 2_skewer
    cd 2_skewer

Then I symbolically linked the files to this folder

    ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/SRR6922236_1.fastq

Running skewer

    /sphinx_local/software/skewer/skewer \
         -t 2 \
         -l 95 \
         -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
         -Q 30 SRR6922236_1 \
         -o SRR6922236_1-trimmed.fastq







