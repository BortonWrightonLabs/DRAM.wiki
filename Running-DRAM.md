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
