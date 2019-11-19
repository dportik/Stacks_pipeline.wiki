## Stacks Pipeline <a name="TOP"></a>

---------------

Welcome to the Stacks Pipeline wiki! Instructions for using the pipeline can be found here. Major steps of the pipeline are outlined below, and the links jump the relevant section for easy navigation.

+ [**Demultiplexing and trimming**](#DT)
+ [**Running Stacks**](#RS)
+ [**Filtering tsv files**](#FTF)
+ [**Converting filtered tsv files**](#CTF)


---------------

### **Demultiplexing and trimming** <a name="DT"></a>

For this step the `Demultiplex_Trim.py` script will be used. 

#### Organizing the sequencing data

This `Demultiplex_Trim.py` script is designed to run on an input directory that contains subdirectories. Each subdirectory should contain a `fastq.gz` sequencer file, and a corresponding barcode file called `barcode.txt`. The organizational structure should look like this:

```
Raw-Data
│
├── S127
│	├── FP5-ATCACG_S127.fastq.gz
│	└── barcode.txt
│
├── S128
│	├── FP5-CGATGT_S128.fastq.gz
│	└── barcode.txt
│
├── S129
│	├── FP5-TGACCA_S129.fastq.gz
│	└── barcode.txt
│
├── S130
│	├── FP5-TTAGGC_S130.fastq.gz
│	└── barcode.txt
```

Here, the input directory `Raw-Data` contains four subdirectories, each of which contains a gzipped fastq file and a barcode text file. 

The barcode file is a tab-delimited text file that contains the barcode sequence in column one, and the sample name in column two:

```
AGTAAG	din_9250
ACTAGG	din_9251
AGCATT	din_9252
GTCTAT	hut_CD15010
GACCAA	hut_CD15012
CATCTC	hut_CFS1504g
TCTTAG	hut_CG15146
CAGATG	hut_CG15148
GGGATA	hut_CG15149
```

#### Running the script



[Back to top](#TOP)

---------------

### **Running Stacks** <a name="RS"></a>



[Back to top](#TOP)

---------------

### **Filtering tsv files** <a name="FTF"></a>



[Back to top](#TOP)

---------------

### **Converting filtered tsv files** <a name="CTF"></a>
