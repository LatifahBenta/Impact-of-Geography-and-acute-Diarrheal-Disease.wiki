The following tools were  used for Bioinformatics analysis;  

1. **SKEWER** -Used for quality assessment  of data and processing paired-end sequences ;adapter reads of quality below a phred of 30 were trimmed ; SKEWER was installed using Conda 

```
conda create -n skewer skewer
``` 
2. **MetaPhlAn2** - Used for Taxonomic assignments. It uses a unique set of clade specific marker genes to profile Taxonomic composition of microbial communities. MetaPhlAn2 was installed using Conda ;

```
conda install -c bioconda metaphlan2
```
3. **ARIBA** - ARIBA is a tool that identifies antibiotic resistance genes by running local assemblies. Here it was used with the MegaRes database. ARIBA was installed using Conda;
```
conda create -n ariba ariba
```
4. **SOAPaligner** -Was used to assemble the trimmed and filtered reads into contigs. SOAPaligner was installed with the command;
```
conda create -n soapaligner soapaligner
```
5. **BWA** - Burrow-Wheeler Aligner (BWA) is a software package for mapping DNA sequences against a large reference genome, such as the human genome. To install BWA using conda;
```
conda create -n bwa bwa
```
6. **Prodigal** - Prodigal (Prokaryotic Dynamic Programming Genefinding Algorithm) is a microbial (bacterial and archaeal) gene finding program. It was here used for gene prediction. To install Prodigal using conda, input;

```
conda create -n prodigal prodigal 
``` 
7. **CD-HIT** -Clusters and compares protein or nucleotide sequences, Was installled using conda;
```
conda create -n cd-hit cd-hit
```
8. **DIAMOND** - It's a sequence aligner for protein and translated DNA searches, designed for high performance analysis of big sequence data.It was used here for gene catalogs annotation.

```
conda create -n diamond diamond
```