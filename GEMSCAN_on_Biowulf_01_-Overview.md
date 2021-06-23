## Overview

* The goal is to provide more accurate small variant/indel calling than individual callers by integrating results from three state-of-art small variant/indel callers
* The GEMSCAN is implemented using Snakemake workflow management system
* The Snakemake is a tool to create reproducible and scalable data analyses. It's highly popular, over 5 new citations per week. 

### Small Variant/Indel Callers 
- We picked three state-of-art small variant/indel callers that 
   - Widely used with known good performance
   - Supported by large organizations/companies
   - Support generation of individual gvcf files (supports N+1)
- GATK HaplotypeCaller 4
   - A genomic analysis toolkit focused on variant discovery from the Broad institute.
- Deep Variant v1.0.0 
   - A deep learning-based variant caller from Google 
- Strelka 2.9.10
   - A small variant caller from Illumina

### Workflow
- Main steps are:
  - For each caller:
  - Call each sample individually to generate single sample gvcfs
  - Merge into one join called VCF file.
- If harmonize mode is set to true:
  - Merge_by_variant
    - Performs bcftools merge to merge the variants from each of the 3 VCF files
  - Merge_by_sample
    - Generates genotypes for each of the ensembled strategies and add to to the FORMAT/SAMPLE fields of the final VCF file

![GEMSCAN workflow](https://nci-cgr.github.io/GEMSCAN/GEMSCAN_dag.png)

### Where things are
- The GitHub repository is at: [https://github.com/NCI-CGR/GEMSCAN](https://github.com/NCI-CGR/GEMSCAN)
- The main documentation is at: [https://nci-cgr.github.io/GEMSCAN/](https://nci-cgr.github.io/GEMSCAN/)
- If you found a bug or have a suggestion for improvement, you can submit an issue at: [https://github.com/NCI-CGR/GEMSCAN/issues](https://github.com/NCI-CGR/GEMSCAN/issues)
- If you have modified the pipeline and think that could be beneficial to the community, please consider forking and submitting a pull request: [https://github.com/NCI-CGR/GEMSCAN/pulls](https://github.com/NCI-CGR/GEMSCAN/pulls)
