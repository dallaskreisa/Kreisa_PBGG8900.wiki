Start with the headers of the bash script: 


```
#!/bin/bash

#SBATCH --job-name=Zebrafish_blast                      #Job name
#SBATCH --partition=batch                               #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                      #1 task (process) for below commands
#SBATCH --cpus-per-task=4                               #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                               #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                         #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                    #Where mail is sent
#SBATCH --mail-type=END,FAIL                            #get mail events for (BEGIN, END, FAIL, ALL)

```

Load in the modules needed (in this assignment, BLAST+ and DIAMOND)

```
ml BLAST+/2.16.0-gompi-2024a
ml DIAMOND/2.1.15-GCC-13.3.0
```

Download the zebrafish protein sequences to use as the database and create the database

```
# download Zebrafish  protein sequences
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
gunzip zebrafish.1.protein.faa.gz

# make BLAST directory
makeblastdb -in zebrafish.1.protein.faa -dbtype prot -parse_seqids -out zebrafish_db
```

Get the peptide sequence from the class folder and compare it to the zebrafish database

```
# get protein sequences from class data
cp /work/pbgg8900/instructor_data/mgProteome.fasta .

blastp -num_threads 4 -query mgProteome.fasta -out blast.zebrafish.out -db zebrafish_db
```

**There were 84 sequences that gave significant alignments. 73 of these had E values less than 1. However, the best aligned sequence, _NP_997830.1 DnaJ subfamily A member 2-like [Danio rerio]_,  only aligned 49% (29/59 amino acids).**


Make the same comparison but with the program DIAMOND:
```
# use program Diamond instead
# create diamond-formatted database file 
diamond makedb --in zebrafish.1.protein.faa -d zebrafish_diamond_db

# run diamond search
diamond blastp -p 4 -d zebrafish_diamond_db -q mgProteome.fasta -o diamond.zebrafish.matches.tsv
```

**DIAMOND gave 699 significant alignments. This program did not give the descriptive name of the peptide sequence aligned, just the coded name. It also did not seem to sort the alignments from most to least significant, and the tsv output file is lacking in headers to make interpretation easier.**

Copy the output files to the work directory
