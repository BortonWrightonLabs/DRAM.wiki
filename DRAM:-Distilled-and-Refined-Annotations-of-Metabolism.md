Welcome to the DRAM wiki! Here you will find all you need to know to setup, install and run DRAM and DRAM-v.

![DRAM Overview](https://raw.githubusercontent.com/shafferm/DRAM/master/images/DRAM_overview.png)

# Overview
Like the process of making the eponymous glass of whiskey, DRAM distills genome annotations to metabolic functions in three levels that scale in information: (1) Raw, (2) Distillate, and (3) Liquor. Through this distillation process, DRAM is able to annotate high volumes of microbial genomes and organize the resulting information in a way that highlights functional guilds, allowing users to infer organismal metabolism across hundreds of genomes. To obtain the Raw output, DRAM calls genes on input genomes, searches each gene against seven databases, and considers all derived annotations together (Figure 1). This approach significantly increases database searches by at least 25% beyond other annotators such as DFAST, MetaERG, and Prokka. The DRAM Raw output contains all database hits per gene in every input genome, which is the final output for most annotators. DRAM significantly advances genome annotation beyond the final raw output by providing the first of its kind organization and visualization of all annotations into ecosystem relevant functions.

## DRAM Overview


## DRAM-v Overview

# System Requirements
DRAM has a large memory burden and is design to be ran on servers. DRAM annotates against a large variety of databases which must be processed and stored. With a standard setup the processed DRAM databases take up about 20 GB of storage. DRAM memory usage depends on the databases used. When annotating with UniRef90 around 220 GB of RAM is required. If the KEGG gene database has been provided and the `--skip_uniref` flag is used then memory usage is around 100 GB of RAM. If KOfam is used to annotate KEGG along with the `--skip_uniref` flag then less than 50 GB of RAM is required. DRAM can be run with any number of processors on a single node.

# Installing DRAM
To install DRAM some dependencies need to be installed first then DRAM can be installed from this repository. 
In the future DRAM will be available via both pip and conda.

0. Install Dependencies
    
    Dependencies can be installed via conda or by manually installing all dependencies.
    
    _Conda Installation_
    
    Installed DRAM into a new [conda](https://docs.conda.io/en/latest/) environment using the provided 
enviornment.yaml file.
    ```bash
    wget https://raw.githubusercontent.com/shafferm/DRAM/master/environment.yaml
    conda env create -f environment.yml -n DRAM
    ```
    If this installation method is used then all further steps should be ran inside the created DRAM environment.

    _Manual Installation_
    
    If you do not install via a conda enviornment the dependencies [pandas](https://pandas.pydata.org/), 
    [networkx](https://networkx.github.io/), [scikit-bio](http://scikit-bio.org/),
    [prodigal](https://github.com/hyattpd/Prodigal), [mmseqs2](https://github.com/soedinglab/mmseqs2), 
    [hmmer](http://hmmer.org/) and [tRNAscan-SE](http://lowelab.ucsc.edu/tRNAscan-SE/) manually.

1. Download this repository using `git clone https://github.com/shafferm/DRAM.git`
2. Change directory into the DRAM directory and install DRAM using `pip install -e .`

You have now installed DRAM.

## Setup

To run DRAM you need to set up the databases it needs in order to get annotations from those databases. All 
databases but KEGG can be downloaded and set up for use with DRAM for you automatically. To get KEGG annotations 
and fully take advantage of the genome summarization capabilities of DRAM you must have access to the KEGG 
database. KEGG is a paid subscription service to download the protein files used by this annotator. If you do not have 
access to KEGG then your data can be annotated with all other databases. Genome summarization will summarize the tRNAs, 
peptidases and CAZy's in your data set but not the primary metabolisms.

_I have access to KEGG_

Then set up DRAM using the following command:

```bash
DRAM.py prepare_databases --output_dir DRAM_data --kegg_loc kegg.pep
```

`kegg.pep` is the path to the amino acid FASTA file downloaded from KEGG. This can be any of the single files 
provided by the KEGG FTP server or a concatenated version of the multiple provided files. `DRAM_data` is the path 
to the processed databases used by DRAM. If you already have any of the databases downloaded to your server and 
don't want to download them again then you can give them to the `prepare_databases` command by use the `--{db_name}_loc`
 flags such as `--uniref_loc` and `--viral_loc`.

_I don't have access to KEGG_

Not a problem. Then use this command:

```bash
DRAM.py prepare_databases --output_dir DRAM_data --kegg_loc kegg.pep
```

Similar to above you can still provide locations of databases you have already downloaded so you don't have to do it
again.

To see that your set up worked use the command `DRAM.py print_config` and the location of all databases provided 
will be shown as well as the presence of additional annotation information.

*NOTE:* Setting up DRAM can take a long time (up to 5 hours) depending on the number of processors which you tell 
it to use (using the `--threads` argument) and the speed of your internet connection. On my university server using 10 
processors it takes about 2 hours to process the data when databases do not need to be downloaded.

# Running DRAM
## Running DRAM for MAGs
Once DRAM is set up you are ready to annotate some MAGs. The following command will generate your full annotation: 

```bash
DRAM.py annotate -i 'my_bins/*.fa' -o annotation
```

`my_bins` should be replaced with the path to a directory which contains all of your bins you would like to annotated. 
If you only need to annotated a single genome (or an entire assembly) a direct path to a nucleotide fasta should be 
provided. Using 20 processors DRAM.py takes about 17 hours to annotate ~80 MAGs of medium quality or higher from a 
mouse gut metagenome.

In the output `annotation` folder there will be various files. `genes.faa` and `genes.fna` are fasta files with all 
genes called by prodigal with additional header information gained from the annotation as nucleotide and amino acid 
records respectively. `genes.gff` is a GFF3 with the same annotation information as well as gene locations.
`scaffolds.fna` is a collection of all scaffolds/contigs given as input to `DRAM.py annotate` with added bin 
information in the headers. `annotations.tsv` is the most important output of the annotation. This includes all 
annotation information about every gene from all MAGs. Each line is a different gene and each column contains annotation
 information. `trnas.tsv` contains a summary of the tRNAs and `rrnas.tsv` contains a summary of the rRNAs found in each MAG and.

Then after your annotation is finished you can summarize these annotations with the following command:

```bash
DRAM.py distill -i annotation/annotations.tsv -o genome_summaries --trna_path annotation/trnas.tsv --rrna_path annotation/rrnas.tsv
```

This command will generate three files. The first is called `genome_summary.xlsx` this contains a summary of  metabolisms 
present in each genome. It gives gene by gene information across various metabolisms for every genome in your dataset. 
The `genome_statistics.tsv` file contains all measures required by the MIMAG about each fasta used as input. Finally the liquor.html is an interactive html that allows users to hover over each box to see what genes prompted the box color [(Example here)](https://shafferm.github.io/examples/dram/) and was manually curated to consider alternate genes for pathways and single processes. This heatmap allows the user to quickly profile ecosystem relevant process across hundreds of genomes.

## Running DRAM-v
Annotation of viral contigs with DRAM-v takes a bit more work. First your contigs must be ran through [VirSorter](https://github.com/simroux/VirSorter) to identify the viral contigs. Then the predicted viral sequences you wish to include in your annotation must be concatenated into a single file. Then this concatenated fasta file and the VIRSorter_affi-contigs.tab file must be used to run DRAM-v. The following command will generate your full viral annotation: 

```bash
DRAM-v.py annotate -i my_viral_contigs.fa -v VIRSorter_affi-contigs.tab -o annotation
```

In the output `annotation` folder there will be the same collection of files as is generated when running `DRAM.py`. The only change is the addition of columns for VIRSorter gene category, auxiliary score and metabolic flags to the `annotations.tsv` output file.

Then after your annotation is finished you can summarize these annotations with the following command:

```bash
DRAM-v.py distill -i annotation/annotations.tsv -o annotation/distilled
```

This command will generate three files. The first is called `amg_summary.tsv` this contains a summary of potential AMGs 
detected my DRAM-v. It gives information about every AMG including the modules in which the gene is present. 
The `viral_genome_summary.tsv` file contains all measures required by the MIUViG about each fasta used as input. Similar to DRAM output for bacterial and archaeal genomes, the liquor.html file is an interactive heatmap that summarizes the AMGs and the metabolic pathways to which they may contribute [(Example here)](https://shafferm.github.io/examples/dramv/).