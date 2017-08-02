# chewBBACA: BSR-Based Allele Calling Algorithm

**chewBBACA** stands for "BSR-Based Allele Calling Algorithm". The "chew" part could be thought as "Comprehensive and  Highly Efficient Workflow" but at this point still needs a bit of work to make that claim so we just add "chew" to add extra coolness to the software name. BSR stands for BLAST Score Ratio as proposed by  [Rasko DA et al.](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-6-2) 

chewBBACA is a comprehensive pipeline for the creation and validation of whole genome and core genome MultiLocus Sequence Typing (wg/cgMLST) schemas, providing an allele calling algorithm based on Blast Score Ration that can be run in multiprocessor settings and a set of functions to visualize and evaluate allele variation in the loci.

This wiki was created with the dual purpose of serving as readme file and tutorial for the software.

chewBBACA is currently being developed in python 2.7, and will be updated shortly for python 3.0.

Use [BBACA gitter](https://gitter.im/BBACA/Lobby) for direct chat interaction.

The general workflow of chewBBACA is represented in the following image: 

![pipeline example](http://i.imgur.com/7KYGeav.png)
 
## Tutorial contents 
0. [Setting up the analysis](0.-Setting-up-chewBBACA)
1. [wgMLST schema creation](1.-Schema-Creation)
2. [Allele call using the wgMLST schema](3.-Allele-Calling)
3. [Defining a cgMLST schema from the wgMLST schema](cgMLSTdefinition)
4. [Evaluate your schema](SchemaEval)
