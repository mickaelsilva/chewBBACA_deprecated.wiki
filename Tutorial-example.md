**Schema creation** was performed using the 32 Streptococcus Agalactiae complete genomes available at NCBI, resulting in a wgMLST schema of 3129 loci.

`/home/user/chewBBACA/createschema/PPanGen.py -i listcgenomes.txt --cpu 6 -o schema_seed -t Streptococcus_Agalactiae`

**Alleles were called** for the 32 genomes using the wgMLST schema and results were analysed. Paralog detection returned a set of 25 loci that were removed from further analysis. A set of 1136 loci were found to be present in all the analyzed complete genomes, while 1266 loci were present in at least 95%.

All other assemblies submitted as Streptococcus Agalactiae on NCBI were downloaded ( 03-08-2016 ) and analyzed with [MLST](https://github.com/tseemann/mlst) in order to exclude possible mislabeled samples as Streptococcus Agalactiae. A total of 682 genomes were downloaded being two detected as being a different species/contamination and removed from the analysis. Allele call was performed on the remaining 680 genomes using the 1266 loci for schema validation. Paralog detection found no paralog loci.
