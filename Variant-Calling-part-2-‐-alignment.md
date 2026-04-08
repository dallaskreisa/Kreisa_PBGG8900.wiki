load the modules needed
`ml BWA/0.7.18-GCCcore-13.3.0`
`ml SAMtools/1.21-GCC-13.3.0`

make directory `04_mapping`

Need to index the reference genome - downloaded from phytozome

`bwa index Tcacao_523_v2.Chrom.0.fa`

now the alignment 
```
#!/bin/bash

#SBATCH --job-name=bwa_align                           #Job name
#SBATCH --partition=batch                              #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                     #1 task (process) for below commands
#SBATCH --cpus-per-task=4                              #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                                #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                        #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                   #Where mail is sent
#SBATCH --mail-type=END,FAIL                           #get mail events for (BEGIN, END, FAIL, ALL)

ml BWA/0.7.18-GCCcore-13.3.0
ml SAMtools/1.21-GCC-13.3.0

bwa mem Tcacao_523_v2.Chrom.0.fa\
        trimmed_R1.fastq trimmed_R2.fastq | samtools view\
         -bSh -o SRR7774218_sorted.bam
```

# time for variant calling
make new directory `05_GATK`

copy bam files
`cp /work/pbgg8900/instructor_data/mapped_SRR7774156_sorted.bam .`

percentage of reads that mapped
```
samtools flagstat mapped_SRR7774156_sorted.bam > mapped_SRR7774156_sorted.stats
```

