Run Fastqc for short read data

```
#!/bin/bash

#SBATCH --job-name=fastqc                              #Job name
#SBATCH --partition=batch                              #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                     #1 task (process) for below commands
#SBATCH --cpus-per-task=4                              #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                                #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                        #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                   #Where mail is sent
#SBATCH --mail-type=END,FAIL                           #get mail events for (BEGIN, END, FAIL, ALL)

ml FastQC/0.12.1-Java-11

fastqc -o results *.fastq
```

Run multiqc in the results folder to combine several reads into one analysis

`ml MultiQC/1.28-foss-2024a`

`multiqc .`

Run LongQC for long read data
```
#!/bin/bash

#SBATCH --job-name=LongQC                      #Job name
#SBATCH --partition=batch                               #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                      #1 task (process) for below commands
#SBATCH --cpus-per-task=4                               #CPU core count per task, 1 CPU default
#SBATCH --mem=40G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                               #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                         #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                    #Where mail is sent
#SBATCH --mail-type=END,FAIL                            #get mail events for (BEGIN, END, FAIL, ALL)

singularity exec /apps/singularity-images/longqc_1.2.1.sif longQC.py sampleqc -x pb-sequel -o longqc_output subset_SRR29286022.fastq
```
