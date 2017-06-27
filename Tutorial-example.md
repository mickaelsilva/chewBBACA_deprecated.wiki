[comment]: <> (Create chewbbaca-tutorial git)


## Schema creation 
was performed using the **32** _Streptococcus agalactiae_ complete genomes available at NCBI,
 resulting in a wgMLST schema of **3129 loci**.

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

`/home/user/chewBBACA/utils/ParalogPrunning.py -i ./results/results_20170207T144644/results_contigsInfo.tsv`
 
returned a set of 25 loci that were removed from further analysis.

`/home/user/chewBBACA/utils/RemoveGenes.py -i results_alleles.txt -g listGenes2Remove.txt -o alleleCallMatrix.tsv`

 
A set of **1136** loci were found to be present in all the analyzed complete genomes, while **1266** loci were present in at least 95%.

`/home/user/chewBBACA/utils/TestGenomeQuality.py -i alleleCallMatrix.tsv -n 13 -t 200 -s 5`

![Genome quality testing of complete genomes](http://i.imgur.com/jyIkTfU.png)


## Enriching the dataset analysis
with other assemblies submitted as **Streptococcus Agalactiae** on NCBI were downloaded ( 03-08-2016 ) 
and analyzed with [MLST](https://github.com/tseemann/mlst) in order to exclude possible mislabeled 
samples as Streptococcus Agalactiae. A total of **682 genomes** were downloaded being two detected 
as being a different species/contamination and removed from the analysis. 
Allele call was performed on the remaining 680 genomes using the **1266 loci** for schema validation. Paralog detection found no paralog loci.


```/home/user/chewBBACA/allelecall/BBACA.py -i listgenomes.txt -g listgenes.txt -o results --cpu 6 -t Streptococcus_Agalactiae```

Run on intel core i7 with:

    Starting Script at : 10:23:05-02/03/2017
    Finished Script at : 12:24:35-02/03/2017
    number of genomes: 680
    number of loci: 1266
    used this number of cpus: 6
    used a bsr of : 0.6

The matrix with the cgMLST alleles called for the complete genomes was extracted (from the wgMLST matrix) to concatenate with the allele matrix result, for further analysis


```/home/user/chewBBACA/utils/Extract_cgAlleles.py -i alleleCallMatrix.tsv -o cgMLST.tsv```


While the presence of locus in 95% of genomes remains constant at around **1200** loci,considering all 
or most of the genomes (90%<x<100%), the number of loci present in all genomes is very low (36) and presents some variation when some specific genomes are removed from the analysis.

`/home/user/chewBBACA/utils/TestGenomeQuality.py -i Concatenated_AlleleCallMatrix.tsv -n 13 -t 300 -s 5`

![Genome quality testing of all genomes](http://i.imgur.com/jlTV2vg.png)

We selected the results at threshold 25 for further analysis as it presented a significant
 loci presence in 95% of genomes change (+50 loci) and an acceptable loci 
 presence in all considered genomes (650 genomes/439 loci). 

`/home/user/chewBBACA/utils/Extract_cgAlleles.py -i Concatenated_AlleleCallMatrix.tsv -o cgMLST_25.tsv -g RemovedGenomes_25.txt`

## Minimum Spanning Tree
cgMLST_25.tsv was uploaded to Phyloviz online and can be accessed [here](https://online.phyloviz.net/main/dataset/share/cfab1610a3ca3a80cf9c139e436ce741fc5fa29dcc5aeb39880254918f434343fa72f1274af2f7d60c332be5e6c052d4e23a5b5daa60c02e6cd7ecb26f4e746b8a78ee5882f1a65b586967bc014243503fa981458bd5bfb9cf0f145ab41656ad)


## Genome Quality analysis
Since no quality control was previously performed, it is possible that some assemblies 
here included were of lower quality. A general analysis on the assemblies show a N50 
variation that ranges from 8055 to over 2.2M, while the number of contigs ranges between 
1 and 553 per sample. These results made us more suspicious on how the quality of the 
genomes may had affected the allele call results and consequently the severe drop on 
locus present in all genomes.  

As stated previously, in order to obtain a considerable comparable cgMLST profile, 
some genomes had to be removed (62) since they presented more missing data than others. 
In order to assess the possible reason of their poor allele call performance, two plots 
were built. The removed genomes were then highlighted and dashed lines linking the same 
genomes annotations. 

The first plot representing the total number of bp on contigs with a size over 
10k bp and the N50 of all assemblies, sorted by decreasing values

![Genome Analysis](http://i.imgur.com/I0fNqtd.png)

The second plot representing the total number of contigs and the number of 
contigs over 10k bp

![Genome Analysis 2](http://i.imgur.com/fabxi0Z.png)

At first sight, most of the removed genomes (57) were located on the lower number of 
bp/N50 (fig.2) and the higher number of contigs (fig.3)

The remaining 5 genomes were individually checked :
 
    1- GCA_000186445.1 - 21 contigs but only 1 is above 10k (Scaffold with lot of N ,134 real contigs)
    2- GCA_000221325.2 - NCBI curated it out of RefSeq for having a genome length too large
    3- GCA_000427055.1 - NCBI curated it out of RefSeq for having many frameshifted proteins
    4- GCA_000289455.1 - No ST found...
    5- GCA_000288835.1 - NCBI curated it out of RefSeq for having many frameshifted proteins

