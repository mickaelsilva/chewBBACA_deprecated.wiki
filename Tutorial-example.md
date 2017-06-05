## Schema creation 
was performed using the **32** Streptococcus Agalactiae complete genomes available at NCBI, resulting in a wgMLST schema of **3129 loci**.

`/home/user/chewBBACA/createschema/PPanGen.py -i listcgenomes.txt --cpu 6 -o schema_seed -t Streptococcus_Agalactiae`

Run on intel core i7 with:

    Starting Script at : 13:50:57-09/02/2017
    Finished Script at : 14:07:09-09/02/2017

## Alleles were called
for the **32** genomes using the wgMLST schema and results were analysed. 

```/home/user/chewBBACA/allelecall/BBACA.py -i listgenomes.txt -g listgenes.txt -o results --cpu 6 -t Streptococcus_Agalactiae```

Run on intel core i7 with:
    
    Starting Script at : 09:13:39-02/03/2017  
    Finished Script at : 09:42:39-02/03/2017  
    number of genomes: 32  
    number of loci: 3129  
    used this number of cpus: 6  
    used a bsr of : 0.6  

## Paralog detection 

`/home/user/chewBBACA/utils/ParalogPrunning.py -i ./results/results_20170207T144644/results_contigsInfo.txt`
 
returned a set of 25 loci that were removed from further analysis.

`/home/user/chewBBACA/utils/RemoveGenes.py -i results_alleles.txt -g listGenes2Remove.txt`

 
A set of **1136** loci were found to be present in all the analyzed complete genomes, while **1266** loci were present in at least 95%.

`/home/user/chewBBACA/utils/TestGenomeQuality.py -i alleleCallMatrix.tsv -n 13 -t 200 -s 5`

![Genome quality testing of complete genomes](http://i.imgur.com/jyIkTfU.png)


All other assemblies submitted as **Streptococcus Agalactiae** on NCBI were downloaded ( 03-08-2016 ) and analyzed with [MLST](https://github.com/tseemann/mlst) in order to exclude possible mislabeled samples as Streptococcus Agalactiae. A total of 682 genomes were downloaded being two detected as being a different species/contamination and removed from the analysis. Allele call was performed on the remaining 680 genomes using the 1266 loci for schema validation. Paralog detection found no paralog loci.


```/home/user/chewBBACA/allelecall/BBACA.py -i listgenomes.txt -g listgenes.txt -o results --cpu 6 -t Streptococcus_Agalactiae```

Run on intel core i7 with:

    Starting Script at : 10:23:05-02/03/2017
    Finished Script at : 12:24:35-02/03/2017
    number of genomes: 680
    number of loci: 1266
    used this number of cpus: 6
    used a bsr of : 0.6

asd
