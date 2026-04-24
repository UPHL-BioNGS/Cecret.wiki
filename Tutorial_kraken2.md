# Tutorial : Using a Kraken2 Database with SARS-CoV-2

The original use-case for running `Cecret` was for SARS-CoV-2 consensus creation and lineage determination, and this remains the default purpose for this workflow.

A fun fact was that when SARS-CoV-2 became prominent in the early 2020s, there was not yet a SARS-CoV-2 reference in one of the standard kraken2 databases. This is why kraken2 analysis will always be optional is included only as a QC metric.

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

## Step 2. Downloading some sample fastq files

This step is going to create a directory called `reads`, enter that directory, and then download 6 test files for 3 test samples.

```bash
mkdir reads
cd reads
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/sarscov2/test1_1.fastq.gz
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/sarscov2/test1_2.fastq.gz
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/sarscov2/test2_1.fastq.gz
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/sarscov2/test2_2.fastq.gz
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/sarscov2/test3_1.fastq.gz
wget -q https://github.com/erinyoung/cecret_test_data/raw/refs/heads/main/data/sarscov2/test3_2.fastq.gz
cd ../
```

These reads or files are paired-end, meaning there are two files for every one sample. This is the typical case for most sequencing projects.

These reads were subsampled from samples SRR32571082, SRR32571051, and SRR32571045, which were created using [Illumina COVIDSeq Artic v5.3.2 primers](https://github.com/artic-network/primer-schemes/tree/master/nCoV-2019/V5.3.2).

## Step 3. Downloading the kraken2 database

There are a lot of kraken2 databases out there, and they get continually updated. The most recent kraken2 databases can be found at https://benlangmead.github.io/aws-indexes/k2. 

Since we're using some SARS-CoV-2 test files, the standard viral database should be sufficient.

This step is going to create a directory called `kraken2_db`, enter it, download a standard kraken2 database, decompress it, and then exit the directory.

```bash
mkdir kraken2_db
cd kraken2_db
wget https://genome-idx.s3.amazonaws.com/kraken/k2_viral_20241228.tar.gz
tar -zxvf k2_viral_20241228.tar.gz
cd ../
```

## Step 4. Start the workflow

Now the workflow can be run using the following command

```bash
nextflow run UPHL-BioNGS/Cecret -profile docker --reads reads --kraken2_db kraken2_db -c codespaces.config
```

Note: codespaces.config is a file found in the `nf-codespaces` repository. It reduces the amount of resources allocated for each process so that it runs in the GitHub Codespaces environment. This file is not required when running elsewhere.

This command should start printing a lot of text to the screen. It should initially look like the following
```
 N E X T F L O W   ~  version 25.10.4

Launching `https://github.com/UPHL-BioNGS/Cecret` [grave_curry] DSL2 - revision: ec4505ca26 [master]

Input/output options
  reads            : reads
  sra_accessions   : []
  genome_accessions: []
  kraken2_db       : kraken2_db

Toggles
  artic            : true
  artic_filter     : true

Process Adjustments
  vadr_options     : --split --glsearch -s -r --nomisc --lowsim5seq 6 --lowsim3seq 6 --alt_fail lowscore,insertnn,deletinn
  vadr_trim_options: --minlen 50 --maxlen 30000

Core Nextflow options
  revision         : master
  runName          : grave_curry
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
    

------------------------------------------------------
Initializing References and Databases
------------------------------------------------------
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┃ param                             ┃ value                            
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╋━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┃ species                           ┃ sarscov2
┃ primer_set                        ┃ ncov_V5.3.2
┃ reference_genome                  ┃ Set with params.primer_set
┃ gff                               ┃ Set with params.primer_set
┃ primer_bed                        ┃ Set with params.primer_set
┃ amplicon_bed                      ┃ Set with params.primer_set
┃ kraken2_db                        ┃ kraken2_db
┃ predownloaded_nextclade_dataset   ┃ Included SARS-CoV-2
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┻━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


------------------------------------------------------
Initializing Species Values
------------------------------------------------------
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┃ param                             ┃ value                            
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╋━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┃ species                           ┃ sarscov2
┃ vadr_reference                    ┃ sarscov2
┃ nextclade_dataset                 ┃ sars-cov-2
┃ freyja_pathogen                   ┃ None
┃ iqtree_outgroup                   ┃ MN908947
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┻━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    
```

## Step 5. Look through the results


### The summary file

A summary file can be found at `cecret/cecret_results.csv`.

Basically it looks like this:
```
sample_id,sample,pangolin_lineage,nextclade_clade,vadr_p/f,fasta_line,fastqc_raw_reads_1,fastqc_raw_reads_2,num_N,num_total,seqyclean_PairsKept,seqyclean_Perc_Kept,top_organism,percent_reads_top_organism,%_human_reads,num_pos_100X,insert_size_after_trimming,bcftools_variants_identified,samtools_meandepth_after_trimming,samtools_per_1X_coverage_after_trimming,vadr_model,vadr_alerts,nextclade_clade_who,nextclade_qc.overallScore,nextclade_qc.overallStatus,pangolin_conflict,pangolin_ambiguity_score,pangolin_scorpio_call,pangolin_scorpio_support,pangolin_scorpio_conflict,pangolin_scorpio_notes,pangolin_version,pangolin_pangolin_version,pangolin_scorpio_version,pangolin_constellation_version,pangolin_is_designated,pangolin_qc_status,pangolin_qc_notes,pangolin_note,pango_aliasor_lineage,pango_aliasor_unaliased_lineage,freyja_summarized,Cecret version,seqyclean,bwa,ivar,ivar consensus
test1,test1,XEC.2.1,24F,PASS,test1,55820.0,55820.0,296,29694,53557.0,95.9459,Severe acute respiratory syndrome-related coronavirus,99.62,0,29398,141.8,149,386.763,99.3746,NC_045512,-,,0.694444,good,0.0,,Omicron (BA.2-like),0.87,0.02,scorpio call: Alt alleles 54; Ref alleles 1; Amb alleles 2; Oth alleles 5,PUSHER-v1.32,4.3.1,0.3.19,v0.1.12,False,pass,Ambiguous_content:0.03,Usher placements: XEC.2.1(1/1); scorpio lineage BA.2 conflicts with inference lineage XEC.2.1,XEC.2.1,XEC.2.1,[('XEC* (XEC.X)'  0.9999999988066752)],v3.26.25063,1.10.09_(2018-10-16),0.7.18-r1243-dirty,1.4.3,1.4.3
test2,test2,LP.8.1.1,25A,PASS,test2,54688.0,54688.0,76,29767,52729.0,96.4179,Severe acute respiratory syndrome-related coronavirus,99.61,0,29691,144.7,147,386.836,99.6121,NC_045512,-,Omicron,21.006944,good,0.0,,Omicron (BA.2-like),0.87,0.05,scorpio call: Alt alleles 54; Ref alleles 3; Amb alleles 0; Oth alleles 5,PUSHER-v1.32,4.3.1,0.3.19,v0.1.12,False,pass,Ambiguous_content:0.02,Usher placements: LP.8.1.1(1/1),LP.8.1.1,B.1.1.529.2.86.1.1.11.1.1.1.3.8.1.1,[('LP.8.1* (LP.8.1.X)'  0.9999999997448206)],v3.26.25063,1.10.09_(2018-10-16),0.7.18-r1243-dirty,1.4.3,1.4.3
test3,test3,LB.1.3.1,24A,PASS,test3,34523.0,34523.0,4310,29686,34130.0,98.8616,Severe acute respiratory syndrome-related coronavirus,99.87,0,25341,186.4,147,286.386,99.1773,NC_045512,-,Omicron,220.577503,bad,0.0,,Omicron (BA.2-like),0.87,0.03,scorpio call: Alt alleles 54; Ref alleles 2; Amb alleles 3; Oth alleles 3,PUSHER-v1.32,4.3.1,0.3.19,v0.1.12,False,pass,Ambiguous_content:0.16,Usher placements: LB.1.3.1(1/1),LB.1.3.1,B.1.1.529.2.86.1.1.9.2.1.3.1,[('LB.1* (LB.1.X)'  0.9999999998669523)],v3.26.25063,1.10.09_(2018-10-16),0.7.18-r1243-dirty,1.4.3,1.4.3
```

Although it might be easier to see a rendered version of the csv at [this link](https://github.com/erinyoung/cecret_test_data/blob/main/data/sarscov2/cecret_results_kraken2.csv).

Explanation of columns:
- sample_id : the sample id for the sample which is often parsed from 'sample'
- sample : this name of the sample
- pangolin_lineage : lineage assigned by pangolin
- nextclade_clade : clade assigned by nextclade
- vadr_p/f : whether or not vadr "passes" or "fails" the consensus sequence
- fasta_line : header of generated consensus fasta for sample
- fastqc_raw_reads_1 : number of reads in R1 as determined by fastqc
- fastqc_raw_reads_2 : number of reads in R2 as determined by fastqc
- num_N : number of "N"s or ambiguous bases in generated consensus sequence (lower is better)
- num_total : the total number of base predictions in consensus sequence (higher is better)
- seqyclean_PairsKept : the number of pairs kept by seqyclean (higher is better)
- seqyclean_Perc_Kept : the percentage of pairs kept by seqyclean (higher is better)
- top_organism : the organism with the most representation
- percent_reads_top_organism : the corresponding percentage of reads assigned to that organism
- %_human_reads : the number of reads predicted to be human (only useful if the kraken2 database contains a human reference)
- num_pos_100X : the number of positions with 100+ depth / with 100+ reads covering that base (higher is better) 
- insert_size_after_trimming : should make sense for the library prep kit used
- bcftools_variants_identified : the number of differences identified via bcftools
- samtools_meandepth_after_trimming : the mean depth across the reference
- samtools_per_1X_coverage_after_trimming : percentage of bases in the reference with at least 1X depth
- vadr_* : from vadr output
- nextclade_* : from nextclade output
- pangolin_* : from pangolin output
- pango_aliasor_lineage : lineage assigned by pangolin
- pango_aliasor_unaliased_lineage : full lineage path of pangolin lineage
- freyja_summarized : output from freyja for sample simplified to one cell value (wastewater is recommended to use freyja files)
- Cecret version : version of Cecret run on samples
- seqyclean : version of seqylcean used in workflow
- bwa : version of seqylcean used in workflow
- ivar : version of seqylcean used in workflow
- ivar consensus : version of seqylcean used in workflow


`top_organism`, `percent_reads_top_organism`, and `%_human_reads` are kraken2 specific and these columns will not populate if no kraken2 database is supplied.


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

### The Kraken2 results

The workflow should have created three Kraken2 report files. These results are summarized in `cecret/cecret_results.csv` as well as the MultiQC report, but the individual reports can be found in `cecret/kraken2/`. 

```bash
$ cat cecret/kraken2/test*report.txt
  0.36  193     193     U       0       unclassified
 99.64  53364   0       R       1       root
 99.64  53364   0       D       10239     Viruses
 99.64  53364   0       D1      2559587     Riboviria
 99.64  53364   0       K       2732396       Orthornavirae
 99.64  53364   0       P       2732408         Pisuviricota
 99.64  53364   0       C       2732506           Pisoniviricetes
 99.64  53364   0       O       76804               Nidovirales
 99.64  53364   0       O1      2499399               Cornidovirineae
 99.64  53364   0       F       11118                   Coronaviridae
 99.64  53364   0       F1      2501931                   Orthocoronavirinae
 99.64  53364   0       G       694002                      Betacoronavirus
 99.64  53364   13      G1      2509511                       Sarbecovirus
 99.62  53351   137     S       694009                          Severe acute respiratory syndrome-related coronavirus
 99.36  53214   53214   S1      2697049                           Severe acute respiratory syndrome coronavirus 2
  0.38  200     200     U       0       unclassified
 99.62  52529   0       R       1       root
 99.62  52529   0       D       10239     Viruses
 99.62  52529   0       D1      2559587     Riboviria
 99.62  52529   0       K       2732396       Orthornavirae
 99.62  52529   0       P       2732408         Pisuviricota
 99.62  52529   0       C       2732506           Pisoniviricetes
 99.62  52529   0       O       76804               Nidovirales
 99.62  52529   0       O1      2499399               Cornidovirineae
 99.62  52529   0       F       11118                   Coronaviridae
 99.62  52529   0       F1      2501931                   Orthocoronavirinae
 99.62  52529   0       G       694002                      Betacoronavirus
 99.62  52529   8       G1      2509511                       Sarbecovirus
 99.61  52521   132     S       694009                          Severe acute respiratory syndrome-related coronavirus
 99.35  52388   52388   S1      2697049                           Severe acute respiratory syndrome coronavirus 2
  0.00  1       0       S1      2901879                           Severe acute respiratory syndrome coronavirus
  0.00  1       1       S2      227984                              SARS coronavirus Tor2
  0.13  43      43      U       0       unclassified
 99.87  34087   0       R       1       root
 99.87  34087   0       D       10239     Viruses
 99.87  34087   0       D1      2559587     Riboviria
 99.87  34087   0       K       2732396       Orthornavirae
 99.87  34087   0       P       2732408         Pisuviricota
 99.87  34087   0       C       2732506           Pisoniviricetes
 99.87  34087   0       O       76804               Nidovirales
 99.87  34087   0       O1      2499399               Cornidovirineae
 99.87  34087   0       F       11118                   Coronaviridae
 99.87  34087   0       F1      2501931                   Orthocoronavirinae
 99.87  34087   0       G       694002                      Betacoronavirus
 99.87  34087   3       G1      2509511                       Sarbecovirus
 99.87  34084   44      S       694009                          Severe acute respiratory syndrome-related coronavirus
 99.74  34040   34040   S1      2697049                           Severe acute respiratory syndrome coronavirus 2
```

The classified and unclassified reads can also be found in `cecret/kraken2/`.

```
$ ls cecret/kraken2/
test1.cseqs_1.fastq.gz  test1_kraken2_report.txt  test2.useqs_2.fastq.gz    test3.useqs_1.fastq.gz
test1.cseqs_2.fastq.gz  test2.cseqs_1.fastq.gz    test2_kraken2_report.txt  test3.useqs_2.fastq.gz
test1.useqs_1.fastq.gz  test2.cseqs_2.fastq.gz    test3.cseqs_1.fastq.gz    test3_kraken2_report.txt
test1.useqs_2.fastq.gz  test2.useqs_1.fastq.gz    test3.cseqs_2.fastq.gz
```

- useqs: Unclassified sequences
- cseqs: Classified sequences


