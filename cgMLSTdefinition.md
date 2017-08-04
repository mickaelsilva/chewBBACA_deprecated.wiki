### 3. Selecting a cgMLST schema from the wgMLST schema 


[comment]: <> (Move 4.1 to the Schema evaluation Create new section corresponding to the module)


**3.1 Evaluate wgMLST call quality per genome**

It is useful to determine a core genome and remove genomes that may have technical issues. The algorithm description is the following:

1. For each allelic profile generated for a draft genome, let *nl* be the number of loci that are not present in the allelic profile but are present in 95%  or more of the remaining allelic profiles; The total number of genomes to be considered is recalculated each time any genome is removed by the exclusion threshold.
2. For an exclusion threshold (*et*) remove all allelic profiles that have *nl* > *et*. If no allelic profiles are removed, proceed to Step 4;
3. Return to Step 1.
4. The locus present in all the draft genomes for the remaining allelic profiles, are defined as the cgMLST schema for the exclusion threshold (et)

Usage:


	% chewBBACA.py TestGenomeQuality -i out.txt -n 12 -t 250
	
`-i` raw output file from an allele calling

`-n` maximum number of iterations, each iteration removes a set of genomes over the threshold and recalculates all variables

`-t` maximum threshold, will start at 5 increasing in a step of 5 until t

The output consists of a set of plots per iteration and a removedGenomes.txt file with the information of which genomes were removed per threshold when it reaches a stable point (no more genomes are removed)

Example of an output can be seen [here](http://i.imgur.com/jlTV2vg.png) . This examples use an 
original set of 714 genomes and a scheme of 3266 loci, using a parameter `-n 12`,`-s 5` and `-t 300`.

[comment]: <> (Move from imgur to github? add interactive plotly? USe the tutorial example ?  )

 **3.2 Creating a clean allelic profile for PHYLOViZ** 
 
Clean an alleles.txt raw output file from an allele calling to a PHYLOViZ readable file. Keep the locus with only Exact matches or new alleles found for all genomes.


Basic usage:

	% chewBBACA.py ExtractCgMLST -i rawDataToClean.tsv -o output_folders`
	
`-i` raw output file from an allele calling

`-o` output folder (created by the script if non existant)

`-r` (optional) list of genes to remove, one per line, it is advisable to use to use the detected overrepresented genes from ParalogPrunning.py

`-g` (optional) list of genomes to remove, one per line, it is advisable to use to use genomes that perform worst on statistics or use the result from the testGenomeQuality script

`-p` (optional) minimum percentage of loci presence (e.g 0.95 to get a matrix with the loci that are present in at least 95% of the genomes)

[comment]: <> (rawDataToClean.tsv should be the name previously shown as the output)

