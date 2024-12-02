Make a new directory to run GATK

    mkdir 4_gatk

Link the reference genome from the previous finals

    ln -s /lustre/isaac/proj/UTK0204/evanberk/3_bwa/GCF_002263795.3_ARS-UCD2.0_genomic.fna

Before running GATK, I had to add read groups to the samples separately.

    #!/bin/bash
    #SBATCH -J FHVHgatk
    #SBATCH --nodes=1
    #SBATCH --cpus-per-task=1
    #SBATCH --mem 4GB
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p campus
    #SBATCH -q campus
    #SBATCH -t 09:55:00


    module load gatk/4.2.2.0 Python/3.9.10-gcc

    gatk \
    AddOrReplaceReadGroups \
        --INPUT Beever_JSpyder_FHVH_S17_L001_sorted.bam \
        --OUTPUT Beever_JSpyder_FHVH_S17_L001_sorted.RG.bam \
        --RGSM Beever_JSpyder_FHVH_S17_L001 \
        --RGLB Beever_JSpyder_FHVH_S17_L001 \
        --RGPL ILLUMINA \
        --RGPU Beever_JSpyder_FHVH_S17_L001

Then I had to make a samtools index with those new read groups

    #!/bin/bash
    #SBATCH -J FHVH_samtools
    #SBATCH --nodes=1
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=1
    #Sbatch --mem 4GB
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p short
    #SBATCH -q short
    #SBATCH -t 02:10:00

    module load samtools/1.16.1-gcc
    samtools index Beever_JSpyder_FHVH_S17_L001_sorted.RG.bam
