### Configurations

#### Overview
We need to configure the pipeline for 
- reference files
- input BAM files
- how we want the pipeline to run, such as, scatter by chromosome or run the entire genome at once
The configuration files are located in the config folder
```
ls config 
```
You should see two files there: config_template.yaml and strelka2_glnexus.yml
<br/>

#### Data
The tutorial data is included in the repository under the tests/ directory

Because it takes a while to download and generate various indices for the reference data, we have provided the relevant files here: 
```
/scratch/GEMSCAN_tutorial/hg19/
```


