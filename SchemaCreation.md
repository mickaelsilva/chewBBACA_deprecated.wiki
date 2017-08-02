# 1. Schema Creation

## 1.1 What is a Schema and how is it defined

A Schema is a pre-defined set of loci that is used in MLST analyses. Traditional MLST schemas relied in 7 locus that were fragments of housekeeping genes and each locus was defined by a pair of primers and a target DNA sequence.

In wg/cgMLST analyses schemas are set of loci that are:
 * present in the majority of strains , typically 95% of the strains analysed for the Schema creation, for core genome (cg) MLST Schemas. The 5% of loci that aren't identified in all of the strains can be due to sequencing coverage problems or assembly or other related issues due to the use of draft genome assemblies  
 * present in any analysed strain for the schema creation, for pan genome /whole genome (pg/wg) MLST schemas 
 * present in less than 95% of the strains, for accessory genome (ag) MLST schemas

It is important to consider that these definitions are always operational in nature, in the sense that the analyses are performed on a limited part of the biological diversity of a given species or genus and are always dependent on definitions of thresholds.  

In cg/wg/pg/ag MLST schemas, contrary to MLST schemas, each loci correspond to a Coding Sequences (CDS). 
Depending on the allele calling algorithm, the alleles for a given loci can be coding sequences or best matches to existing sequence without enforcing the need for the allele to be a coding sequence. 
Some allele calling algorithms test if the best match to the reference alleles is a CDS by verifying if there is a start or stop codon. 

In **chewBBACA**, Schemes are composed by loci and all the alleles of the given loci defined as CDS by the [Prodigal Software](http://prodigal.ornl.gov/). This adds a extra layer of confirmation of which is the most probable coding sequence for each allele. 

### 1.2 Create your wgMLST schema

Given a set of genomes in FASTA format , chewBBACA offers the option to create a new schema by defining the non-paralogous loci present in all the genomes. 

The algorithm first defines the CDS of each genome with Prodigal. 
Then all the CDSs in the genomes are compared in a pairwise fashion, resulting in a single file containing the distinct CDSs identified in both genomes. 
 The first step in each pairwise comparison is the removal of CDSs that are contained within larger CDSs, which is the case if the CDS are identical but are annotated with different start codons. Then the algorithm  removes all CDSs with less base pairs than indicated in the `-l` parameter.
 The next step is grouping all the genes by performing BLASTP of all genes against each other and calculating the Blast Score Ration (BSR).  Pairwise allele comparisons with Blast Score Ratio _BSR_ greater than 0.6 are considered alleles of the same locus and the larger allele (in bp) is kept in the list. 

This overall procedure is similar to the [Allele Calling](AlleleCalling) procedure. The resulting lists for each pair of genomes are also compared in pairwise fashion until a single list is returned containing the defined loci for the wgMLST schema.

**Command**

`chewBBACA.py CreateSchema -i genomesFolder/ -o OutputFolderName --cpu 4`

**Parameters**

`-i` folder containing the genomes (alternative : list of genomes with full path, one per line.)

`-o` prefix for the output folder for the schema, chewBBACA ready

`--cpu` Number of CPUs to use

`--bsr` (Optional) Minimum BSR for locus similarity. Default set to 0.6. More information on this choice of threshold is available at the [Allele Calling](AlleleCalling) section

`-t` (Optional) taxon to use for prodigal training input

`-l`(Optional)  minimum locus length (removes any loci with length equal or less the specified value). Default set to 200nt.

**Outputs:** 

One FASTA file per locus in the `-o`directory created in the dir where the files are found. 
The FASTA file names are given according the FASTA annotation for each coding sequence. For example the locus with the annotation ` >gi|193804931|gb|AE005672.3|:2864-3112 Streptococcus pneumoniae TIGR4, complete genome` will create a FASTA file named  `gi_193804931_gb_AE005672.3_:2864-3112.fasta`. It will also create the necessary files for the allele call, by creating the directory named `short`. The contents of this dir is already explained in the folder structure subsection.

### 1.3 Performing Allele Calling to curate the schema

The next step of the wgMLST schema definition is to further validate it by performing allele calling with it and the same genomes used for schema creation. 

More details on how to perform this can be found in the [Allele Calling](AlleleCalling) section. 

The allele call is essential because some paralogous loci can still be present on the schema. When the allele calling algorithm is run, it detects if a CDS on the genome under analysis matches more than one loci in the schema, indicating that those loci might be paralogous. The Allele call then outputs a list of such loci to be removed from the wgMLST schema or to be further analysed. 

Every time an allele call is performed with novel genomes there is the possibility that some loci are revealed to be paralogous in the schema, but tests made so far on several bacterial species (Data not shown) revealed that after 500 diverse strains or more analysed, no novel paralogous loci are detected. 

### 1.4 Evaluating the wgMLST schema

After the allele call the schema can be evaluated using the (Schema Evaluation)[SchemaEval] module 
