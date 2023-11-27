Raw data for this project was saved under https://www.ncbi.nlm.nih.gov/bioproject/PRJNA564397;

The script that we used to download the sequences was; 

```

#!/bin/bash
for V in SRR26643494 SRR26643502 SRR10084757 ; do
echo "starting Download"
prefetch $V 
fasterq-dump $V
echo "Downloaded"
done

```