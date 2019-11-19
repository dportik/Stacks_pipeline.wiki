## Stacks Pipeline <a name="TOP"></a>

---------------

Welcome to the Stacks Pipeline wiki! Instructions for using the pipeline can be found here. Major steps of the pipeline are outlined below, and the links jump the relevant section for easy navigation.

+ [**Demultiplexing and trimming**](#DT)
+ [**Running Stacks**](#RS)
+ [**Filtering tsv files**](#FTF)
+ [**Converting filtered tsv files**](#CTF)


---------------

## **Demultiplexing and trimming** <a name="DT"></a>

For this step the `Demultiplex_Trim.py` script will be used. The script will perform the following tasks in order:

+ Trim bases from the front of reads in fastq.gz files to remove unique molecular identifiers (UMIs). The length of the UMI is specified by the user. The `fastx_trimmer` program is used to trim bases. **This step is optional.**
+ Demultiplex all fastq.gz files using user-supplied barcode files and the `process_radtags` module of Stacks v2.4.
+ Trim bases from the front of reads in the demultiplexed fastq files to remove RAD cutsites. The length of the cutsites is specified by the user. The `fastx_trimmer` program is used to trim bases. 
+ All demultiplexed and trimmed fastq files are moved to the specified output directory.

The `Demultiplex_Trim.py` script has three mandatory flags and one optional flag:

**Mandatory:**

+ `-i <path-to-directory>`: The full path to a directory which contains the subdirectories containing the fastq.gz sequencing files (see section below).

+ `-o <path-to-directory>`: The full path to an *existing* directory to write the demultiplexed and trimmed fastq files.

+ `-b <integer>`: Supply an integer representing the first base position to keep in the demultiplexed fq files. All sites before this position will be removed. This will remove all RAD cutsites from the processed reads. If you are using *sbfI*, it is 6 bp long, so you would enter 7.

**Optional**:

+ `-u <integer>`: Supply an integer representing the first base position to keep in the fastq.gz files prior to demultiplexing. This is intended to remove all UMI (unique molecular identifier) sites from the raw reads. If the length of the UMI is 8 bp, the you would enter 9.


Before running the script, you will need to organize your sequence data. 

### Organizing the sequencing data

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

### Running the Demultiplex_Trim.py script









#### Basic Usage:

Helpful information can always be printed to the screen by running the script with the -h flag:

```
python Demultiplex_Trim.py -h
```

The input directory (`-i`), output directory (`-o`), and RAD cutsite bases to trim (`-b`) are required to run the script:

```
python Demultiplex_Trim.py -i <input directory> -o <output directory> -b <integer>
```

To trim UMIs before demultiplexing, the optional `-u` flag must also be supplied:

```
python Demultiplex_Trim.py -i <input directory> -o <output directory> -b <integer> -u <integer>
```

#### Argument explanations:


### Implementation

To trim UMI's, the following command is used within the `Demultiplex_Trim.py` script:
```
gunzip -c <input fastq.gz> | fastx_trimmer -Q33 -f <bases> -z -o <output fastq.gz>
```
This essentially streams the unzipped fastq to `fastx_trimmer`, which trims the number of bases specified and outputs a gzipped fastq file.

To demultiplex the gzipped fastq files, the following command is used within the `Demultiplex_Trim.py` script:
```
process_radtags -f <input fastq.gz> -i gzfastq -y fastq -o <output directory> -b barcode.txt -c -q -r -e sbfI --inline_null
```

To trim the RAD cutsites, the following command in used within the `Demultiplex_Trim.py` script:
```
fastx_trimmer -Q33 -f <bases> -i <input fastq> -o <output fastq>
```




[Back to top](#TOP)

---------------

### **Running Stacks** <a name="RS"></a>



[Back to top](#TOP)

---------------

### **Filtering tsv files** <a name="FTF"></a>



[Back to top](#TOP)

---------------

### **Converting filtered tsv files** <a name="CTF"></a>
