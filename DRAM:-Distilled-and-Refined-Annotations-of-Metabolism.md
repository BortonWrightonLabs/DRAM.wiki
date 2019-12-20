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

# How DRAM Works
## DRAM in Detail
DRAM takes as input the path to a fasta file or a path with wildcards that lead to multiple fasta files. Files are each processed independently and results are merged after annotation is complete. Each file is first filtered to remove short contigs (by default contigs < 5000 bp). Then prodigal is used to detect open reading frames and predict gene amino acid sequences.

DRAM searches all amino acid sequences against a variety of databases to annotate gene sequences and all annotations are considered together (Figure 1). Gene sequences are searched against KEGG, Uniref90 and MEROPS using mmseqs2. All hits above a minimum bit score threshold (default 60) are reported. Hits from these databases are used for reciprocal best hits searches. A match is considered a reciprocal best hit if the gene is the top hit in the reverse search of the forward hit against all detected genes in the fasta and the bit score of the reverse search is above 350.
All gene sequences are compared to HMM profiles using HMMER. All profiles from PFAM, dbCAN and VOGDB are used and all hits against all genes are reported. A hit is recorded if the coverage length is greater than 80% and the e-value is less than 10-5 or if the coverage length is less than 80% and the e-value is less than 10-3. Because not all users have access to a KEGG subscription KOfam is used to assign KOs if KEGG genes are not provided.
After open reading frame annotation tRNAs are detected using tRNAscan-SE and rRNAs are detected using barrnap. Users can also provide output files from GTDB-tk and checkM which are used to add taxonomy and genome quality information, respectively, to the annotation table.

After all annotation is complete for all input files the results are merged. Additionally scores are given to the annotation of each gene representing the confidence of the annotation. The primary output is the annotations table where all annotations for each gene are reported. All scaffolds from all bins are provided in a fasta file along with a GFF3 file containing all annotation information. Fasta files of all genes as nucleotides and amino acids are given. Additionally a folder with one genbank file for each input fasta.

DRAM annotations are distilled using a script which takes the annotations.tsv as well as tRNAs and rRNAs detected in the annotation step.  The genome statistics are built with the annotation file to get the taxonomy, completeness and contamination, gets tRNA counts from tRNA file and the locations of detected rRNA genes from the rRNA file to provide all information required for MIMAG. The genome summary file is built from a table containing all summarized metabolisms and the annotations file. The summarized metabolism form is collated from multiple sources. It includes KEGG modules, CAZy genes separated by substrate, MEROPs genes, tRNAs and custom modules. In the output identifiers are split across multiple sheets based on functional categories with additional layers added. Gene counts are measured per genome by counting the number of times a gene with the identifier associated with each function is present.

The annotations are further distilled to form the liquor. The table used to make the liquor was made via curation of specific metabolisms that are commonly of interest in a variety of microbial communities. The liquor has three primary parts: KEGG module coverage, electron transport chain component completion and specific function presence. The modules selected for KEGG module coverage were chosen because of their central role in metabolism. Pathway coverage is measured using the structure of KEGG modules. Modules are broken up into steps and then each step is divided into paths. Paths can be additionally subdivided into substeps with subpaths. Coverage is given as the percent of steps which are present, substeps and subpaths are not considered. A step is considered present if at least one gene is present from at least one path. This does not require all subunits of all proteins to be present. Electron transport chain component completion is measured similarly. Components are all KEGG modules and completion is measured by the number of genes present in a path through the module. Modules are represented as directed networks where KOs are nodes and outgoing edges connect to the next KOs in the module. Completion is the path through the network with the largest percentage of genes present in that path. Function presence is measured based on the presence of genes with a set of identifiers. Some functions look for the presence of a single gene while others only require one or more of a set of genes to be present. Other more complex traits require multiple parts to be present where at least one gene from each of multiple sets must be present. These parts are shown in the form of a heatmap created using altair.

## DRAM-v in detail
DRAM-v depends on the outputs of VIRSorter to annotate viral contigs and determine potential AMGs. It takes as input the predicted viral contigs from VIRSorter and the VIRSorter_affi-contigs.tab file. Predicted viral contigs are provided as a single fasta file. This can be a subset of contigs from the predicted viral contigs output. The fasta is created by concatenating the predicted viral sequences from VIRSorter. All contigs are first processed using the same pipeline as in DRAM with the addition of a BLAST-type annotation with all viral proteins in NCBI RefSeq.

After the annotation auxiliary scores are assigned to each gene. The auxiliary scores are on a scale from 1 to 5 representing the confidence that a gene is viral in origin where a score of 1 represents a gene that is confidently viral and 5 a gene that users should take caution in treating as a viral gene. Auxiliary scores are assigned based on the category of flanking virus protein cluster from the VIRsorter_affi-contigs.tab file. A gene is given an auxiliary score of 1 if there is at least one hallmark gene (a VIRSorter protein cluster with category 0 or 3) on the left and right flank. Auxiliary scores of 2 are assigned when the gene has a hallmark gene on one flank and a viral-like gene (a VIRSorter protein cluster with category 1 or 4) on the other flank. Auxiliary scores of 3 are assigned to genes that have a viral like gene on both flanks. An auxiliary score of 4 is given to genes with a viral-like or hallmark gene on one flank and no viral-like or hallmark gene on the other flank and all genes that are part of a stretch with three or more adjacent genes with non-viral metabolic function. An auxiliary score of 5 is given to genes on contigs with no viral-like or hallmark genes and genes on the end of contigs.

Various flags that may change the confidence in a gene being viral are assigned. The viral flag (V) is assigned with the gene has assigned a VOGDB identifier with the replication or structure category. The metabolism flag (M) is assigned if the gene is present in summarized metabolism form. The known AMG flag (K) is assigned when the gene has been annotated with a database identifier representing a function from a previously identified AMG and the experimentally verified flag (E) is assigned when the gene database identifier is a previously identified AMG and has been experimentally verified to affect host metabolism. The attachment flag (A) is given when the gene has been given identifiers associated with viral host attachment and entry. The near contig end flag (F) is given when the gene is within 5000 bases of the end of a contig. The transposon flag (T) is given when the gene is on a contig that contains a transposon. The bacterial flag (B) is given when three genes in a row are given the metabolism flag and not the viral or viral attachment and entry flags.
The distillation of DRAM-v annotations are largely based around the detection of potential AMGs. By default, a gene is considered a potential AMG if the auxiliary score is less than 4, has been assigned an M flag, has not been assigned an A, V or T flag. The flags and minimum auxiliary score threshold can be changed by the user. DRAM-v annotations are distilled to create a viral contig summary and a potential AMG summary. The viral contig summary is a table with each contig and information about the contig. Included are the VIRSorter category of the virus, if the virus was circular, if the virus is a prophage, the number of genes in the viruses, the number of strand switches along the contig, if a transposase is present on the contig and the number of potential AMGs. We also summarize the potential AMGs giving the metabolic information associated with each one as found in the summarized metabolism form. The DRAM-v liquor further summarizes the potential AMGs showing all viral contigs, the number of potential AMGs in each contig and a heatmap with the modules that each AMG are a part of.