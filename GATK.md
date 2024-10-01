Making a new directory for GATK

    mkdir 4_gatk

Linking the RG BAM and the bam index from the last page

    ln -s $(readlink -e ../3_bwa/*_sorted.RG.*) ./

Haplotype Caller

    /pickett_shared/software/gatk-4.2.6.1/gatk \
	--java-options "-Xmx4G" \
	HaplotypeCaller \
	-R solenopsis_invicta_genome.fa.gz \
	-I SRR6922236_1_sorted.RG.bam \
	-O SRR6922236_1_NC_052664.1.vcf \
	-bamout SRR6922236_1_sorted_NC_052664.1.RG.realigned.bam \
	-L NC_052664.1

Count the number of snps and indels

    bcftools view -v snps SRR6922141_1_NC_052664.1.vcf | grep -v "^#" | wc -l
    bcftools view -v indels SRR6922141_1_NC_052664.1.vcf | grep -v "^#" | wc -l
