### 4. Selecting a cgMLST schema from the wgMLST schema 

[comment]: <> (Repeated from the end of allele callinng?)

**4.1 Detect possible paralog loci**

1. Run the `ParalogPrunning.py.` script using `contigsInfo.txt` output.


	% ParalogPrunning.py -i contigsInfo.txt

`-i` contigsInfo.txt file




* PC -Paralog Count - number of times a CDS on this locus as been found in another locus
* NDC - Non Determined Locus count -  Number of times the alleles the target locus was not exact match to an allele  (EXC) or a new inferred allele (INF). (i.e. locus can be a LNF,LOT, PLOT, NIPL, ASM, ALM). It helps to decide towards excluding the locus if this number is also large.  

The output file `RepeatedLoci.txt`lists only loci where at least one paralogous was found. The file format is the following:

```
gene	PC	NDC
gi_22536185_ref_NC_004116.1_:c2045049-2043157.fasta	1	2
gi_406708523_ref_NC_018646.1_:c1944065-1941807.fasta	1	2

```

In this example the allele call was ran for 3 genomes.
Both locus presented had an exact match or an infered allele for one genome, while 2 genomes had issues or didn't have the locus. The CDS returned for the first locus is present in another locus, while the same happens for the second locus, from which we may clearly infer that a locus is being overrepresented by this two locus, since both are catching the same CDS.


[comment]: <> (**TODO@JAC: Explain better this section. E** WTF ?)




[comment]: <> (Move 4.2 to the Schema evaluation Create new section corresponding to the module)


**4.2 Evaluate wgMLST call quality per genome**

Useful to determine a core genome and remove genomes that may have technical issues. The algorithm description is the following:

1. For each allelic profile generated for a draft genome , let *nl* be the number of loci that are not present in the allelic profile but are present in 95%  or more of the remaining allelic profiles ; Total number of genomes to be considered is recalculated each time any genome is removed by the exclusion threshold.
2. For and exclusion threshold (*et*) remove all allelic profiles that have *nl* > *et*. If no allelic profiles are removed, proceed to Step 4;
3. Return to Step 1.
4. The locus present in all the draft genomes for the remaining allelic profiles, are defined as the cgMLST schema for the exclusion threshold (et)

Usage:


	% chewBBACA.py TestGenomeQuality -i out.txt -n 12 -t 250
	
`-i` raw output file from an allele calling

`-n` maximum number of iterations, each iteration removes a set of genomes over the threshold and recalculates all variables

`-t` maximum threshold, will start at 5 increasing in a step of 5 until t

The output consists in a set of plots per iteration and a removedGenomes.txt file where its informed of which genomes are removed per threshold when it reaches a stable point (no more genomes are removed)

Example of an output can be seen [here] (http://i.imgur.com/jlTV2vg.png) . This examples uses an 
original set of 714 genomes and a scheme of 3266 loci, using a parameter `-n 12`,`-s 5` and `-t 300`.

[comment]: <> (Move from imgur to github? add interactive plotly? USe the tutorial example ?  )

 **4.3 Creating a clean allelic profile for PHYLOViZ** 
 
Clean an alleles.txt raw output file from an allele calling to a PHYLOViZ readable file. Keep the locus with only Exact matches or new alleles found for all genomes.


Basic usage:

	% chewBBACA.py ExtractCgMLST -i rawDataToClean.tsv -o output_folders`
	
`-i` raw output file from an allele calling

`-o` output folder (created by the script if non existant)

`-r` (optional) list of genes to remove, one per line, advised to use the detected overrepresented genes from ParalogPrunning.py

`-g` (optional) list of genomes to remove, one per line, advised to use genomes that perform worst on statistics or use the result from the testGenomeQuality script

[comment]: <> (rawDataToClean.tsv should be the name previously shown as the output)

