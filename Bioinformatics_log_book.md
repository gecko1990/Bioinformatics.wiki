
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

```
pwd
/export/data1/projects/rlperez/Pescadero/Metagenomes/Bins_to_analyze

[rafaellp@ocean Genomes]$ ls *.fasta > List_genomes
[rafaellp@ocean Genomes]$ sed -i 's/\.fasta//' List_genomes 

[rafaellp@ocean Annotation]$ for i in `cat ../Genomes/List_genomes` ; do mkdir $i ; done
```



`