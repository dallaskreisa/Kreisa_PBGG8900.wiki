# Subset data genome assembly 
## Without Hi-C data
Make folders for data
```
mkdir raw_data analysis results
```

Copy subset data into raw_data folder
```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Pacbio_Data/subset_SRR29286022.fastq .
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Hi-C_Data/subset*.fastq .
```

Make directory for hifiasm step
```
mkdir 01_hifiasm
mkdir 01b_hifiasm_HiC
```

Soft link dataset into working directory (analysis)
```
ln -s /scratch/dck52764/Genome_Assembly_lab/raw_data/ .
```

Run hifiasm without Hi-C data
```
#!/bin/bash

#SBATCH --job-name=hifiasm_noHiC_subset                      #Job name
#SBATCH --partition=batch                               #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                      #1 task (process) for below commands
#SBATCH --cpus-per-task=4                               #CPU core count per task, 1 CPU default
#SBATCH --mem=100G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                               #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                         #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                    #Where mail is sent
#SBATCH --mail-type=END,FAIL                            #get mail events for (BEGIN, END, FAIL, ALL)

ml hifiasm/0.25.0
hifiasm -o Hifiasm_output --hg-size 50m raw_data/Pacbio_hifi_Data/subset_SRR29286022.fastq
```

Convert .gfa file to FASTA file
```
awk '/^S/{print ">"$2;print $3}' Hifiasm_output.bp.p_ctg.gfa > Hifiasm_output.bp.p_ctg.fasta
```

Access asm stats
```
#!/bin/bash

#SBATCH --job-name=stats_noHiC_subset                      #Job name
#SBATCH --partition=batch                               #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                      #1 task (process) for below commands
#SBATCH --cpus-per-task=4                               #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                               #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                         #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                    #Where mail is sent
#SBATCH --mail-type=END,FAIL                            #get mail events for (BEGIN, END, FAIL, ALL)

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output.bp.p_ctg.fasta > Hifiasm_output.bp.p_ctg.stats.txt
```

## Repeat including Hi-C data: 
```
#!/bin/bash

#SBATCH --job-name=hifiasm_HiC_subset                      #Job name
#SBATCH --partition=batch                               #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                      #1 task (process) for below commands
#SBATCH --cpus-per-task=4                               #CPU core count per task, 1 CPU default
#SBATCH --mem=100G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                               #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                         #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                    #Where mail is sent
#SBATCH --mail-type=END,FAIL                            #get mail events for (BEGIN, END, FAIL, ALL)

ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_Hi-C --hg-size 50m \
         --h1 raw_data/Hi-C_Data/subset_SRR29288224_1.fastq \
         --h2 raw_data/Hi-C_Data/subset_SRR29288224_2.fastq \
         raw_data/Pacbio_hifi_Data/subset_SRR29286022.fastq
```
```
awk '/^S/{print ">"$2;print $3}' Hifiasm_output_Hi-C.hic.p_ctg.gfa > Hifiasm_output_Hi-C.hic.p_ctg.fasta
```
```
#!/bin/bash

#SBATCH --job-name=stats_HiC_subset                      #Job name
#SBATCH --partition=batch                               #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                      #1 task (process) for below commands
#SBATCH --cpus-per-task=4                               #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                               #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                         #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                    #Where mail is sent
#SBATCH --mail-type=END,FAIL                            #get mail events for (BEGIN, END, FAIL, ALL)

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output_Hi-C.hic.p_ctg.gfa > Hifiasm_output_Hi-C.hic.p_ctg.stats.txt
```

***
# Non-subset data
### Only with Hi-C data

Copy data
```
#!/bin/bash

#SBATCH --job-name=copy                      #Job name
#SBATCH --partition=batch                               #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                      #1 task (process) for below commands
#SBATCH --cpus-per-task=8                               #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=08:00:00                               #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                         #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                    #Where mail is sent
#SBATCH --mail-type=END,FAIL                            #get mail events for (BEGIN, END, FAIL, ALL)

cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Hi-C_Data/SRR29288224_* .
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Pacbio_Data/SRR29286022.fastq .

```

Make analysis directory for full data set
```
mkdir 01_hifiasm_full_dataset
```

Soft link dataset into new directory
```
ln -s /scratch/dck52764/Genome_Assembly_lab/raw_data/ .
```

Now run hifiasm:
```
#!/bin/bash

#SBATCH --job-name=hifiasm_HiC                      #Job name
#SBATCH --partition=batch                               #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                      #1 task (process) for below commands
#SBATCH --cpus-per-task=4                               #CPU core count per task, 1 CPU default
#SBATCH --mem=100G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                               #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                         #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                    #Where mail is sent
#SBATCH --mail-type=END,FAIL                            #get mail events for (BEGIN, END, FAIL, ALL)

ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_Hi-C --hg-size 50m \
         --h1 raw_data/Hi-C_Data/SRR29288224_1.fastq \
         --h2 raw_data/Hi-C_Data/SRR29288224_2.fastq \
         raw_data/Pacbio_hifi_Data/SRR29286022.fastq
```

Convert gfa to fasta
```
awk '/^S/{print ">"$2;print $3}' Hifiasm_output.bp.p_ctg.gfa > Hifiasm_output.bp.p_ctg.fasta
```

Get statistics for assembly:
```
#!/bin/bash

#SBATCH --job-name=stats_HiC                      #Job name
#SBATCH --partition=batch                               #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                      #1 task (process) for below commands
#SBATCH --cpus-per-task=4                               #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                               #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                         #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                    #Where mail is sent
#SBATCH --mail-type=END,FAIL                            #get mail events for (BEGIN, END, FAIL, ALL)

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output_Hi-C.hic.p_ctg.gfa > Hifiasm_output_Hi-C.hic.p_ctg.stats.txt
```