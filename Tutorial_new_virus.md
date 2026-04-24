# New virus tutorial

`CECRET` is meant to be flexible. In early 2020, there needed to be a workflow where a primer BED file existed and a reference existed, but everything else was still lagging behind. This means that this virus was not present in any KRAKEN2 databases, but consensus files needed to be generated so that the community could develop tools to monitor and understand this incoming threat.

For the purpose of this tutorial, assume that vampirism has suddenly emerged and is caused by a virus. A reference genome and primer scheme exist for the causative virus, but no additional containerized tools for lineage determination or other analyses are available. The following steps outline the process for analyzing viral samples.

Steps in this tutorial:
- [Downloading some sample fastq files](https://github.com/UPHL-BioNGS/Cecret/wiki/Tutorial_new_virus#step-1-downloading-some-sample-fastq-files)
- [Download the reference files](https://github.com/UPHL-BioNGS/Cecret/wiki/Tutorial_new_virus#step-2-download-the-reference-files)
- [Start the workflow](https://github.com/UPHL-BioNGS/Cecret/wiki/Tutorial_new_virus#step-4-start-the-workflow)
- [Look through the results](https://github.com/UPHL-BioNGS/Cecret/wiki/Tutorial_new_virus#step-5-look-through-the-results)
  - [The summary file](https://github.com/UPHL-BioNGS/Cecret/wiki/Tutorial_new_virus#the-summary-file)
  - [The consensus sequences](https://github.com/UPHL-BioNGS/Cecret/wiki/Tutorial_new_virus#the-consensus-fasta-sequences)



## Step 1: Launch the Environment

For the purpose of this tutorial, I have created https://codespaces.new/erinyoung/nf-codespace. 

The `erinyoung/nf-codespace` repository must be forked for all non-erinyoung users (inconvenient, but true).

[![Fork erinyoung/nf-codespace](https://img.shields.io/badge/Fork-Repository-blue?style=for-the-badge)](https://github.com/erinyoung/nf-codespace/fork)

Afterwards, this forked GitHub repository can be used as a base in GitHub Codespaces.

Click the Codespaces tab below or go to `https://codespaces.new/<your-username>/nf-codespace` to launch a computational environment.

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/erinyoung/nf-codespace)

This workflow will run outside of Github Codespaces on local or cloud resources, but it is difficult to generate a tutorial that covers each and every option. This workflow is similar to other Nextflow workflows in that all is needed is [Nextflow](https://www.nextflow.io/) and some sort of container manager (i.e. [Docker](https://www.docker.com/)).


<img width="1003" height="727" alt="Screenshot 2026-01-26 151945" src="https://github.com/user-attachments/assets/7570a3de-25e6-4d7e-b85d-b46c7ec9e5b4" />

Please note that some adjustments must be made for non-erinyoung users:
1. Replace `erinyoung/nf-codespace` with the forked repository. This often means replacing `erinyoung` with the user's name.
2. Adjust the machine type to 4 cores in the Codespaces configuration panel.
3. Select "Create codespace". 

This will run fine using the free-tier of resources.

Wait for the terminal (the command prompt at the bottom) to appear. Nextflow should be installed in the GitHub Codespaces environment, and users are encouraged to ensure Nextflow is installed before moving on.

```bash
nextflow -v
```

## Step 2: Download Reference Files

```bash
# the reference sequence
wget https://raw.githubusercontent.com/erinyoung/cecret_test_data/refs/heads/main/data/vampirism/reference.fasta
# the primer bedfile
wget https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/vampirism/primer.bed
```

### The reference file

`Cecret` only allows the use of one reference file. This is a fasta file for the entire genome of this novel virus.

This is the head of that file
```
>NOCTIS_REF
ATTAAAGGTTTATACCTTCCCAGGTAACAAACCAACCAACTTTCGATCTCTTGTAGATCTGTTCTCTAAA
CGAACTTTAAAATCTGTGTGGCTGTCACTCGGCTGCATGCTTAGTGCACTCACGCAGTATAATTAATAAC
TAATTACTGTCGTTGACAGGACACGAGTAACTCGTCTATCTTCTGCAGGCTGCTTACGGTTTCGTCCGTG
TTGCAGCCGATCATCAGCACATCTAGGTTTCGTCCGGGTGTGACCGAAAGGTAAGATGGAGAGCCTTGTC
CCTGGTTTCAACGAGAAAACACACGTCCAACTCAGTTTGCCTGTTTTACAGGTTCGCGACGTGCTCGTAC
GTGGCTTTGGAGACTCCGTGGAGGAGGTCTTATCAGAGGCACGTCAACATCTTAAAGATGGCACTTGTGG
CTTAGTAGAAGTTGAAAAAGGCGTTTTGCCTCAACTTGAACAGCCCTATGTGTTCATCAAACGTTCGGAT
GCTCGAACTGCACCTCATGGTCATGTTATGGTTGAGCTGGTAGCAGAACTCGAAGGCATTCAGTACGGTC
GTAGTGGTGAGACACTTGGTGTCCTTGTCCCTCATGTGGGCGAAATACCAGTGGCTTACCGCAAGGTTCT
```
Please note that the header of this sequence is `>NOCTIS_REF`, which will need to coincide with any primer BED files.

### The primer schema

The primer BED file looks like this
```
NOCTIS_REF	47	78	NOCTIS_SANGUIS_400_1_LEFT_1	1	+
NOCTIS_REF	419	447	NOCTIS_SANGUIS_400_1_RIGHT_1	1	-
NOCTIS_REF	344	366	NOCTIS_SANGUIS_400_2_LEFT_0	2	+
NOCTIS_REF	707	732	NOCTIS_SANGUIS_400_2_RIGHT_0	2	-
NOCTIS_REF	638	661	NOCTIS_SANGUIS_400_3_LEFT_1	1	+
NOCTIS_REF	1018	1047	NOCTIS_SANGUIS_400_3_RIGHT_0	1	-
NOCTIS_REF	970	995	NOCTIS_SANGUIS_400_4_LEFT_0	2	+
NOCTIS_REF	1340	1370	NOCTIS_SANGUIS_400_4_RIGHT_0	2	-
NOCTIS_REF	1292	1320	NOCTIS_SANGUIS_400_5_LEFT_0	1	+
NOCTIS_REF	1660	1692	NOCTIS_SANGUIS_400_5_RIGHT_0	1	-
NOCTIS_REF	1574	1596	NOCTIS_SANGUIS_400_6_LEFT_1	2	+
NOCTIS_REF	1945	1972	NOCTIS_SANGUIS_400_6_RIGHT_1	2	-
NOCTIS_REF	1882	1905	NOCTIS_SANGUIS_400_7_LEFT_2	1	+
NOCTIS_REF	2259	2284	NOCTIS_SANGUIS_400_7_RIGHT_2	1	-
NOCTIS_REF	2229	2252	NOCTIS_SANGUIS_400_8_LEFT_0	2	+
NOCTIS_REF	2603	2629	NOCTIS_SANGUIS_400_8_RIGHT_0	2	-
NOCTIS_REF	2533	2563	NOCTIS_SANGUIS_400_9_LEFT_0	1	+
NOCTIS_REF	2900	2933	NOCTIS_SANGUIS_400_9_RIGHT_0	1	-
NOCTIS_REF	2854	2880	NOCTIS_SANGUIS_400_10_LEFT_0	2	+
NOCTIS_REF	3233	3254	NOCTIS_SANGUIS_400_10_RIGHT_0	2	-
```

Note that the first column matches the name of the reference, which is `NOCTIS_REF`. The second column indicates where that primer starts in the reference, and the third column is where it ends. The fourth column is the name of that primer. Some of the tools in this workflow require the `LEFT` and `RIGHT` text strings to be present, so I recommend adjusting any BED file accordingly.

## Step 3: Download Test Files

This step is going to create a directory called `reads`, enter that directory, and then download 6 test files for 3 test samples.

```bash
mkdir reads
cd reads
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/vampirism/test1_R1.fastq.gz
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/vampirism/test1_R2.fastq.gz
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/vampirism/test2_R1.fastq.gz
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/vampirism/test2_R2.fastq.gz
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/vampirism/test3_R1.fastq.gz
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/vampirism/test3_R2.fastq.gz
cd ../
```

These reads or files are paired-end, meaning there are two files for every one sample. This is the typical case for most sequencing projects.


## Step 4. Start the workflow

```bash
nextflow run UPHL-BioNGS/Cecret -profile docker --reads reads --reference_genome reference.fasta --primer_bed primer.bed --species other -c codespaces.config
```

Note: codespaces.config is a file found in the `nf-codespaces` repository. It reduces the amount of resources allocated for each process so that it runs in the GitHub Codespaces environment. This file is not required when running elsewhere

Running this command should start producing output like the following
```

 N E X T F L O W   ~  version 25.10.4

NOTE: Your local project version looks outdated - a different revision is available in the remote repository [6fbe127e9d]
Launching `https://github.com/UPHL-BioNGS/Cecret` [peaceful_yalow] DSL2 - revision: ec4505ca26 [master]

Input/output options
  reads            : reads
  sra_accessions   : []
  genome_accessions: []
  species          : other

Reference files
  reference_genome : reference.fasta
  primer_bed       : primer.bed

Toggles
  artic            : true
  artic_filter     : true

Process Adjustments
  vadr_options     : --split --glsearch -s -r --nomisc --lowsim5seq 6 --lowsim3seq 6 --alt_fail lowscore,insertnn,deletinn
  vadr_trim_options: --minlen 50 --maxlen 30000

Core Nextflow options
  revision         : master
  runName          : peaceful_yalow
  containerEngine  : docker
  launchDir        : /workspaces/nf-codespace
  workDir          : /workspaces/nf-codespace/work
  projectDir       : /home/codespace/.nextflow/assets/UPHL-BioNGS/Cecret
  userName         : codespace
  profile          : docker
  configFiles      : 

!! Only displaying parameters that differ from the pipeline defaults !!
------------------------------------------------------

    =============================================================================
     ____ _____ ____ ____  _____ _____ 
    / ___| ____/ ___|  _ \| ____|_   _|
   | |   |  _|| |   | |_) |  _|   | |  
   | |___| |__| |___|  _ <| |___  | |  
    \____|_____\____|_| \_\_____| |_|  
    =============================================================================
    Version: v3.72.26090
    
    Currently using the Cecret workflow for use with corresponding reference genome.
    
    Author: Erin Young
    email: eriny@utah.gov
    
    Cecret is named after a real lake!
    Visit https://www.alltrails.com/trail/us/utah/cecret-lake-trail to learn more.
    Not everyone can visit in person, so here is some ASCII art of a mountain lake.
     
     
                 /\
                /  \      /\        /\
               /    \    /  \      /  \  /\
              /      \  /    \    /    \/  \
       /\    /   /\   \/      \  /      \   \
      /  \  /   /  \           \/        \   \
     /    \/   /    \    ~~~~~~~~         \   \
    /         /      \   ~~~~~~~~~~~      /\   \
                ~~~~~~~~   ~~~~~~~~~~    /  \   \
       ~~~~~~~~~~~~~~~~     ~~~~~~~~    /    \   \
      ~~~~~~~~~~~~~~~~       ~~~~~~    /      \   \
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
        ~~~~~~~~      ~~~~~~~~~~~~     ~~~~~~~~~~
         ~~~~~~~~~~~~   ~~~~~~~~~~ ~~~~~~~~  ~~~~
     
    

------------------------------------------------------
Initializing Sample Input Files
------------------------------------------------------
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┃ param                             ┃ value                            
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╋━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┃ outdir                            ┃ cecret
┃ sample_sheet                      ┃ None
┃ reads                             ┃ reads
┃ single_reads                      ┃ None
┃ fastas                            ┃ None
┃ multifastas                       ┃ None
┃ nanopore                          ┃ None
┃ sra_accessions                    ┃ None
┃ genome_accessions                 ┃ None
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┻━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```


## Step 5. Look through the results


### The summary file

A summary file can be found at `cecret/cecret_results.csv`.

Basically it looks like this:
```
sample_id,sample,fasta_line,fastqc_raw_reads_1,fastqc_raw_reads_2,num_N,num_total,seqyclean_PairsKept,seqyclean_Perc_Kept,top_organism,percent_reads_top_organism,%_human_reads,num_pos_100X,insert_size_after_trimming,bcftools_variants_identified,samtools_meandepth_after_trimming,samtools_per_1X_coverage_after_trimming,Cecret version
test1,test1,test1,5764.0,5764.0,0,3222,5681.0,98.56,Betacoronavirus pandemicum,99.88,0,3222,138.2,6,373.412,97.6364,v3.72.26090
test2,test2,test2,5726.0,5726.0,76,3298,5637.0,98.4457,Betacoronavirus pandemicum,99.89,0,3222,140.3,8,372.162,99.9091,v3.72.26090
test3,test3,test3,2989.0,2989.0,1097,3213,2958.0,98.9629,Betacoronavirus pandemicum,99.76,0,2116,178.2,10,222.273,95.8485,v3.72.26090
```

Explanation of columns:
- sample_id : the sample id for the sample which is often parsed from 'sample'
- sample : this name of the sample
- fasta_line : header of generated consensus fasta for sample
- fastqc_raw_reads_1 : number of reads in R1 as determined by fastqc
- fastqc_raw_reads_2 : number of reads in R2 as determined by fastqc
- num_N : number of "N"s or ambiguous bases in generated consensus sequence (lower is better)
- num_total : the total number of base predictions in consensus sequence (higher is better)
- seqyclean_PairsKept : the number of pairs kept by seqyclean (higher is better)
- seqyclean_Perc_Kept : the percentage of pairs kept by seqyclean (higher is better)
- num_pos_100X : the number of positions with 100+ depth / with 100+ reads covering that base (higher is better) 
- insert_size_after_trimming : should make sense for the library prep kit used
- bcftools_variants_identified : the number of differences identified via bcftools
- samtools_meandepth_after_trimming : the mean depth across the reference
- samtools_per_1X_coverage_after_trimming : percentage of bases in the reference with at least 1X depth
- Cecret version : version of Cecret run on samples
- seqyclean : version of seqylcean used in workflow
- bwa : version of bwa used in workflow
- ivar : version of ivar used in workflow
- ivar consensus : version of ivar used in workflow

### The consensus fasta sequences

The consensus sequences generated via Cecret can be used for submission to [GISAID](https://gisaid.org/), [GENBANK](https://submit.ncbi.nlm.nih.gov/), and other repositories.

They are located in `cecret/consensus`

```bash
$ ls cecret/consensus/
test1.consensus.fa  test2.consensus.fa  test3.consensus.fa
```

This tutorial produced three fasta files: test1.consensus.fa, test2.consensus.fa, and test3.consensus.fa

The inside of the files look something like this
```bash
$ head cecret/consensus/test1.consensus.fa 
>test1
AAAATCTGTGTGGCTGTCACTCGGCTGCATGCTTAGTGCACTCACGCAGTATAATTAATAACTAATTACTGTCGT
TGACAGGACACGAGTAACTCGTCTATCTTCTGCAGGCTGCTTACGGTTTCGTCCGTGTTGCAGCCGATCATCAGC
ACATCTAGGTTTTGTCCGGGTGTGACCGAAAGGTAAGATGGAGAGCCTTGTCCCTGGTTTCAACGAGAAAACACA
CGTCCAACTCAGTTTGCCTGTTTTACAGGTTCGCGACGTGCTCGTACGTGGCTTTGGAGACTCCGTGGAGGAGGT
CTTATCAGAGGCACGTCAACATCTTAAAGATGGCACTTGTGGCTTAGTAGAAGTTGAAAAAGGCGTTTTGCCTCA
ACTTGAACAGCCCTATGTGTTCATCAAACGTTCGGATGCTCGAACTGCACCTCATGGTCATGTTATGGTTGAGCT
GGTAGCAGAACTCGAAGGCATTCAGTACGGTTGTAGTGGTGAGACACTTGGTGTCCTTGTCCCTCATGTGGGCGA
AATACCAGTGGCTTACCGCAAGGTTCTTCTTCGTAAGAACGGTAATAAAGGAGCTGGTGGCCATAGGTACGGCGC
CGATCTAAAGTCATTTGACTTAGGCGACGAGCTTGGCACTGATCCTTATGAAGATTTTCAAGAAAACTGGAACAC
```

These fasta files have unique headers, so files can be combined into a multifasta with something like

```bash
cat cecret/consensus/* > combined.fasta
```

### The BAM files

If these are wastewater samples, then the BAM files are likely more useful. These are located at `cecret/aligned` regardless of what value was used for `params.aligner`.

## Side note

I kept trying to find real samples to do this with, but then I kept finding datasets in NextClade, so I ended up having to create my own by butchering some SARS-CoV-2 data.

I would like to point out, however, that this workflow is well prepared to combat Vampires, Zombies, or any other supernatural beings as long as there is a viral cause (or some other organism with a small, stable genome), a reference fasta file, and an amplicon BED file.