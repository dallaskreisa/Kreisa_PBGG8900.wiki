load the modules needed
`ml BWA/0.7.18-GCCcore-13.3.0`
`ml SAMtools/1.21-GCC-13.3.0`

# mapping alignment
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

copy subset bam files from instructor data
`cp /work/pbgg8900/instructor_data/mapped_SRR7774156_sorted.bam .`

percentage of reads that mapped
```
samtools flagstat mapped_SRR7774156_sorted.bam > mapped_SRR7774156_sorted.stats
```

Add readgroups
` head -n1 ../04_mapping/trimmed_R1.fastq | cut -f 1 -d ' ' `
@SRR7774218.3

Since using subset data, use the following script: 
```
#!/bin/bash

#SBATCH --job-name=add_readgroups                      #Job name
#SBATCH --partition=batch                              #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                     #1 task (process) for below commands
#SBATCH --cpus-per-task=4                              #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                                #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                        #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                   #Where mail is sent
#SBATCH --mail-type=END,FAIL                           #get mail events for (BEGIN, END, FAIL, ALL)

module purge
ml picard/3.3.0-Java-17
java -jar $EBROOTPICARD/picard.jar\
        AddOrReplaceReadGroups\
        I=mapped_SRR7774156_sorted.bam\
        O=Final_SRR7774156_sorted_read_groups.bam\
        RGSM=SRR7774156\
        RGLB=SRR7774156\
        RGPL=illumina\
        RGPU=@SRR7774156.1
```

index the output 
```
samtools index Final_SRR7774156_sorted_read_groups.bam
```

Now mark and remove duplicates
```
#!/bin/bash

#SBATCH --job-name=rm_duplicates                      #Job name
#SBATCH --partition=batch                              #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                     #1 task (process) for below commands
#SBATCH --cpus-per-task=4                              #CPU core count per task, 1 CPU default
#SBATCH --mem=32G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                                #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                        #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                   #Where mail is sent
#SBATCH --mail-type=END,FAIL                           #get mail events for (BEGIN, END, FAIL, ALL)

ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk MarkDuplicatesSpark\
        -I Final_SRR7774156_sorted_read_groups.bam\
        -M Final_SRR7774156_metrics_dup.txt\
        -O Final_SRR7774156_sorted_dup_reads.bam

module purge
ml SAMtools/1.21-GCC-13.3.0
# Index your bam file
samtools index Final_SRR7774156_sorted_dup_reads.bam
```

# Align matricies and variant calling


