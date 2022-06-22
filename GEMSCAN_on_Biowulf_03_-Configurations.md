### Configurations

#### Overview
We need to configure the pipeline for 
- reference files
- input BAM files
- how we want the pipeline to run, such as, scatter by chromosome or run the entire genome at once
The configuration files are located in the config folder
```
tree config 
```
You should see three files there:
```
config/
├── config_template.yaml
├── README
└── strelka2_glnexus.yml
```


#### Data

The tutorial data is included in the repository under the tests/ directory
```
tree tests
```

```
tests
├── data
│   ├── NA12878_chr3_100000_1000000.bam
│   └── NA12878_chr3_100000_1000000.bam.bai
├── expected_outputs
│   └── ensemble
│       ├── all_callers_merged_genotypes.vcf.gz
│       └── all_callers_merged_genotypes.vcf.gz.tbi
├── README.md
└── regions
    ├── chr3_regions.bed
    ├── chr3_regions.bed.gz
    └── chr3_regions.bed.gz.tbi
```
Here we are going to do small variants calling on a small region on chr3 from exome sequenced NA12878 the [HapMap](https://www.genome.gov/10001688/international-hapmap-project) project. The BAM file is located under tests/data, the region bed file is under tests/regions and the expected ensembled variant calls in VCF is provided in expected_outputs/ensemble.

---
We need to first create the samples.txt file in the config folder to tell the pipeline where to find the BAM files, it's good practice to give the pipeline full path to these files, assuming that you are at /data/<yourusername>/GEMSCAN_tutorial/
Please edit the samples.txt file to add the sample names and paths to bam and index file. Note that the file needs to be tab delimited and you could use editors such as emacs, vi or nano on Biowulf.
```
sampleID	bam	index
NA12878	/data/<yourusername>/GEMSCAN_tutorial/tests/data/NA12878_chr3_100000_1000000.bam /data/<yourusername>/GEMSCAN_tutorial/tests/data/NA12878_chr3_100000_1000000.bam.bai
```

Because it takes a while to download and generate various indices for the reference data, we have provided the relevant files here (let us know your biowulf username and we will add you to the DCEG_bioinfo group): 
```
/data/DCEG_bioinfo/data/ref/hg19/
```
Since files are removed from the /scratch folder on Biowulf from time to time, please let us know if the files are not available there. Alternatively, if you are interested in using your own reference data, please read up on how to do so [here](https://nci-cgr.github.io/GEMSCAN/inputs_and_outputs.html)

---
Next, we would like to create the config file, a template is provided for you at config/config_template.yaml
Let's go over what the config file requires:
```
$ cat config/config_template.yaml
"config/config_template.yaml" 36L, 1153C                                                                                                                                                                                    1,1           All
maxJobs: 100

outputDir: './' #set it to current dir (./) if running on a cluster, or to a gs storage bucket if running on GCP

clusterMode: 'cluster' # or 'gcp' if running on gcp

useRemoteFiles: FALSE

refGenome: #full path to ref
bedFile: #full path to bed
bedFileGZ: #full path to gzipped bed

runMode:
  streka2: TRUE
  haplotypeCaller: TRUE
  deepVariant: TRUE
  harmonize: TRUE  # will only be run if all callers are used

by_chrom: TRUE #if you like the workflow to be run by chromosome, FALSE if you like to to be run by sample
threads: 2

#glnexus parameters
glnexus_memGB: 16
glnexus_strelka2_config: #full path to config/strelka2_glnexus.yml
glnexus_gatk_config: 'gatk' # 'gatk' is optimized config or 'gatk_unfiltered'  if you have a small sample size (<1000) and you do not want any filtering
glnexus_dv_config: 'DeepVariantWES' #other options include DeepVariantWGS, DeepVariant_unfiltered


# DeepVariant parameters
model_type:  WES #or WGS if the samples are from WGS
dv_memGB: 16 #it is recommended that this memory to be set to roughly the same as the BAM file size

# Strelka2 parameters
exome_param:  '--exome'
strelka2_memGB: 16
```

We can make a copy of the config_template.yaml as config.yaml (this is the file that the pipeline expects to see) and modify it. 
If you are in a hurry you could use the one here _**(but please modify the bedFile, bedFileGZ, and glnexusConfig parameter to include your own full path)**_
```
$ cat config/config.yaml
maxJobs: 100

outputDir: './' #set it to current dir (./) if running on a cluster, or to a gs storage bucket if running on GCP

clusterMode: 'cluster' # or 'gcp' if running on gcp

useRemoteFiles: FALSE

refGenome: '/data/DCEG_bioinfo/data/ref/hg19/hg19_canonical_correct_chr_order.fa'
bedFile: '/data/<yourusername>/GEMSCAN_tutorial/tests/regions/chr3_regions.bed'
bedFileGZ: '/data/<yourusername>/GEMSCAN_tutorial/tests/regions/chr3_regions.bed.gz'

runMode:
  streka2: TRUE
  haplotypeCaller: TRUE
  deepVariant: TRUE
  harmonize: TRUE  # will only be run if all callers are used

by_chrom: TRUE #if you like the workflow to be run by chromosome, FALSE if you like to to be run by sample
threads: 2

#glnexus parameters
glnexus_memGB: 16
glnexus_strelka2_config: /data/<yourusername>/GEMSCAN_tutorial/config/strelka2_glnexus.yml #full path to config/strelka2_glnexus.yml
glnexus_gatk_config: 'gatk' # 'gatk' is optimized config or 'gatk_unfiltered'  if you have a small sample size (<1000) and you do not want any filtering
glnexus_dv_config: 'DeepVariantWES' #other options include DeepVariantWGS, DeepVariant_unfiltered


# DeepVariant parameters
model_type:  WES
dv_memGB: 16 #it is recommended that this memory to be set to roughly the same as the BAM file size

# Strelka2 parameters
exome_param:  '--exome'
strelka2_memGB: 16

```
