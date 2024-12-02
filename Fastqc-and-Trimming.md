Welcome to the EPP622-Final-Project wiki!

I am starting out with a bunch of fastq.gz files full of sequence data for these Herefords. I am running this all on ISAAC-NG. All of the raw sequence files are in /lustre/isaac/proj/UTK0204/evanberk, copied from /lustre/isaac/proj/UTK0204/SequencingData.

All of the analyses were run in the directory with my name on it.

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

I started out by unzipping all of the fastq files and then ran fastqc to check the sequence quality for all of them in one script. This took so long. I should've added more resources!! Or maybe multiqc, but this is what I did.

Now copying those files to the local computer for viewing.

    scp evanberk@login.isaac.utk.edu:/lustre/isaac/proj/UTK0204/evanberk/\*html .

Made a directory for skewer and linked fastq files

    ln -s /lustre/isaac/proj/UTK0204/evanberk/*.fastq .

These reads were very clean and there were minimal Nextera sequencing adapters left on them. I used Skewer for trimming. Skewer isn't on ISAAC so I had to run it through a Singularity Container within my sbatch scripts. Here is an example of one of my scripts.


    #!/bin/bash
    #SBATCH -J skewertrimming
    #SBATCH --nodes=1
    #SBATCH --ntasks=1
    #SBATCH --cpus-per-task=1
    #SBATCH -A ISAAC-UTK0204
    #SBATCH -p short
    #SBATCH -q short
    #SBATCH -t 02:10:00


    function skewer() {
    singularity exec https://depot.galaxyproject.org/singularity/skewer%3A0.2.2--hc9558a2_3 skewer "${@}"
    }

    base="<Beever_JSpyder_JS76_S16_L001>"
    skewer \
      -t 2 \
        -l 95 \
         -x CTGTCTCTTATACACATCT \
        -y AGATGTGTATAAGAGACAG \
        -m pe \
        -Q 30 \
        -o "${base}" \
    "${base}"_R1_001.fastq \
    "${base}"_R2_001.fastq

Because I had to learn how to run singularity and change the settings of skewer for paired end reads, I ran all of my samples separately instead of a for loop. But I made it easy by defining a base variable so I would only have to change one thing for each sample.

I then re-ran fastqc on all of the samples using the scripts from the beginning to determine if read quality improved.

Copied fastqc files to personal computer.

    scp evanberk@login.isaac.utk.edu:/lustre/isaac/proj/UTK0204/evanberk/2_skewer/\*html .

All of these looked pretty good and the adapters were completely gone, so I left these settings for trimming. I might go back and change my trimming settings once I do variant calling, depending on how many variants I get.



