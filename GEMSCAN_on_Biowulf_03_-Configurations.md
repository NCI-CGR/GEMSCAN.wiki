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
<br/>

#### Data

The tutorial data is included in the repository under the tests/ directory
```
tests/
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
    └── chr3_regions.bed.gz
```
Here we are going to do small variant calling on a small region on chr3 from exome sequenced NA12878 the [HapMap](https://www.genome.gov/10001688/international-hapmap-project) project. The BAM file is located under tests/data, the region bed file is under tests/regions and the expected ensembled variant calls in VCF is provided in expected_outputs/ensemble.

---
We need to first create the samples.txt file in the config folder to tell the pipeline where to find the BAM files, it's good practice to give the pipeline full path to these files, assuming that you are at /data/<yourusername>/GEMSCAN_tutorial/
```
ls -1 /data/<yourusername>/GEMSCAN_tutorial/tests/data/*.bam >config/samples.txt
```
Take a look to see if config/samples.txt has the desire sample(s)
```
cat config/samples.txt
```
You should see
```
/data/<yourUserName>/GEMSCAN_tutorial/data/NA12878_chr3_100000_1000000.bam
```

Because it takes a while to download and generate various indices for the reference data, we have provided the relevant files here: 
```
/scratch/GEMSCAN_tutorial/hg19/
```
If you are interested in using your own reference data, please read up how to do so [here](https://gemscan.readthedocs.io/en/latest/Input_and_Output.html)

---
Next, we would like to create the config file, a template is provided for you at config/config_template.yaml
Let's go over what the config file requires:
```
$ cat config/config_template.yaml
maxJobs: 100

outputDir: './' #set it to current dir (./) if running on a cluster, or to a gs storage bucket if running on GCP

clusterMode: # set it to 'cluster' if you are using a cluster such as SGE or slurm, or 'gcp' if you want to use google-lifesciences api

useRemoteFiles: FALSE

refGenome: 'path/to/ref/fasta'
bedFile: 'path/to/bedfile'
bedFileGZ: '/path/to/gzippedBedFile'

runMode:
  streka2: TRUE
  haplotypeCaller: TRUE
  deepVariant: TRUE
  harmonize: FALSE  # will only be run if all callers are used

by_chrom: TRUE #if you like the workflow to be run by chromosome, FALSE if you like to to be run by sample
threads: 8

# DeepVariant parameters
model_type: #PACBIO or WGS or WES
dv_memGB: 32 #it is recommended that this memory to be set to roughly the same as the BAM file size

# Strelka2 parameters
glnexusConfig: # set it to full/path/to/strelka2_glnexus.yml this files is included in the config directory
exome_param: # '--exome' if it's WES, otherwise ''
```

We can make a copy of the config_template.yaml as config.yaml (this is the file that the pipeline expects to see) and modify it. 
If you are in a hurry you could use the one here _**(but please modify the bedFile, bedFileGZ, and glnexusConfig parameter to include your own full path)**_
```
$ cat config/config.yaml
maxJobs: 100

outputDir: './' #set it to current dir (./) if running on a cluster, or to a gs storage bucket if running on GCP

clusterMode: 'cluster'

useRemoteFiles: FALSE

refGenome: '/scratch/GEMSCAN_tutorial/hg19/hg19_canonical_correct_chr_order.fa'
bedFile: '/data/<yourusername>/GEMSCAN_tutorial/tests/regions/chr3_regions.bed'
bedFileGZ: '/data/<yourusername>/GEMSCAN_tutorial/tests/regions/chr3_regions.bed.gz'

runMode:
  streka2: TRUE
  haplotypeCaller: TRUE
  deepVariant: TRUE
  harmonize: TRUE  # will only be run if all callers are used

by_chrom: TRUE #if you like the workflow to be run by chromosome, FALSE if you like to to be run by sample
threads: 2

# DeepVariant parameters
model_type:  WES
dv_memGB: 8 #it is recommended that this memory to be set to roughly the same as the BAM file size

# Strelka2 parameters
glnexusConfig: '/data/<yourusername>/GEMSCAN_tutorial/config/strelka2_glnexus.yml'
exome_param:  '--exome'
strelka2_memGB: 8

```


