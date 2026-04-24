# Tutorial : SARS-CoV-2 Wastewater Sequencing

Using wastewater to track SARS-CoV-2 (often called Wastewater-Based Epidemiology or WBE) turned a niche scientific field into a cornerstone of global public health during the 2020s. SARS-CoV-2 is primarily a respiratory virus, but it also replicates in the gastrointestinal tract. 

Wastewater sequencing has some clear benefits
- Wastewater captures data from people who are asymptomatic, those who don't have access to doctors, and those who use at-home tests that aren't reported to the government.
- Because shedding often begins before symptoms appear, wastewater signals can provide an early warning of a surge 4 to 10 days before clinical case numbers rise.
- WBE is naturally anonymous. It’s like "pooled testing" for an entire city.

Cecret can also be used for wastewater sequencing. 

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

This step is going to create a directory called `reads`, enter that directory, and then download 4 test files for 2 test samples.

```bash
mkdir reads
cd reads
wget -q ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR300/008/SRR30066208/SRR30066208_1.fastq.gz
wget -q ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR300/008/SRR30066208/SRR30066208_2.fastq.gz
wget -q ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR300/091/SRR30066191/SRR30066191_1.fastq.gz
wget -q ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR300/091/SRR30066191/SRR30066191_2.fastq.gz
cd ../
```

These reads or files are paired-end, meaning there are two files for every one sample. This is the typical case for most sequencing projects.

These reads were subsampled from samples SRR30066208 and SRR30066191, which were created using [Illumina COVIDSeq Artic v5.3.2 primers](https://github.com/artic-network/primer-schemes/tree/master/nCoV-2019/V5.3.2) from wastewater.

## Step 3. Create the sample sheet

Technically, CECRET does not need a sample sheet, but Nextflow can have issues pairing files together, so a sample sheet is recommended.

```bash
echo "sample,fastq_1,fastq_2" > sample_sheet.csv
echo "SRR30066208,reads/SRR30066208_1.fastq.gz,reads/SRR30066208_2.fastq.gz" >> sample_sheet.csv
echo "SRR30066191,reads/SRR30066191_1.fastq.gz,reads/SRR30066191_2.fastq.gz" >> sample_sheet.csv
```

The input sample sheet requires three columns:
- sample: the ID or name that results will be saved under
- fastq_1: the forward FASTQ file
- fastq_2: the reverse FASTQ file

## Step 4. Run the workflow

```bash
nextflow run UPHL-BioNGS/Cecret \
    -profile docker \
    --sample_sheet sample_sheet.csv \
    -c codespaces.config
```

Note: codespaces.config is a file found in the `nf-codespaces` repository. It reduces the amount of resources allocated for each process so that it runs in the GitHub Codespaces environment. This file is not required when running elsewhere.

### What it looks like

```
 N E X T F L O W   ~  version 25.10.4

NOTE: Your local project version looks outdated - a different revision is available in the remote repository [6fbe127e9d]
Launching `https://github.com/UPHL-BioNGS/Cecret` [tender_angela] DSL2 - revision: ec4505ca26 [master]

Input/output options
  sample_sheet     : sample_sheet.csv
  sra_accessions   : []
  genome_accessions: []

Toggles
  artic            : true
  artic_filter     : true

Process Adjustments
  vadr_options     : --split --glsearch -s -r --nomisc --lowsim5seq 6 --lowsim3seq 6 --alt_fail lowscore,insertnn,deletinn
  vadr_trim_options: --minlen 50 --maxlen 30000

Core Nextflow options
  revision         : master
  runName          : tender_angela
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

executor >  local (4)
[-        ] INITIALIZE:PREP                          -
[73/102823] CECRET:CONSENSUS:SEQYCLEAN (SRR30066208) | 0 of 2
[-        ] CECRET:CONSENSUS:BWA                     -
[-        ] CECRET:CONSENSUS:SORT                    -
[-        ] CECRET:CONSENSUS:IVAR_TRIM               -
[-        ] CECRET:CONSENSUS:IVAR                    -
[-        ] CECRET:CONSENSUS:ARTIC_FILTER            -
[-        ] CECRET:CONSENSUS:ARTIC                   -
[8e/7ac758] CECRET:QC:FASTQC (SRR30066191)           | 2 of 2 ✔
[-        ] CECRET:QC:KRAKEN2                        -
[-        ] CECRET:QC:INITIAL_QC                     -
[-        ] CECRET:QC:FINAL_QC                       -
[-        ] CECRET:QC:BCFTOOLS                       -
[-        ] CECRET:QC:AMPLICONSTATS                  -
[-        ] CECRET:QC:PLOT_AMPLICONSTATS             -
[-        ] CECRET:SARSCOV2:VADR                     -
[-        ] CECRET:SARSCOV2:PANGOLIN                 -
[-        ] CECRET:SARSCOV2:PANGO_ALIASOR            -
[-        ] CECRET:SARSCOV2:DATASET                  | 0 of 1
[-        ] CECRET:SARSCOV2:NEXTCLADE                -
[-        ] CECRET:SARSCOV2:FREYJA                   -
[-        ] CECRET:SARSCOV2:AGGREGATE                -
[-        ] CECRET:MULTIQC                           -
[-        ] CECRET:SUMMARY                           -
```


## Step 5. Look through the results

### The summary file

A summary file can be found at `cecret/cecret_results.csv`.

Basically it looks like this:
```
```

Explanation of columns:
- sample_id : the sample id for the sample which is often parsed from 'sample'
- sample : this name of the sample
- ~~pangolin_lineage : lineage assigned by pangolin~~
- ~~nextclade_clade : clade assigned by nextclade~~
- ~~vadr_p/f : whether or not vadr "passes" or "fails" the consensus sequence~~
- fasta_line : header of generated consensus fasta for sample
- fastqc_raw_reads_1 : number of reads in R1 as determined by fastqc
- fastqc_raw_reads_2 : number of reads in R2 as determined by fastqc
- num_N : number of "N"s or ambiguous bases in generated consensus sequence (lower is better)
- num_total : the total number of base predictions in consensus sequence (higher is better)
- seqyclean_PairsKept : the number of pairs kept by seqyclean (higher is better)
- seqyclean_Perc_Kept : the percentage of pairs kept by seqyclean (higher is better)
- num_pos_100X : the number of positions with 100+ depth / with 100+ reads covering that base (higher is better) 
- insert_size_after_trimming : should make sense for the library prep kit used
- ~~bcftools_variants_identified : the number of differences identified via bcftools~~
- samtools_meandepth_after_trimming : the mean depth across the reference
- samtools_per_1X_coverage_after_trimming : percentage of bases in the reference with at least 1X depth
- ~~vadr_* : from vadr output~~
- ~~nextclade_* : from nextclade output~~
- ~~pangolin_* : from pangolin output~~
- ~~pango_aliasor_lineage : lineage assigned by pangolin~~
- ~~pango_aliasor_unaliased_lineage : full lineage path of pangolin lineage~~
- freyja_summarized : output from freyja for sample simplified to one cell value (wastewater is recommended to use freyja files)
- Cecret version : version of Cecret run on samples
- seqyclean : version of seqylcean used in workflow
- bwa : version of seqylcean used in workflow
- ivar : version of seqylcean used in workflow
- ivar consensus : version of seqylcean used in workflow

The column headers that have the strikethrough markdown have limited utility for wastewater sequences. Those columns assume an isolate, but wastewater is a collection of different samples.

### The consensus fasta sequences

CECRET does not currently have a way to bypass consensus generation. As such, it is up to the end user to realize that the consensus sequences have limited utility.

They are located in `cecret/consensus`

### KRAKEN2 Reports

Kraken2 report for each input sample found at `cecret/kraken2/*_kraken2_report.txt`. These files are useful in determining how many of the reads are of the expected organism. Cecret allows different ways to input KRAKEN_2 databases, and users should be aware this will impact the observed percentages of reads.
- The multiqc file is found at `cecret/multiqc/multiqc_report.html`. This file contains useful graphs summarizing the information obtained in the workflow.
- The summary file is found at `cecret/cecret_results.csv` and should contain key results for each analysis the files went through.

### FREYJA Results

The output of [FREYJA](https://github.com/andersen-lab/Freyja) can be found at `cecret/freyja/aggregated-freyja.tsv`. This file aggregates the results across samples and estimates the proportion of observed lineages.

```
$ cat cecret/freyja/aggregated-freyja.tsv
        summarized      lineages        abundances      resid   coverage
SRR30066208_variants.tsv        [('BA.2.86* (BA.2.86.X)', 0.849035468642628), ('KP.3* (KP.3.X)', 0.09112060102064), ('Omicron', 0.05712834539383969)]   LF.9 KP.1.1.3 KP.2.3 JN.1.11.2 KP.2.10 KP.2.2 KP.3.5 XEE LB.1.3 KP.3.2 JN.1.8 KP.2.25 JN.1.18.6 KP.3 JN.1.8.2 LB.1.7    0.20307822 0.16485721 0.12479500 0.10116318 0.09730044 0.07793960 0.05803479 0.05712835 0.03509841 0.02520427 0.01625153 0.01368508 0.01155917 0.00788154 0.00189388 0.00141374 9.00517603046449        97.7928635922817
SRR30066191_variants.tsv        [('BA.2.86* (BA.2.86.X)', 0.5141757744503357), ('KP.3* (KP.3.X)', 0.26927935619464843), ('Omicron', 0.153492260733587), ('KP.3.1.1* (KP.3.1.1.X)', 0.05790523389846203)]        XEE KP.3.1 KP.2.3 KP.3.3.10 KP.1.1.3 LY.2 KP.1.1 KP.2.3.6 KP.3.3 LB.1 MC.11.1 MC.19 KP.2.3.8 LF.1 MC.44 0.15349226 0.11999716 0.10987953 0.10957381 0.10100761 0.09692405 0.08792212 0.05824333 0.03970839 0.03771744 0.03571371 0.02116061 0.01126587 0.01121583 0.00103091   8.130814913006681        97.65909774938969
```

More information can be found at https://github.com/UPHL-BioNGS/Cecret/wiki/Output