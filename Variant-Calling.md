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
        --INPUT <Beever_JSpyder_FHVH_S17_L001>_sorted.bam \
        --OUTPUT <Beever_JSpyder_FHVH_S17_L001>_sorted.RG.bam \
        --RGSM <Beever_JSpyder_FHVH_S17_L001> \
        --RGLB <Beever_JSpyder_FHVH_S17_L001> \
        --RGPL ILLUMINA \
        --RGPU <Beever_JSpyder_FHVH_S17_L001>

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
    samtools index <Beever_JSpyder_FHVH_S17_L001>_sorted.RG.bam

Next I had to make a samtools index and a sequence dictionary
    
    #!/bin/bash
    #SBATCH -J seqdict
    #SBATCH --nodes=1
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=1
    #SBATCH --mem 4GB
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p short
    #SBATCH -q short
    #SBATCH -t 02:10:00


    module load samtools/1.16.1-gcc
    module load gatk/4.2.2.0 Python/3.9.10-gcc


    samtools faidx /lustre/isaac/proj/UTK0204/evanberk/4_gatk/GCF_002263795.3_ARS-UC$

    gatk CreateSequenceDictionary \
            -R /lustre/isaac/proj/UTK0204/evanberk/4_gatk/GCF_002263795.3_ARS-UCD2.0$

Using GATK haplotype Caller. I only used the first chromosome of the reference genome because all of the known mutations are in the same location.

    #!/bin/bash
    #SBATCH -J FHVH_vcf
    #SBATCH --nodes=1
    #SBATCH --cpus-per-task=4
    #SBATCH --mem 16GB
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p campus
    #SBATCH -q campus
    #SBATCH -t 09:55:00

    module load gatk/4.2.2.0 Python/3.9.10-gcc
    gatk \
        --java-options "-Xmx4G" \
        HaplotypeCaller \
        -R GCF_002263795.3_ARS-UCD2.0_genomic.fna  \
        -I <Beever_JSpyder_FHVH_S17_L001>_sorted.RG.bam \
        -O <Beever_JSpyder_FHVH_S17_L001>_NC_037328.1.vcf \
        -bamout <Beever_JSpyder_FHVH_S17_L001>_NC_037328.1.RG.realigned.bam \
        -L NC_037328.1

To make sure that GATK ran correctly, I ran bcftools stats on all of the vcf files. The number of mismatches seems small because I only ran one lane of each sample, so the read depth is artificially small.

    #!/bin/bash
    #SBATCH -FHVH_vcfstats
    #SBATCH --nodes=1
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=1
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p short
    #SBATCH -q short
    #SBATCH -t 02:10:00

    module load bcftools/1.16-gcc
    bcftools stats <Beever_JSpyder_FHVH_S17_L001>_NC_037328.1.vcf  > <Beever_JSpyder_FHVH_S17_L001>_NC_037328.1_vcf_stats.txt


To visualize a couple variants and compare them to what you see in IGV:

    grep -v '^##' Beever_JSpyder_J11_S12_L001_NC_037328.1.vcf | head -n 3

Mark duplicates

    #!/bin/bash
    #SBATCH -J A1_RG
    #SBATCH --nodes=1
    #SBATCH --cpus-per-task=4
    #SBATCH --mem 8GB
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p campus
    #SBATCH -q campus
    #SBATCH -t 09:55:00

    module load gatk/4.2.2.0 Python/3.9.10-gcc
    gatk MarkDuplicates \
    --INPUT A1_L001_filt.bam_sorted.RG.bam \
    --METRICS_FILE A1_L001_MarkDuplicates-metrics.txt \
    --OUTPUT A1_L001_markdups.bam \
    --OPTICAL_DUPLICATE_PIXEL_DISTANCE 2500


```
#!/bin/bash
#SBATCH -J bwa_array
#SBATCH --nodes=1
#SBATCH --cpus-per-task=32
#SBATCH --mem 64gb
#SBATCH -A ISAAC-UTK0204
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 24:00:00
#SBATCH --array=0-6

module load bwa
module load samtools/1.16.1-gcc



# get sample names as array from file
readarray -t sample_names < sample_names.txt

# get the sample name we want to work with given the slurm array task id value that is launched
sample_name="${sample_names[${SLURM_ARRAY_TASK_ID:-0}]}"

echo "${sample_name}"

# construct paths to fastq files for the sample name we're working with
fastq1="${sample_name}_L002_t_1P.fastq.gz"
fastq2="${sample_name}_L002_t_2P.fastq.gz"

# check that the fastq files exist
ls "${fastq1}"
ls "${fastq2}"


# run bwa-mem for each pair of reads
bwa mem -t 3 \
        GCF_002263795.3_ARS-UCD2.0_genomic.fna  \
        "${fastq1}" \
        "${fastq2}"  \
        | samtools sort -@ 3 -m 4G \
        -o  "${sample_name}_sorted.bam"
```
