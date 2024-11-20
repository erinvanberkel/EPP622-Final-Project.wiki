Welcome to the EPP622-Final-Project wiki!

I am starting out with a bunch of fastqc.gz files full of sequence data for these Herefords. I am running this all on ISAAC-NG. All of the raw sequence files are in /lustre/isaac/proj/UTK0204/evanberk

    #!/bin/bash
    #SBATCH -J samplefastqc
    #SBATCH --nodes=1
    #SBATCH --cpus-per-task=3
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p short
    #SBATCH -q short
    #SBATCH -t 01:15:00

    module load fastqc

    gunzip Beever_JSpyder_*.fastq.gz
    fastqc --threads 3 Beever_JSpyder_*.fastq

I started out by unzipping all of the fastq files and then ran fastqc to check the sequence quality for all of them. This took so long. I should've added more resources!! Or maybe multiqc, but this is what I did.

Now copying those files to the local computer for viewing.

    scp evanberk@login.isaac.utk.edu:/lustre/isaac/proj/UTK0204/evanberk/\*html .

Made a directory for skewer and linked fastq files

    ln -s /lustre/isaac/proj/UTK0204/evanberk/*.fastq .

