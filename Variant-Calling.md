Make a new directory to run GATK

    mkdir 4_gatk

Link the reference genome from the previous finals

    ln -s /lustre/isaac/proj/UTK0204/evanberk/3_bwa/GCF_002263795.3_ARS-UCD2.0_genomic.fna

Before running GATK, I had to add read groups to the samples separately.

    gatk
    AddOrReplaceReadGroups \
	--INPUT Beever_JSpyder_FHVH_S17_L001_sorted.bam \
	--OUTPUT Beever_JSpyder_FHVH_S17_L001_sorted.RG.bam \
	--RGSM Beever_JSpyder_FHVH_S17_L001 \
	--RGLB Beever_JSpyder_FHVH_S17_L001 \
	--RGPL ILLUMINA \
	--RGPU Beever_JSpyder_FHVH_S17_L001
