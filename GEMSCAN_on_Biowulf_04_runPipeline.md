### Running the GEMSCAN pipeline
Now that we have set up the config files we are ready to run the GEMSCAN Snakemake pipeline. 

Let's make sure that you have activated the snakemake conda environment we created earlier in this workshop. You should see:
```
(snakemake) [<yourusername>@biowulf workflow]$
```
If not, please activate it by issuing the following command
```
conda activate snakemake
```

also, please make sure that you are in the workflow directory
```
$pwd
/data/<yourusername>/GEMSCAN_tutorial/workflow
```

By default, 
SINGULARITY_CACHEDIR is set to ~/.cache and it causes issues when the size limit of home directory is small. You could set it to your current workflow directory or have a designated place for all singularity caches
```
export SINGULARITY_CACHEDIR=/data/<your username>/GEMSCAN_tutorial/workflow/
```

You can now issue the snakemake command to run the pipeline
_**please don't run this on the login node**_
```
snakemake  --profile profiles/biowulf --use-singularity --singularity-args "--bind /data/$USER,/data/DCEG_shared,/fdb,/lscratch" --jobs 100
```

we would create a bash script to submit it to the batch system so we can log out and still have the job running. For that purpose, we will create a shell script run_pipeline.sh
```
#!/bin/bash

#SBATCH --time=2-00:00:00
#SBATCH -o /data/<yourusername>/GEMSCAN_tutorial/workflow/snakemake.out
#SBATCH -e /data/<yourusername>/GEMSCAN_tutorial/workflow/snakemake.err

module load singularity

export SINGULARITY_CACHEDIR=/data/<yourusername>/GEMSCAN_tutorial/workflow

eval "$(conda shell.bash hook)"
conda activate snakemake

snakemake  --profile profiles/biowulf --use-singularity --singularity-args "--bind /data/$USER,/data/DCEG_shared,/fdb,/scratch,/lscratch" --jobs 100
```

One thing to pay attention to is that if any data you use is not on the list of directories listed in the example script above, you will have to add them to --singularity-args after --bind, so that singularity will bind those folders as well.

Assign executable permission to your script
```
chmod +x run_pipeline.sh
```

Submit the shell script to the batch system
```
sbatch run_pipeline.sh
```

You should see that the job has been submitted by checking
```
squeue -u <yourusername>            
```

The snakemake.err is a good place to check to see if the pipeline is running ok. If you want to see rule specific logs, they are located in logs, arranged by the rule names
```
$ ls logs/
combine_gvcfs              DV_create_each_sample_manifest  DV_run_deepvariant  HC_concat_gvcfs           merge_by_sample             separate_header_and_vars  Strelka2_compress_merged_vcfs         Strelka2_norm_left_align_split
DV_compress_merged_vcfs    DV_GLmerge_gvcfs                gatk                HC_genotype_gvcfs         merge_by_variant            split_bed_file            strelka2_create_cohort_manifest       strelka_bgZipBedFiles
DV_concatVariantsByChrom   DV_indexBCFByChrom              HC_call_variants    HC_index_gvcf             prepend_labels              strelka2_AddSampleName    strelka2_create_each_sample_manifest  strelka_concatVariantsByChrom
DV_create_cohort_manifest  DV_norm_left_align_split        HC_compress_gvcfs   HC_norm_left_align_split  recombine_headers_and_vars  strelka2_callVariant      Strelka2_GLmerge_gvcfs                strelka_indexBCFByChrom
```

These log file names are specified in the cluster config file:
```
$cat profiles/biowulf/cluster_config.yaml
__default__ :
    ntasks    : "1"
    cpus-per-task : "{threads}"
    nodes     : "1"
    output    : "logs/{rule}/{rule}.{wildcards}.out"
    error     : "logs/{rule}/{rule}.{wildcards}.err"
```

If the pipeline finishes successfully, we should have the variant calls in the ensemble directory
```
ensemble/
├── all_callers_merged_genotypes.vcf.gz
├── all_callers_merged_genotypes.vcf.gz.tbi
├── all_callers.vcf
├── DV_header.vcf
├── DV_labeled.vcf.gz
├── DV_labeled.vcf.gz.tbi
├── DV_normalized.vcf.gz
├── DV_vars.vcf
├── HC_header.vcf
├── HC_labeled.vcf.gz
├── HC_labeled.vcf.gz.tbi
├── HC_normalized.vcf.gz
├── HC_vars.vcf
├── prepended.DV_header.vcf
├── prepended.DV_vars.vcf
├── prepended.HC_header.vcf
├── prepended.HC_vars.vcf
├── prepended.strelka2_header.vcf
├── prepended.strelka2_vars.vcf
├── strelka2_header.vcf
├── strelka2_labeled.vcf.gz
├── strelka2_labeled.vcf.gz.tbi
├── strelka2_normalized.vcf.gz
└── strelka2_vars.vcf
```

The _all_callers_merged_genotypes.vcf.gz_ file is the final VCF file that contains ensembles calls from the 3 callers.