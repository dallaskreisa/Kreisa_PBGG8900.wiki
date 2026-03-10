## Scaffolding using primary assembly
Copy results from hifiasm to results folder

`cp *.fasta /scratch/dck52764?Genome_Assembly/results/01_hifiasm_results/`

`cp *.txt /scratch/dck52764?Genome_Assembly/results/01_hifiasm_results/`

```
Make new directories in analysis folder
mkdir 02_Jucier
cd 02_Jucier/
mkdir Primary
cd Primary
mkdir restriction_sites
mkdir references
mkdir fastq
```

copy results fasta file from results to the references

`cd references`

`cp /scratch/dck52764/Genome_Assembly_lab/results/01_hifiasm_results/*.fasta .`

index the reference file
```
ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output.bp.p_ctg.fasta
```

check if python is loaded 
`which python`

Find the path for where Jucier is loaded
ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9
```
python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.bp.p_ctg ../references/Hifiasm_output.bp.p_ctg.fasta
```

Extract the chromosome sizes 
```
awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.p_ctg_DpnII.txt > Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes
```
Back to primary directory `cd ..`

Move to fastq folder `cd fastq`

copy Hi-C data here 
```
cp /scratch/dck52764/Genome_Assembly_lab/raw_data/Hi-C_Data/subset_SRR29288224_* .
```

Back to Primary directory `cd ..`

In bash script `run_jucier.sh`
```
ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9

juicer.sh \
        -g Hifiasm_output.bp.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output.bp.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.txt
```

Must rename fastq files with R1 and R2

`mv subset_SRR29288224_1.fastq subset_SRR29288224_R1.fastq`

`mv subset_SRR29288224_2.fastq subset_SRR29288224_R2.fastq`

Resubmit batch job. Creates folders "aligned" (with the results) and "splits"

`inter.hic` and `merged_no_dups.txt` will be used in Juicebox. Move to local computer and view with [Juicebox](https://aidenlab.org/juicebox/)

## Homework: Scaffolding using hap1 and hap2
Create new directory, and set up other directories
```
mkdir /scratch/dck52764/Genome_Assembly_lab/analysis/02_Jucier/Haplotype
cd Haplotype/
mkdir references restriction_sites fastq
```

Copy fasta files from results into references folder
