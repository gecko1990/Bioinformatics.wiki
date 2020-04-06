
## Useful commands

### Using the buffer memory from sed

We have the following file:

```
grep ">" -m5 PROKKA_04032020.faa
>IAGIMNNI_00001 hypothetical protein
>IAGIMNNI_00002 hypothetical protein
>IAGIMNNI_00003 hypothetical protein
>IAGIMNNI_00004 DNA double-strand break repair Rad50 ATPase
>IAGIMNNI_00005 (R)-citramalate synthase CimA
``` 

We want to obtain the following structure:
```
IAGIMNNI_00001,IAGIMNNI
IAGIMNNI_00002,IAGIMNNI
IAGIMNNI_00003,IAGIMNNI
IAGIMNNI_00004,IAGIMNNI
IAGIMNNI_00005,IAGIMNNI`
```
For that we do the following command

```
(prokka) [rafaellp@ocean Prokka]$ grep -m5 '>' ../Prokka/*.faa | sed 's/\(>.*\)\(_[0-9]*\)\( .*\)/\1\2,\1/' | sed 's/>//g'  
IAGIMNNI_00001,IAGIMNNI
IAGIMNNI_00002,IAGIMNNI
IAGIMNNI_00003,IAGIMNNI
IAGIMNNI_00004,IAGIMNNI
IAGIMNNI_00005,IAGIMNNI
```

From the second `sed` we have the following explanation

`s/` # substitute
`\(>.*\)` # indicates the fist buffer memory. You indicate with `\(YOUR CONTENT)`. In our case is > and everything after that
`\(_[0-9]*\)` # indicates the second buffer memory. sed can have until 9
`\( .*\)` # third buffer expression
`/\1\2,\1/' #how substitution works: First the first buffer memory `\1` , then the 2nd one `\2` , then a `,` and finally the first one again `\1`

## Logbook

### 03.04.2020 

Annotation of Pescadero bins

```
pwd
/export/data1/projects/rlperez/Pescadero/Metagenomes/Bins_to_analyze

[rafaellp@ocean Genomes]$ ls *.fasta > List_genomes
[rafaellp@ocean Genomes]$ sed -i 's/\.fasta//' List_genomes 

[rafaellp@ocean Annotation]$ for i in `cat ../Genomes/List_genomes` ; do mkdir $i ; done
```

I need first to have some databases prepared like COGs. Download COGsoft from [here](https://sourceforge.net/projects/cogtriangles/) and the [COG database](https://www.ncbi.nlm.nih.gov/COG/).

For the COG database some processing is required

```
(prokka) [rafaellp@ocean COG2014]$ pwd
/export/data1/projects/rlperez/Resources/database/COG2014

(prokka) [rafaellp@ocean Blast_database]$ makeblastdb -in ../prot2003-2014.fa -dbtype prot -out COG_blast_db -parse_seqids

Building a new DB, current time: 04/03/2020 09:12:15
New DB name:   /export/data1/projects/rlperez/Resources/database/COG2014/Blast_database/COG_blast_db
New DB title:  ../prot2003-2014.fa
Sequence type: Protein
Keep MBits: T
Maximum file size: 1000000000B
Adding sequences from FASTA; added 1785722 sequences in 138.585 seconds.
(prokka) [rafaellp@ocean Blast_database]$ ls
COG_blast_db.phr  COG_blast_db.pin  COG_blast_db.pnd  COG_blast_db.pni  COG_blast_db.pog  COG_blast_db.psd  COG_blast_db.psi  COG_blast_db.psq

(prokka) [rafaellp@ocean COG2014]$ cut -d ',' -f-1,-2 cog2003-2014.csv > cog2003-2014_only_names.csv


```

After that I run the following [script](https://github.com/gecko1990/Bioinformatics/commit/f2ada4ad0c766307d71ec06366e994e961981d17#diff-b30607f32716cf008d74d1195bd65a1d)

The script worked well except the COG part. I discovered that with the prokka environment the blast version is 2.9.0+ and we need a lower one. Therefore I modify to get a lower version blast/2.2.29+. Script is now [updated](https://github.com/gecko1990/Bioinformatics/blob/master/Code_annotation_bin_bact)


`