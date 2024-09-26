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

