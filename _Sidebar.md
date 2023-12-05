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
```
metaphlan fastqs/SRR10084755_1.fastq --nproc 18 --force_download --input_type fastq > profiled_metagenome.txt
 
```
This gave us the following error

```
Downloading MetaPhlAn database
Please note due to the size this might take a few minutes

\Downloading and uncompressing indexes

File /home/administrator/miniconda3/envs/Metaphlan/lib/python3.10/site-packages/metaphlan/metaphlan_databases/mpa_vOct22_CHOCOPhlAnSGB_202212_bt2.tar already present!

Downloading http://cmprod1.cibio.unitn.it/biobakery4/metaphlan_databases/bowtie2_indexes/mpa_vOct22_CHOCOPhlAnSGB_202212_bt2.md5
Downloading file of size: 0.00 MB
MD5 checksums do not correspond! If this happens again, you should remove the database files and rerun MetaPhlAn so they are re-downloaded
 ```
This meant that there was an issue in downloading the databases that Metaphlan would use to check our data against for taxanomic assignments.

This could have been brought about by network issues.
 


