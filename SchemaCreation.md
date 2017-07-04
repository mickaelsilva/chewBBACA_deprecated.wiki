# 1. Schema Creation

## 1.1 What is a Schema and how is it defined

A Schema is a pre-defined set of loci that is used in MLST analyses. Traditional MLST schemas relied in 7 locus that were fragments of housekeeping genes. Each locus was defined by a pair of primers and a starting sequence.

In wg/cgMLST analyses schemas are set of loci that are:
 * present in the majority of strains , typically 95% of the strains analysed for the Schema creation, for core genome (cg) MLST Schemas. The 5% of loci that aren't identified in all of the strains 
 * present in any analysed strain for the schema creation, for pan genome /whole genome (pg/wg) MLST schemas 
 * present in less than 95% of the strains, for accessory genome (ag) MLST schemas

It is important to consider that these definitions are always operational in nature, in the sense that the analyses are performed on a limited part of the biological diversity of a given species or genus and are always dependent on definitions of thresholds.  

In cg/wg/pg/ag MLST schemas, contrary to MLST schemas, each loci correspond to a Coding Sequences (CDS). Depending on the allele calling algorithm, the alleles for a given loci can be coding sequences or best matches to existing sequence without enforcing the need for the allele to be a coding sequence. Some allele calling algorithms test if the best match to the reference alleles is a CDS by verifying if there is a start or stop codon. In **chewBBACA**, Schemes are composed by loci and all the alleles of the given loci defined as CDS by the [Prodigal Software](http://prodigal.ornl.gov/). This adds a extra layer of confirmation of which is the most probable coding sequence for each allele. 

### 1.2.1 Define your pan genome schema based on a set of genomes

Given a set of genomes in FASTA format , chewBBACA offers the option to create a new schema by defining the non-paralogous loci present in all the genomes. The algorithm first defines the CDS of each genome with Prodigal and compares them 

**Command**

`chewBBACA.py CreateSchema -i listGenomes -o OutputFolderName --cpu 4`

**Parameters**

`-i` file containing the path to the list of genomes. One file path (must be full path) to any fasta/multifasta file containing all the complete or draft genomes 

`-o` prefix for the output folder for the schema, chewBBACA ready

`--cpu` Number of CPUs to use

`--bsr` (Optional) Minimum BSR for locus similarity. Default set to 0.6. 


[comment]: <> (Link to explanation of BSR threshold)

`-t` (Optional) taxon to use for prodigal training input


[comment]: <> (Link to prodigal training explanation in Allele call)


`-l` minimum locus length (removes any loci with length equal or less the specified value). Default set to 200nt.

**Outputs:** 

One FASTA file per locus in the `-o`directory created in the dir where the files are found. The FASTA file names are given according the FASTA annotation for each coding sequence. For example the locus with the annotation ` >gi|193804931|gb|AE005672.3|:2864-3112 Streptococcus pneumoniae TIGR4, complete genome` will create a FASTA file named  `gi_193804931_gb_AE005672.3_:2864-3112.fasta`. It will also create the necessary files for the allele call, by creating the directory named short. The contents of this dir is already explained in the folder structure subsection.



[comment]: <> (Explain the pairwise comparison of files)

----------
### 1.2.2 Create a wgMLST schema from a set of FASTA files containing all the annotated CDSs for a given set of genomes. 

The command is the following:**

`CreateSchema.py -i allffnfile.fasta -l 200 --cpu 4`

**Parameters:**

`-i`  Input file with concatenated gene sequences

`-l` minimum locus length (removes any loci with length equal or less the specified value)

`--cpu` (optional) number of cpus to use for BLAST, will work for the latest BLAST releases

`--bsr` (Optional) Minimum BSR for locus similarity. Default at 0.6. 


**Input file definition:**

 `allffnfile.fasta` : a fasta file resulting from concatenating all the FASTA files containing all the loci of the genomes we want to use for creating the wgMLST schema. In Genebank these files usually have the *.fnn*  extension. A commonly used and highly efficient software for bacterial genome annotation, [Prokka](https://github.com/tseemann/prokka), also provides *.ffn* files as output. Another source for bacteria .ffn files is NCBI at ftp://ftp.ncbi.nih.gov/genomes/archive/old_genbank/Bacteria/

**Outputs:** 

One FASTA file per gene in the `schema_seed/`directory that is created in the dir where the files are found. The FASTA file names are the given according the FASTA annotation for each coding sequence. For example the locus with the annotation ` >gi|193804931|gb|AE005672.3|:2864-3112 Streptococcus pneumoniae TIGR4, complete genome` will create the FASTA file named  `gi_193804931_gb_AE005672.3_2864-3112.fasta`. It will also create the necessary files for the allele call, by creating the directory named short. The contents of this dir is already explained in the folder structure subsection.

The script creates a selection of unique loci present in the input file. 

Firstly, it removes CDSs that are contained within larger CDSs (for instance, if the CDSs are identical but are annotated with different start codons) and CDSs smaller than indicated in the `-l` parameter. 

The second step is grouping all the genes by performing BLAST of all genes against each other. Pairwise allele comparisons with Blast Score Ratio (BSR) greater than 0.6 are considered alleles of the same locus and the larger allele is kept in the list.



[comment]: <> (It is the iterative pairwise comparison ? Explain better)

