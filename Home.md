# chewBBACA: BSR-Based Allele Calling Algorithm

**chewBBACA** stands for "BSR-Based Allele Calling Algorithm". The "chew" part could be thought as "Comprehensive and  Highly Efficient Workflow" but at this point still needs a bit of work to make that claim so we just add "chew" to add extra coolness to the software name. BSR stands for BLAST Score Ratio as proposed by  [Rasko DA et al.](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-6-2) 


chewBBACA is a comprehensive pipeline for the creation and validation of whole genome and core genome MultiLocus Sequence Typing (wg/cgMLST) schemas, providing an allele calling algorithm based on Blast Score Ration that can be run in multiprocessor settings and a set of functions to visualize and evaluate allele variation in the loci.

This wiki was created with the dual purpose of serving as readme file and tutorial for the software.

chewBBACA is currently being developed in python 2.7, and will be updated shortly for python 3.0.

Use [BBACA gitter](https://gitter.im/BBACA/Lobby) for direct chat interaction.

**Important Notes before starting:**

 - For **chewBBACA**, the definition of an allele is that each allele
   must represent a complete Coding DNA Sequence, with start and stop codon according to the [NCBI genetic code table 11](http://www.ncbi.nlm.nih.gov/Taxonomy/Utils/wprintgc.cgi).  It will automatically exclude any allele for which the DNA sequence does not contain start or stop codons and for which the length is not multiple of three. The CDS identification is performed using [Prodigal 2.6.0 ](https://github.com/hyattpd/prodigal/releases/). 
 - All the referenced lists of files *must contain full path* for the files.
 - Make sure that your fasta files are UNIX format. If they were created in Linux or MacOS systems they should be in the correct format, but if they were created in Windows systems , you should do a a quick conversion using for example [dos2unix](http://linuxcommand.org/man_pages/dos2unix1.html).

## Tutorial contents 
1. [Setting up the analysis](SetUp)
2. [wgMLST schema creation](wgMLSTcreation)
3. [Allele call using the wgMLST schema](AlleleCalling)
4. [Defining a cgMLST schema from the wgMLST schema](cgMLSTdefinition)
5. [Evaluate your schema](SchemaEval)
