BWA

Download the bovine reference genome

    wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/002/263/795/GCF_002263795.3_ARS-UCD2.0/GCF_002263795.3_ARS-UCD2.0_genomic.fna.gz

Unzip and index the reference genome with bwa

    #!/bin/bash
    #SBATCH -J refgenome
    #SBATCH --nodes=1
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=8
    #SBATCH --mem=32G
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p short
    #SBATCH -q short
    SBATCH -t 02:55:00


    module load bwa

    gunzip GCF_002263795.3_ARS-UCD2.0_genomic.fna.gz

    bwa index GCF_002263795.3_ARS-UCD2.0_genomic.fna

Now link the trimmed files from what I just ran on skewer to this new directory where I will run BWA.

    ln -s ../2_skewer/<Beever_JSpyder_*trimmed-pair*fastq> .

BWA read mapping to the bovine reference genome. I did one at a time since the loops were giving me trouble. But it still gives me plenty of information because I feel like about half of these are not mutations and are just a result of poor breeding records.
Some of these took less than an hour and others took a whole day, depending on how much data was stored from each lane.

    #!/bin/bash
    #SBATCH -J bwa_sugar
    #SBATCH --nodes=1
    #SBATCH --cpus-per-task=16
    #SBATCH --mem 32gb
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p campus
    #SBATCH -q campus
    #SBATCH -t 02:55:00


    module load bwa
    module load samtools/1.16.1-gcc

    bwa mem -t 3 \
    GCF_002263795.3_ARS-UCD2.0_genomic.fna \
    <Beever_JSpyder_Sugar_Beever240927_S1_L001_R1_001.fastq> \
    <Beever_JSpyder_Sugar_Beever240927_S1_L001_R2_001.fastq> \
    | samtools sort -@ 3 -m 4G \
    -o <Beever_JSpyder_Sugar_Beever240927_S1_L001>_sorted.bam

Running samtools flagstat on the bam files to see how successful mapping was.

    #!/bin/bash
    #SBATCH -J bwa_loop
    #SBATCH --nodes=1
    #SBATCH --cpus-per-task=1
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p short
    #SBATCH -q short
    #SBATCH -t 02:55:00


    module load samtools/1.16.1-gcc
    samtools flagstat <Beever_JSpyder_J11_S12_L001>_sorted.bam   
    > <Beever_JSpyder_J11_S12_L001>_sorted.bam.stats

I just ran this to make sure that reads were mapped and that I didn't actually link any empty files. The numbers of reads mapped were fairly high for each sample and I could trust that the mapping worked well.


