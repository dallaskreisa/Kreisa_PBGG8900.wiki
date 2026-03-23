`mkdir 03_3D-DNA`
`cd 03_3D-DNA`

```
ln -s /scratch/dck52764/Genome_Assembly_lab/analysis/02_Jucier/Primary/aligned/merged_nodups.txt .
ln -s /scratch/dck52764/Genome_Assembly_lab/analysis/02_Jucier/Primary/references/*fasta .
```

```
interact
ml 3D-DNA/201008-foss-2023a-Python-2.7.18
run-asm-pipeline.sh Hifiasm_output.bp.p_ctg.fasta merged_nodups.txt
```

Download Final .hic and .assembly files for Juicebox

[Juicebox documentation](https://github.com/aidenlab/Juicebox)

[Juicebox tutortial](https://www.youtube.com/watch?v=Nj7RhQZHM18)

Is a looping process, correcting and order, checking in 3D-DNA, then correcting again. 


mkdir 04_BUSCO
cd 04_BUSCO
ln -s /scratch/dck52764/Genome_Assembly_lab/results/01_hifiasm_results/Hifiasm_output.bp.p_ctg.fasta .
nano run_BUSCO.sh

```
#!/bin/bash
#SBATCH --job-name=Busco
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Busco.%j.out
#SBATCH --error=Busco.%j.err

ml BUSCO/5.8.3-foss-2023a

busco -i Hifiasm_output.bp.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results
```



mkdir 05_syri
cd 05_syri
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Syri/*.fa .
nano genome.txt

```
hap1_subset_9.fa        Hap1_Chr09
hap2_subset_9.fa        Hap2_Chr09
```
```
#!/bin/bash
#SBATCH --job-name=syri
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --cpus-per-task=8
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=syri.%j.out
#SBATCH --error=syri.%j.err


ml purge
ml minimap2/2.29-GCCcore-13.3.0
ml SAMtools/1.21-GCC-13.3.0
minimap2 --eqx -ax asm5 hap1_subset_9.fa hap2_subset_9.fa > hap1-vs-hap2.sam
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
rm hap1-vs-hap2.sam
ml purge
ml SyRI/1.7.1-foss-2023a
syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
ml purge
ml plotsr/1.1.0
plotsr --sr syri.out --genomes genome.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300
```


