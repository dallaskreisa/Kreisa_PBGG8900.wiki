First run Jellyfish to count K-mers (19-mers)

```
#!/bin/bash

#SBATCH --job-name=jellyfish                      #Job name
#SBATCH --partition=batch                               #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                      #1 task (process) for below commands
#SBATCH --cpus-per-task=8                               #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=12:00:00                               #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                         #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                    #Where mail is sent
#SBATCH --mail-type=END,FAIL                            #get mail events for (BEGIN, END, FAIL, ALL)

cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data/ . -r

ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf
jellyfish histo reads.jf > reads.histo
```

Then upload to GenomeScope 

Results: [http://genomescope.org/analysis.php?code=pL16Enevi5rhzZeCcyw2](http://genomescope.org/analysis.php?code=pL16Enevi5rhzZeCcyw2) 

