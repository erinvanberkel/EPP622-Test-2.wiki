BWA


Linking trimmed samples to bwa folder

    ln -s ../2_skewer/SRR6922236_1-trimmed-trimmed.fastq

    spack load bwa
    spack load samtools@1.9%gcc@8.4.1

    bwa mem -t 3 \
    solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \
    SRR6922236_1_trimmed-trimmed.fastq \
    | samtools sort -@ 3 -m 4G \
    -o SRR6922236_1_sorted.bam
     

    samtools flagstat SRR6922236_1_sorted.bam > SRR6922236_1_sorted.bam.stats

