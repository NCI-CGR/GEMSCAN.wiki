Installation

We would need conda, git and singularity to run this pipeline on Biowulf. git is available when you log into Biowulf. Singularity can be loaded by 
```
module load singularity
```
It is recommended that you install your own version of miniconda and then install the snakemake conda environment

Download miniconda3 installer
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```
run the installer and follow the instructions
```
bash Miniconda3-latest-Linux-x86_64.sh
```
Follow the instruction [here](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) to install the snakemake environment. Briefly, install mamba
```
conda install -n base -c conda-forge mamba
```
Then install snakemake using mamba
```
mamba create -c conda-forge -c bioconda -n snakemake snakemake
```
Activate the snakemake environment by
```
conda activate snakemake
```
If your snakemake environment is activated, you should be able to see something like this:
```
(snakemake) [<your username>@biowulf]
```
Test to make sure you can execute the snakemake command
```
snakemake --help
```

-----

Next, let's obtain the GEMSCAN pipeline from GitHub
First create a directory for the tutorial
```
mkdir /data/<yourusername>//GEMSCAN_tutorial && cd /data/<yourusername>//GEMSCAN_tutorial

```
Clone the GEMSCAN repository from GitHub
```
git clone https://github.com/NCI-CGR/GEMSCAN.git .
```

Let's use the v0.1-alpha-patch2 release
```
git checkout tags/v0.1-alpha-patch2
```

Make sure that you have checked out the intended release
```
git describe --tags
```

Please check to see if you have the following files/directories
```
$ tree -L 1
.
├── config
├── environment.yaml
├── LICENSE
├── pyproject.toml
├── README.md
├── tests
└── workflow
```


