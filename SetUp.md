# 0. Setting up chewBBACA

## 0.1 Installing chewBBACA

To install chewBBACA, simply select the directory where you want it to be installed and use [git](https://git-scm.com/)
 to get the code:

```
 git clone https://github.com/mickaelsilva/chewBBACA.git
``` 

This will create the chewBBACA dir in the present directory with all the needed scripts. 

Whenever you want to update chewBBACA you simply run:  

```
 git pull
```

## 0.2 Software dependencies

You will also need to install all the software dependencies indicated below. 

You may use this _pip_ command to install the python dependencies automatically. Change to chewBBACA folder and run the following command:

```
pip install -r requirements.txt
```

Python dependencies:
* [Python 2.7.13](https://www.python.org/downloads/release/python-2713/)
* [Biopython 1.66 ](http://biopython.org/wiki/Main_Page)
* [HTSeq 0.6.1p1](http://www-huber.embl.de/users/anders/HTSeq/doc/overview.html)

Other dependencies:
* BLAST 2.5.0+ ftp://ftp.ncbi.nih.gov/blast/executables/blast+/2.5.0/
* [Prodigal 2.6.0 ](https://github.com/hyattpd/prodigal/releases/) or above

## 0.3 PATH settings for chewBBACA

All the subdirectories in the chewBBACA dir  must be on the PATH if you want to be able to access the scripts from any dir. Replace the `<install_dir>` with the full path to chewBBACA instalation directory

```
export PATH="<install_dir>/chewBBACA/:$PATH"
export PATH="<install_dir>/chewBBACA/utils/:$PATH"
export PATH="<install_dir>/chewBBACA/allelecall/:$PATH"
export PATH="<install_dir>/chewBBACA/createschema/:$PATH"
export PATH="<install_dir>/SchemaEvaluator/:$PATH"
```

## 0.4 Folder structure

*This step is optional and is presented here for users without much experience in running scripts.*
We suggest that  for each analysis for a given schema, chewBBACA should be run in a directory (chewbacca_wrkDIR) containing the following directory structure: 
```
    .../chewbacca_wrkDIR/
    .../chewbacca_wrkDIR/genomes 
    .../chewbacca_wrkDIR/schema
```
the `.../chewbacca_wrkDIR/genomes` dir will contain the FASTA files with the genomes to be analysed (complete or draft genomes).
In `.../chewbacca_wrkDIR/schema ` will contain a FASTA file with all the alleles for each locus. This directory will also contain a subdir named ` .../chewbacca_wrkDIR/schema/short ` with a FASTA file with the more divergent alleles of each locus to be used in the BLAST step of the allele call.

[comment]: <> (Explain prototypes in the previous section)

 These files will be named "< gene >_short.fasta" with < gene > matching the filenames in `.../chewbacca_wrkDIR/schema`. All auxiliary temporary files will be contained in the `.../chewbacca_wrkDIR/schema ` on the folder "temp".

## 0.5 Other important notes 

 - All the referenced lists of files *must contain full path* for the files.
 - Make sure that your fasta files are UNIX format. If they were created in Linux or MacOS systems they should be in the correct format, but if they were created in Windows systems , you should do a a quick conversion using for example [dos2unix](http://linuxcommand.org/man_pages/dos2unix1.html).
