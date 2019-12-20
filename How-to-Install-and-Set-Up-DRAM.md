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

# Setting up DRAM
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
