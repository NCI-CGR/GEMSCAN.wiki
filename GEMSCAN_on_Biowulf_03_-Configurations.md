__### Configurations

#### Overview
We need to configure the pipeline for 
- reference files
- input BAM files
- how we want the pipeline to run, such as, scatter by chromosome or run the entire genome at once
The configuration files are located in the config folder
```
ls config 
```
You should see two files there: _config_template.yaml_ and _strelka2_glnexus.yml_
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

---
Next, we would like to create the config file, a template is provided for you at config/config_template.yaml






Because it takes a while to download and generate various indices for the reference data, we have provided the relevant files here: 
```
/scratch/GEMSCAN_tutorial/hg19/
```
If you are interested in using your own reference data, please read up how to do so [here](https://gemscan.readthedocs.io/en/latest/Input_and_Output.html)



