# The Metagenome of Black Band Disease

<!--
This README is the front page of your repository on GitHub. Replace this
template text with your own introduction. A few sentences is enough: what
the data are, what you did with them and what you found.
-->

This project uses the metagenomic sequencing data to classify the assembled contigs into bins using metabat2, and then performed some functional analysis on the genomes to see what genes are prominent in the bacterial community of black band disease (BBD). The data is collect by JCU PhD student Julia Hung. 

## Analysis

<!--
Each link opens the knitted version of one RMarkdown file. Knit each .Rmd,
then add both the .md file and its _files folder (if there is one) to git.
-->

1. [Assembly](01_assembly.md)
2. [Binning](02_binning.md)
3. [Bin quality](03_bin_quality.md)
4. [Taxonomy](04_taxonomy.md)
5. [Gene annotation](05_gene_annotation.md)
6. [Metabolic pathways](06_metabolic_pathways.md)

## Repository layout

Each step has a numbered RMarkdown file at the top of the repository and a folder where its commands are run.

| Step | Notes | Folder | Tool |
| --- | --- | --- | --- |
| Assembly | `01_assembly.Rmd` | `flye/` | Flye |
| Binning | `02_binning.Rmd` | `metabat/` | MetaBAT 2 |
| Bin quality | `03_bin_quality.Rmd` | `checkm/` | CheckM |
| Taxonomy | `04_taxonomy.Rmd` | `gtdbtk/` | GTDB-Tk |
| Gene annotation | `05_gene_annotation.Rmd` | `prokka/` | Prokka |
| Metabolic pathways | `06_metabolic_pathways.Rmd` | `minpath/` | MinPath |

`index.Rmd` joins all six steps into one web page. Knit it to make `index.html`.


