**Metaphlan2**

Metaphlan2 is a computational tool for profiling the composition of microbial communities from **shotgun sequencing data** projects and not 16s  with species level.

MetaPhlAn2 relies on ~1M [unique clade-specific marker genes](https://www.dropbox.com/s/nhhx7i7glwdahru/mpa_v20_m200_marker_info.txt.bz2?dl=1) identified from ~17,000 reference genomes (~13,500 bacterial and archaeal, ~3,500 viral, and ~110 eukaryotic), allowing:

*     accurate estimation of organismal relative abundance;
*     species-level resolution for bacteria, archaea, eukaryotes and viruses;
*     strain identification and tracking
*     orders of magnitude speedups compared to existing methods.

*     metagenomic strain-level population genomics
 
Details on how to download Metaphlan2 can be found in the folder **tools.md**

The following codes were used to run Metaphlan2 once in the Metaphlan environment

```
metaphlan2 metagenome.fastq SRR10084762_1.fastq >file 0.txt

```
This code could not work as all the flags necessary to run Metaphlan2 had not been included in the line of code.

To find the correct usage and flags used to run Metaphlan we used the following  line of code

```
Metaphlan -h

```
This helped us to modify our line of code to 

 


