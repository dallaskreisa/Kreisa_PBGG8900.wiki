### Extract SNPS and Indels from raw variant file and initial filtering
`run_filtervc.sh`
```

#!/bin/bash

#SBATCH --job-name=variant_filtering                   #Job name
#SBATCH --partition=batch                              #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                     #1 task (process) for below commands
#SBATCH --cpus-per-task=1                              #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                                #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                        #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                   #Where mail is sent
#SBATCH --mail-type=END,FAIL                           #get mail events for (BEGIN, END, FAIL, ALL)

ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk SelectVariants \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_Variant_raw.vcf \
        -select-type SNP \
        -O Final_SRR7774156_SNP_raw.vcf

gatk SelectVariants \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_Variant_raw.vcf \
        -select-type INDEL \
        -O Final_SRR7774156_INDEL_raw.vcf

gatk VariantFiltration \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_SNP_raw.vcf \
        -O Final_SRR7774156_SNP_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0"

gatk VariantFiltration \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_INDEL_raw.vcf \
        -O Final_SRR7774156_INDEL_filtered.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 200.0" \
        -filter-name "SOR_filter" -filter "SOR > 10.0"

```

### Remove filtered variants from file and recalibrate base quality with remaining variants
`run_baserecal.sh`
```
#!/bin/bash
#SBATCH --job-name=base_recalibration                  #Job name
#SBATCH --partition=batch                              #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                     #1 task (process) for below commands
#SBATCH --cpus-per-task=1                              #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                                #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                        #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                   #Where mail is sent
#SBATCH --mail-type=END,FAIL                           #get mail events for (BEGIN, END, FAIL, ALL)

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk SelectVariants \
        --exclude-filtered \
        -V Final_SRR7774156_SNP_filtered.vcf \
        -O Final_SRR7774156_BR_SNP_filtered.vcf

gatk SelectVariants \
        --exclude-filtered \
        -V Final_SRR7774156_INDEL_filtered.vcf \
        -O Final_SRR7774156_BR_INDEL_filtered.vcf

gatk BaseRecalibrator \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_sorted_dup_reads.bam \
        --known-sites Final_SRR7774156_BR_SNP_filtered.vcf \
        --known-sites Final_SRR7774156_BR_INDEL_filtered.vcf \
        -O Final_SRR7774156_Recalibration_data.table
```

### apply the base recalibration
`run_apply_baserecal.sh`
```
#!/bin/bash
#SBATCH --job-name=apply_base_recalibration                    #Job name
#SBATCH --partition=batch                              #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                     #1 task (process) for below commands
#SBATCH --cpus-per-task=1                              #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                                #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                        #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                   #Where mail is sent
#SBATCH --mail-type=END,FAIL                           #get mail events for (BEGIN, END, FAIL, ALL)

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk ApplyBQSR \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_sorted_dup_reads.bam \
        -bqsr Final_SRR7774156_Recalibration_data.table \
        -O Final_SRR7774156_BR_reads.bam
```

### Run the variant calling using HaplotypeCaller
` run_haplotypecaller.sh`
```

#!/bin/bash
#SBATCH --job-name=haplotype_caller                    #Job name
#SBATCH --partition=batch                              #Partition name (batch, highmem_p, gpu_p)
#SBATCH --ntasks=1                                     #1 task (process) for below commands
#SBATCH --cpus-per-task=1                              #CPU core count per task, 1 CPU default
#SBATCH --mem=10G                                      #Memeory per node (4GB); default using M as unit
#SBATCH --time=04:00:00                                #time limit in hrs:min:sec or days-hours:minutes:seconds
#SBATCH --output=logs/%x_%j.out                        #Standard output log
#SBATCH --error=logs/%x_%j.err
#SBATCH --mail-user=dck52764@uga.edu                   #Where mail is sent
#SBATCH --mail-type=END,FAIL                           #get mail events for (BEGIN, END, FAIL, ALL)

module purge
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk HaplotypeCaller \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_BR_reads.bam \
        -O Final_SRR7774156_BR_Variant_raw.g.vcf \
        -ERC GVCF
```

