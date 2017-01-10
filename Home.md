# chewBBACA: BSR-Based Allele Calling Algorithm

**chewBBACA** stands for "BSR-Based Allele Calling Algorithm". The "chew" part could be thought as "Comprehensive and  Highly Efficient Workflow" but at this point still needs a bit of work to make that claim so we just add "chew" to add extra coolness to the software name. BSR stands for BLAST Score Ratio as proposed by  [Rasko DA et al.](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-6-2) 

chewBBACA is a comprehensive pipeline for the creation and validation of whole genome and core genome MultiLocus Sequence Typing (wg/cgMLST) schemas, providing an allele calling algorithm based on Blast Score Ration that can be run in multiprocessor settings and a set of functions to visualize and validate allele variation in the loci.

This wiki was created with the dual purpose of serving as readme file and tutorial for the software.

Important Notes before starting:

    For chewBBACA, the definition of an allele is that each allele must represent a complete Coding Domain Sequence, with starting codon and stop codon according to the NCBI genetic code table 11. It will automatically exclude any allele which DNA sequence that does not contain start or stop codon and that it's length is not multiple of three. The allele identification is performed using Prodigal 2.6.0 .
    All the referenced lists of files must contain full path for the files.
    Make sure that your fasta files are UNIX format. If they were created in Linux or MacOS systems they should be in the correct format, but if they were created in Windows systems , you should do a a quick conversion using for example dos2unix.



## Tutorial contents 
1. [ Setting up the analysis  ](SetUp)
2. [ wgMLST schema creation  ]  (wgMLSTcreation)
3. [ Allele call using the wgMLST schema  ] (AlleleCalling)
4. [  Defining a cgMLST schema from the wgMLST schema  ] (cgMLSTdefinition)
5. [  Allele calling using the cgMLST schema  ] (cgMLST_AlleleCalling)
