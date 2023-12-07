MOCAT2 is a package for analysing Metagenomic datasets.Developed at EMBL.

It supports illumina single and paired end reads in raw FastQ format.

Using MOCAT2 you can generate taxonomic and functional profiles, as well as assemble reads and predict genes in assembled sequences.

More about MOCAT can be found on this link and how to download it. [MOCAT2](https://mocat.embl.de/download.html).

When setting up MOCAT2, we used this code 
```
perl setup.MOCAT2.pl 

```
which gave us error

```
=================================================================================
                  MOCAT - Metagenomics Analysis Toolkit                 v 2.1.3
 by Jens Roat Kultima, Luis Pedro Coelho, Shinichi Sunagawa @ Bork Group, EMBL
=================================================================================
ERROR & EXIT: This file must be executed from the MOCAT base directory
In this directory there should exist the /src, /bin, /data, /lib directories for MOCAT.
 ````
This was because we had gotten the script setupMOCAT2.pl from the MOCAT2 github page and pasted it on our terminal instead of getting it from the already downloaded MOCAT file.

We then had to get into the MOCAT2 directory downloaded and run the following code

```
$ perl setup.MOCAT.pl

```
Which was able to set up MOCAT2 

To run MOCAT we used the following code
```
$ MOCAT.pl

```
