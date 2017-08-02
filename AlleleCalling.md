# 3.  Allele calling 

## 3.1. What is an allele? 


 
[comment]: <> (Add subtitles )

## 3.1. Performing the Allele Call 

Having defined the wgMLST schema with one allele per locus, we can proceed to use it to call alleles on the target genomes.  The command is the following:

	% chewBBACA.py Allelecall -i genomes/ -g genes/ -o Results --cpu 3 

**Parameters**

`-i` Folder containing the genomes. Alternatively a file containing the path to the list of genomes. One file path (must be full path) to any FASTA/multiFASTA file containing all the complete or draft genomes you want to call alleles for.

`-g` Folder containing the genes to call. file containing the path to the list of alleles

[comment]: <> (File ?? )

`-o` prefix for the output files. ID for the allele call run

[comment]: <> (ID for the allele call run ? Output directory name ) 

`--cpu` Number of CPUs to use

`-v`,`--verbose`  verbose mode (optional). Provides more output of the run.

`-b` blastp full path (optional). In case of using a slurm system with an outdated version of BLAST it may be difficult to install a different version. Use this option to provide the full path of the appropriate blastp executable to be used.

`--bsr` BSR minimum value (optional). Default value is 0.6.

[comment]: <> (for allele identification . Link to BSR explanation below ) 

`--fc` Force continue (optional). Resume mode usually works with a question being prompted to the user to which the user must answer. Sometimes this may prevent the user to use the resume leaving the program waiting for the answer, using --fc the program will force the resuming with no prompting.

`--fr` Force reset (optional). Resume mode usually works with a question being prompted to the user to which the user must answer. Sometimes this may prevent the user to use the resume leaving the program waiting for the answer, using --fr the program will force the restart with no prompting.

[comment]: <> (correct the sentence) 

`-t` (Optional) taxon to use for prodigal training input

[comment]: <> (Link to prodigal part) 


Using a slurm HPC (single node only) using srun command  

`srun -c 62 --mem 50G chewBBACA.py Allelecall -i listgenomes.txt -g listgenes.txt -o OutPrefix --cpu 62`

**Note:** If by some reason the process is interrupted (server crash, etc), running the command line with the same inputs  will display the option to resume the allele call picking up where the software left off and avoiding losing computing time.   

[comment]: <> (Simplify and find new place for this sentence) 



**Outputs files**:
```
./< outPrefix >_< datestamp>/< outPrefix >_statistics.txt
./< outPrefix >_< datestamp>/< outPrefix >_contigsInfo.txt
./< outPrefix >_< datestamp>/< outPrefix >_Alleles.txt 
./< outPrefix >_< datestamp>/logging_info.txt 
./< outPrefix >_< datestamp>/RepeatedLoci.txt
```

[comment]: <> (Date stamp or output dir selected? What happens with resume?  ) 


An abridged example `./< outPrefix >_< datestamp>/< outPrefix >_statistics.txt` file:

```
Stats:	EXC	INF	LNF	PLOT	NIPL	ALM	ASM
NC_017162.fna	892	2319	1909	0	104	5	37	
NC_011586.fna	1563	1697	1809	0	116	6	75	
```

The column headers stand for:
* EXC - allele has exact match (100% identity) in the list of previously identified alleles
* INF - inferred allele with prodigal

[comment]: <> (Expand this explanation: Add figure ) 


* LNF - locus not found 

[comment]: <> (BSR below threshold ) 

* PLOT - possible locus on the tip of a contig (partial match)
![PLOT example](http://i.imgur.com/oiynNoK.png)

[comment]: <> (Expand this explanation: Add figure ) 

* NIPH - Non-informative paralogous hit . Two or more BLAST matches with BSR>0.6 for the protein. This is taken to indicate that the locus could have paralogous copies in the genomes and should be removed from the analysis due to the potential presence of multiple alleles in the same genome. These may represent multiple copies of the same gene in the genome (for instance, occurring when there are multiple copies of the same mobile genetic element - MGE - in the genome - see NIPHEM). A high number of NIPH may also indicate a poorly assembled genome, with a high number of smaller contigs.

* NIPHEM - same as NIPH but with exact matches.
![NIPH example](http://i.imgur.com/AMpqkdt.png)

* ALM - allele 20% larger than locus size mode (match CDS length> locus mode length + locus mode length * 0.2) to the currently identified set of alleles for a given locus
* ASM - allele 20% smaller than locus size mode (match CDS length < locus mode length - locus mode length * 0.2) to the currently identified set of alleles for a given locus
![ALM ASM example](http://i.imgur.com/l1MDyEz.png)

[comment]: <> (Expand this explanation: Add figure add explanation below . Can we change this threshold?) 

The ALM and ASM impose a size variation limit since in the majority of loci the allele lengths are quite conserved. However, some loci can have larger variation in allele length and those should can be manually curated.


An abridged example of an output file for `< outPrefix >_< datestamp>/< outPrefix >_Alleles.txt`  with only two loci:

```
FILE	gi_126640115_ref_NC_009085.1_:1032446-1033294.fasta	gi_126640115_ref_NC_009085.1_:103903-104649.fasta	
NC_017162.fna	INF-2	LNF
NC_011586.fna	INF-3	2
NC_011595.fna	3	LNF
NC_011599.fna	1	1
```

The first column has the filename for which the allele call was performed. The table headers have the filenames of files where the alleles are stored for each loci. 

[comment]: <> (**TODO @JAC** : explain output result check new data added to last lines and make it congruent with results below )
 
An abridged example of an output file for `< outPrefix >_< datestamp>/< outPrefix >_contigsInfo.txt`  with only two loci:

```
FILE	gi_126640115_ref_NC_009085.1_:1032446-1033294.fasta	gi_126640115_ref_NC_009085.1_:103903-104649.fasta	
NC_017162.fna	gi|384129960|ref|NC_017162.1|&967461-968292&+	LNF
NC_011586.fna	gi|213155370|ref|NC_011586.1|&997690-998521&+	LNF
NC_011595.fna	gi|215481761|ref|NC_011595.1|&2897154-2897985&-	LNF
```

[comment]: <> (**TODO @JAC** : explain output result )

An abridged example of an output file for `< outPrefix >_< datestamp>/RepeatedLoci.txt` :

```
gene	PC	NDC  
gi_126640115_ref_NC_009085.1_:1032446-1033294.fasta	1	0  
gi_126640115_ref_NC_009085.1_:103903-104649.fasta	1	0  
```

[comment]: <> (**TODO @JAC** : explain output result )

The column headers stand for:
* PC -Paralog Count - number of times a CDS on this locus as been found in another locus
* NDC - Non-Determined Locus count -  Number of times the alleles the target locus was not exact match to an allele  (EXC) or a new inferred allele (INF). (i.e. locus can be a LNF, PLOT, NIPH, ASM, ALM). It helps to decide towards excluding the locus if this number is also large.  

![PARALOG example](http://i.imgur.com/y7tmOlE.png)

[comment]: <> (EXplain better. Maybe a figure?  )
