# chewBBACA: BSR-Based Allele Calling Algorithm

**chewBBACA** stands for "BSR-Based Allele Calling Algorithm". The "chew" part could be thought as "Comprehensive and  Highly Efficient Workflow" but at this point still needs a bit of work to make that claim so we just add "chew" to add extra coolness to the software name. BSR stands for BLAST Score Ratio as proposed by  [Rasko DA et al.](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-6-2) 

chewBBACA is a comprehensive pipeline for the creation and validation of whole genome and core genome MultiLocus Sequence Typing (wg/cgMLST) schemas, providing an allele calling algorithm based on Blast Score Ration that can be run in multiprocessor settings and a set of functions to visualize and validate allele variation in the loci.

This page was created with the dual purpose of serving as readme file and tutorial for the software.

## Tutorial contents
 * 
1. [ Setting up the analysis  ](SetUp)
2. [ wgMLST schema creation  ]  (wgMLSTcreation)
3. [ Allele call using the wgMLST schema  ] (AlleleCalling)
4. [  Defining a cgMLST schema from the wgMLST schema  ] (cgMLSTdefinition)
5. [  Validating the cgMLST schema   ] (cgMLSTvalidation)
6. [  Allele calling using the cgMLST schema  ] (cgMLST_AlleleCalling)
