# Tutorial: Testing Measles Sequencing

This guide is designed for demonstrating how to use the [Cecret workflow](https://github.com/UPHL-BioNGS/Cecret) with Measles data. 

Goal: Generate a consensus sequence for Measles sample SRR35554603 using the Pan-Measles 1000 primer scheme.

## Step 1: Launch the Environment

For the purpose of this tutorial, I have created https://codespaces.new/erinyoung/nf-codespace. 

The `erinyoung/nf-codespace` repository must be forked for all non-erinyoung users (inconvenient, but true).

[![Fork erinyoung/nf-codespace](https://img.shields.io/badge/Fork-Repository-blue?style=for-the-badge)](https://github.com/erinyoung/nf-codespace/fork)

Afterwards, this forked Github repository can be used as a base for a Github Codespace.

Click the Codespaces tab below or go to https://codespaces.new/<your-username>/nf-codespace to launch a computational environment.

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/erinyoung/nf-codespace)

This workflow will run outside of Github Codespaces on local or cloud resources, but it is difficult to generate a tutorial that covers each and every option. This workflow is similar to other Nextflow workflows in that all is needed is Nextflow and some sort of container manager (i.e. docker).


<img width="1003" height="727" alt="Screenshot 2026-01-26 151945" src="https://github.com/user-attachments/assets/7570a3de-25e6-4d7e-b85d-b46c7ec9e5b4" />

Please note that some adjustments must be made for non-erinyoung users:
1. Replace `erinyoung/nf-codespace` with the forked repository. This often means replacing `erinyoung` with the user's name.
2. Adjust the machine type to 4 cores in the Codespaces configuration panel.
3. Select "Create codespace". 

This will run fine using the free-tier of resources.

Wait for the terminal (the command prompt at the bottom) to appear. Nextflow should be installed in the codespace environment, and users are encouraged to ensure Nextflow is installed before moving on.

```bash
nextflow -v
```

## Step 2: Download Reference Files

Cecret requires reference files. These include a FASTA file to map and align reads to as well as a BED file with primers to use to trim primers away.

```bash
# getting the reference FASTA
wget https://raw.githubusercontent.com/quick-lab/primerschemes/refs/heads/main/primerschemes/pan-measles/1000/v1.0.0/reference.fasta
# getting the BED file for measles amplicon scheme v1.0.0
wget https://raw.githubusercontent.com/quick-lab/primerschemes/refs/heads/main/primerschemes/pan-measles/1000/v1.0.0/primer.bed
```

## Step 3: Download Test Files

These are some _Morbillivirus hominis_ FASTQ files that have previously been uploaded to the SRA.

```bash
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR355/003/SRR35554603/SRR35554603_1.fastq.gz
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR355/003/SRR35554603/SRR35554603_2.fastq.gz
```

## Step 4: Create a Sample Sheet

Technically, Cecret does not need a sample sheet, but Nextflow can have issues pairing files together, so a sample sheet is recommended.

```bash
echo -e "sample,fastq_1,fastq_2\nSRR35554603,SRR35554603_1.fastq.gz,SRR35554603_2.fastq.gz" > sample_sheet.csv
```

The input sample sheet requires three columns:
- sample: the ID or name that results will be saved under
- fastq_1: the forward FASTQ file
- fastq_2: the reverse FASTQ file

The above command should have generated a file like this which can be used as input.
```bash
$ head sample_sheet.csv 
sample,fastq_1,fastq_2
SRR35554603,SRR35554603_1.fastq.gz,SRR35554603_2.fastq.gz
```

Cecret allows more inputs than just paired-end Illumina FASTQ files. See https://github.com/UPHL-BioNGS/Cecret/wiki/Input#using-a-sample-sheet for more information.

## Step 5: Run the workflow

```bash
nextflow run UPHL-BioNGS/Cecret \
    -profile docker,mev \
    --reference_genome reference.fasta \
    --primer_bed primer.bed \
    --sample_sheet sample_sheet.csv \
    -c codespaces.config
```

This should produce a screen like this
```
N E X T F L O W   ~  version 25.10.2

Launching `./main.nf` [high_mercator] DSL2 - revision: 4f9a72d6b4

  ____ _____ ____ ____  _____ _____
 / ___| ____/ ___|  _ \| ____|_   _|
| |   |  _|| |   | |_) |  _|   | |
| |___| |__| |___|  _ <| |___  | |
 \____|_____\____|_| \_\_____| |_|
Version: v3.66.25336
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
 
[-        ] INITIALIZE:PREP                          -
[39/e277cd] CECRET:CONSENSUS:SEQYCLEAN (SRR35554603) | 0 of 1
[-        ] CECRET:CONSENSUS:BWA                     -
[-        ] CECRET:CONSENSUS:SORT                    -
[-        ] CECRET:CONSENSUS:IVAR_TRIM               -
[-        ] CECRET:CONSENSUS:IVAR                    -
[-        ] CECRET:CONSENSUS:ARTIC_FILTER            -
[-        ] CECRET:CONSENSUS:ARTIC                   -
[9e/75f070] CECRET:QC:FASTQC (SRR35554603)           | 0 of 1
[-        ] CECRET:QC:KRAKEN2                        -
[-        ] CECRET:QC:INITIAL_QC                     -
[-        ] CECRET:QC:FINAL_QC                       -
[-        ] CECRET:QC:BCFTOOLS                       -
[-        ] CECRET:OTHER:VADR                        -
[-        ] CECRET:OTHER:FREYJA_UPDATE               | 0 of 1
[-        ] CECRET:OTHER:FREYJA                      -
[-        ] CECRET:OTHER:AGGREGATE                   -
[-        ] CECRET:OTHER:DATASET                     | 0 of 1
Plus 3 more processes waiting for tasks…
Sample sheet found : /workspaces/Cecret/sample_sheet.csv
Reference Genome : /workspaces/Cecret/reference.fasta
Primer BedFile : /workspaces/Cecret/primer.bed
```

Measles already has a dedicated profile in Cecret, but not every organism does.

The measles profile has several params that are already set. These params can be found at https://github.com/UPHL-BioNGS/Cecret/blob/master/conf/mev.config.

```
# this sets the subworkflow away from SARS-CoV-2
params.species                         = 'other'
# this specifies the nextclade dataset to download
params.nextclade_dataset               = 'nextstrain/measles/N450/WHO-2012'
# these are for running vadr
params.vadr_options                    = '-r --indefclass 0.01 --mkey mev'
params.vadr_reference                  = 'mev'
params.vadr_trim_options               = '--minlen 50 --maxlen 18000'
# this turns off samtools ampliconstats, because this tool does not like the overlapping amplicons
params.samtools_ampliconstats          = false
# this sets the database to download for FREYJA
params.freyja_pathogen                 = 'MEASLESgenome'

process {
  withName: VADR {
    container = 'staphb/vadr:1.6.4-mev'
  }
  withName: FREYJA_AGGREGATE {
    container = 'staphb/freyja:2.0.2'
  }
}
```

These params are mostly for third-party tools (meaning the developers of Cecret do not also maintain VADR, NEXTCLADE, FREYJA, etc.) and are generally functional at the time of any workflow updates. These params, however, can get out of sync from these tools and may cause the workflow to break. Please [submit an issue](https://github.com/UPHL-BioNGS/Cecret/issues) and provide as much detail as possible as to what error was observed.

Note: codespaces.config is a file found in the nf-codespaces repository. It reduces the amount of resources allocated for each process so that it runs in the Github Codespace environment. This file is not required when running elsewhere.

### Providing Errors for Issues

This workflow uses several third-party tools and will occasionally break. Although this workflow updates weekly, it is very useful to us when we receive informative error messages.

Sharing an error message like the following is very useful:

```
ERROR ~ Error executing process > 'CECRET:OTHER:FREYJA (10066017)'

Caused by:
  Process CECRET:OTHER:FREYJA (10066017) terminated with an error exit status (2)


Command executed:

  mkdir -p freyja db logs/CECRET:OTHER:FREYJA
  log=logs/CECRET:OTHER:FREYJA/10066017.cabb59ec-d042-4cf7-9bf5-77f520fe96eb.log
  
  date > $log
  freyja --version >> $log
  
  freyja demix  --pathogen MEASLES --version | tee -a $log
  
  barcode_file=$(ls db/*csv) || barcode_file=$(ls db/*feather)
  
  freyja variants        10066017.primertrim.sorted.bam       --variants freyja/10066017_variants.tsv       --depths freyja/10066017_depths.tsv       --ref NC_001498.1.fasta       | tee -a $log
  
  freyja demix        freyja/10066017_variants.tsv       freyja/10066017_depths.tsv       --barcodes $barcode_file       --pathogen MEASLES       --output freyja/10066017_demix.tsv       | tee -a $log
  
  cat <<-END_VERSIONS > versions.yml
  "CECRET:OTHER:FREYJA":
    freyja: $(freyja --version | awk '{print $NF}')
    container: staphb/freyja:2.0.1
  END_VERSIONS

Command exit status:
  2

Command output:
  Using MEASLES barcodes in:
  /opt/conda/envs/freyja-env/lib/python3.12/site-packages/freyja/data/MEASLESwholegenome_barcodes.csv

Command error:
  ls: cannot access 'db/*csv': No such file or directory
  ls: cannot access 'db/*feather': No such file or directory

Work dir:
  /Volumes/NGS_2/measles/UT-VH00770-251212-mev/work/3e/84bffcd21c6c47524ff1a35a71ef58

Container:
  staphb/freyja:2.0.1

Tip: when you have fixed the problem you can continue the execution adding the option -resume to the run command line

 -- Check '.nextflow.log' file for details
```

Useful information is also found in .nextflow.log, so it can be helpful to rename that file to nextflow.log.txt and upload it into your error message.


## Step 6: Verify Results

This workflow can run with wastewater as well as clinical samples. General ideas are provided for each.

Although this test set had only one pair of fastq files, there were over 100 files generated. Many of these are intermediate files for troubleshooting and for deeper analysis.

```
$ tree cecret/
cecret/
├── aligned
│   ├── SRR35554603.sorted.bam
│   └── SRR35554603.sorted.bam.bai
├── bcftools_variants
│   └── SRR35554603.vcf
├── cecret_results.csv
├── cecret_results.txt
├── consensus
│   └── SRR35554603.consensus.fa
├── dataset
│   ├── CHANGELOG.md
│   ├── measles_nextclade.json
│   ├── measles_reference_N450.fasta
│   ├── measles_reference_N450.gff3
│   ├── pathogen.json
│   ├── README.md
│   └── sequences.fasta
├── fastqc
│   ├── SRR35554603_1_fastqc.html
│   ├── SRR35554603_1_fastqc.zip
│   ├── SRR35554603_2_fastqc.html
│   ├── SRR35554603_2_fastqc.zip
│   └── SRR35554603_fastq_name.csv
├── ivar_consensus
│   ├── SRR35554603.consensus.fa
│   └── SRR35554603.consensus.qual.txt
├── ivar_trim
│   ├── SRR35554603_ivar.log
│   ├── SRR35554603.primertrim.sorted.bam
│   └── SRR35554603.primertrim.sorted.bam.bai
├── kraken2
│   ├── SRR35554603.cseqs_1.fastq.gz
│   ├── SRR35554603.cseqs_2.fastq.gz
│   ├── SRR35554603_kraken2_report.txt
│   ├── SRR35554603.useqs_1.fastq.gz
│   └── SRR35554603.useqs_2.fastq.gz
├── logs
│   ├── CECRET:CONSENSUS:BWA
│   │   └── SRR35554603.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:CONSENSUS:IVAR
│   │   └── SRR35554603.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:CONSENSUS:IVAR_TRIM
│   │   └── SRR35554603.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:CONSENSUS:SEQYCLEAN
│   │   └── SRR35554603.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:CONSENSUS:SORT
│   │   └── SRR35554603.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:MULTIQC
│   │   └── CECRET:MULTIQC.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:OTHER:DATASET
│   │   └── CECRET:OTHER:DATASET.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:OTHER:FREYJA
│   │   └── SRR35554603.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:OTHER:NEXTCLADE
│   │   └── CECRET:OTHER:NEXTCLADE.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:OTHER:VADR
│   │   └── CECRET:OTHER:VADR.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:QC:BCFTOOLS
│   │   └── SRR35554603.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:QC:FASTQC
│   │   └── SRR35554603.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:QC:FINAL_QC
│   │   └── SRR35554603.final.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   ├── CECRET:QC:INITIAL_QC
│   │   └── SRR35554603.initial.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
│   └── CECRET:QC:KRAKEN2
│       └── SRR35554603.9a94c2dc-0c1b-4bb3-b0ff-0aa72e845fa5.log
├── multiqc
│   ├── multiqc_data
│   │   ├── fastqc_adapter_content_plot.txt
│   │   ├── fastqc_overrepresented_sequences_plot.txt
│   │   ├── fastqc_per_base_n_content_plot.txt
│   │   ├── fastqc_per_base_sequence_quality_plot.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Counts.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
│   │   ├── fastqc_per_sequence_quality_scores_plot.txt
│   │   ├── fastqc_sequence_counts_plot.txt
│   │   ├── fastqc_sequence_duplication_levels_plot.txt
│   │   ├── fastqc_sequence_length_distribution_plot.txt
│   │   ├── fastqc-status-check-heatmap.txt
│   │   ├── fastqc_top_overrepresented_sequences_table.txt
│   │   ├── kraken-top-n-plot_Class.txt
│   │   ├── kraken-top-n-plot_Family.txt
│   │   ├── kraken-top-n-plot_Genus.txt
│   │   ├── kraken-top-n-plot_Kingdom.txt
│   │   ├── kraken-top-n-plot_Order.txt
│   │   ├── kraken-top-n-plot_Phylum.txt
│   │   ├── kraken-top-n-plot_Species.txt
│   │   ├── kraken-top-n-plot_Unclassified.txt
│   │   ├── llms-full.txt
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_fastqc.txt
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc_kraken.txt
│   │   ├── multiqc.log
│   │   ├── multiqc_nextclade.txt
│   │   ├── multiqc.parquet
│   │   ├── multiqc_samtools_flagstat.txt
│   │   ├── multiqc_samtools_stats.txt
│   │   ├── multiqc_seqyclean.txt
│   │   ├── multiqc_software_versions.txt
│   │   ├── multiqc_sources.txt
│   │   ├── nextclade_run_table.txt
│   │   ├── samtools_alignment_plot.txt
│   │   ├── samtools-flagstat-pct-table.txt
│   │   ├── samtools-flagstat-table.txt
│   │   ├── samtools-stats-dp.txt
│   │   ├── seqyclean-discarded-reads-plot.txt
│   │   ├── seqyclean-read-annotation-plot.txt
│   │   └── seqyclean-summary-plot.txt
│   └── multiqc_report.html
├── nextclade
│   ├── combined.fasta
│   ├── nextclade.aligned.fasta
│   ├── nextclade.auspice.json
│   ├── nextclade.cds_translation.N.fasta
│   ├── nextclade.csv
│   ├── nextclade.gff
│   ├── nextclade.json
│   ├── nextclade.ndjson
│   ├── nextclade.nwk
│   ├── nextclade.tbl
│   └── nextclade.tsv
├── pipeline_info
│   ├── execution_report_2025-12-16_22-13-31.html
│   ├── execution_report_2025-12-16_22-14-43.html
│   ├── execution_report_2025-12-16_22-15-23.html
│   ├── execution_report_2025-12-16_22-16-47.html
│   ├── execution_report_2025-12-16_22-34-16.html
│   ├── execution_timeline_2025-12-16_22-13-31.html
│   ├── execution_timeline_2025-12-16_22-14-43.html
│   ├── execution_timeline_2025-12-16_22-15-23.html
│   ├── execution_timeline_2025-12-16_22-16-47.html
│   ├── execution_timeline_2025-12-16_22-34-16.html
│   ├── execution_trace_2025-12-16_22-13-31.txt
│   ├── execution_trace_2025-12-16_22-14-43.txt
│   ├── execution_trace_2025-12-16_22-15-23.txt
│   ├── execution_trace_2025-12-16_22-16-47.txt
│   ├── execution_trace_2025-12-16_22-34-16.txt
│   ├── pipeline_dag_2025-12-16_22-13-31.html
│   ├── pipeline_dag_2025-12-16_22-14-43.html
│   ├── pipeline_dag_2025-12-16_22-15-23.html
│   ├── pipeline_dag_2025-12-16_22-16-47.html
│   └── pipeline_dag_2025-12-16_22-34-16.html
├── samtools
│   ├── final_samtools_coverage_summary.tsv
│   ├── SRR35554603.final.cov.hist
│   ├── SRR35554603.final.cov.txt
│   ├── SRR35554603.final.depth.txt
│   ├── SRR35554603.final.flagstat.txt
│   ├── SRR35554603.final.stats.txt
│   ├── SRR35554603.initial.cov.hist
│   ├── SRR35554603.initial.cov.txt
│   ├── SRR35554603.initial.depth.txt
│   ├── SRR35554603.initial.flagstat.txt
│   └── SRR35554603.initial.stats.txt
├── seqyclean
│   ├── Combined_SummaryStatistics.tsv
│   ├── SRR35554603_clean_PE1.fastq.gz
│   ├── SRR35554603_clean_PE2.fastq.gz
│   └── SRR35554603_clean_SummaryStatistics.tsv
├── software_versions.yml
└── vadr
    ├── combined.fasta
    ├── trimmed.fasta
    ├── vadr.vadr.blastn.fa
    ├── vadr.vadr.cmd
    ├── vadr.vadr.filelist
    ├── vadr.vadr.in.fa
    ├── vadr.vadr.in.fa.ssi
    ├── vadr.vadr.log
    ├── vadr.vadr.PP101943.a.fa
    ├── vadr.vadr.PP101943.align.r1.s0.ifile
    ├── vadr.vadr.PP101943.align.r1.s0.stdout
    ├── vadr.vadr.PP101943.align.r1.s0.stk
    ├── vadr.vadr.PP101943.fa
    ├── vadr.vadr.rpn.cdt.PP101943.indel
    ├── vadr.vadr.rpn.cdt.PP101943.tblout
    ├── vadr.vadr.rpn.cdt.tblout.sort
    ├── vadr.vadr.rpn.cls.blastn.out
    ├── vadr.vadr.rpn.cls.blastn.pretblout
    ├── vadr.vadr.rpn.cls.blastn.summary.txt
    ├── vadr.vadr.rpn.cls.tblout
    ├── vadr.vadr.rpn.cls.tblout.sort
    ├── vadr.vadr.rpn.fa
    ├── vadr.vadr.rpn.fa.ssi
    ├── vadr.vadr.rpn.sub.fa
    ├── vadr.vadr.rpn.sub.fa.ssi
    ├── vadr.vadr.seqstat
    ├── vadr.vadr.std.cdt.PP101943.stdout
    ├── vadr.vadr.std.cdt.PP101943.tblout
    ├── vadr.vadr.std.cdt.tblout.sort
    ├── vadr.vadr.std.cls.stdout
    ├── vadr.vadr.std.cls.tblout
    └── vadr.vadr.std.cls.tblout.sort

```


### Step 6.2: Results for Clinical Samples

Important files: 
- The consensus files are found in `cecret/consensus`. These FASTA files can be uploaded to nextclade, used in a phylogenetic analysis, or any other analysis that uses a FASTA file as input. These are named "`${sample}.consensus.fa`", where sample was a first value of the "sample" column in the sample sheet.
- The nextclade files are found in `cecret/nextclade` and provide detailed information about identified clade (i.e. D8) and quality metrics.
- The vadr files are normally found in `cecret/vadr`. Unfortunately, VADR requires more than 16G of RAM for MeV sequences, and it is unlikely these files can be found if running in Github Codespace. VADR is useful in submitting FASTA files via BANKIT to NCBI, specifically the MULTIFASTA file `cecret/vadr/vadr.vadr.pass.fa` and corresponding annotation file `cecret/vadr/vadr.vadr.pass.tbl`.
- The multiqc file is found at `cecret/multiqc/multiqc_report.html`. This file contains useful graphs summarizing the information obtained in the workflow.
- The summary file is found at `cecret/cecret_results.csv` and should contain key results for each analysis the files went through.

### Step 6.1: Results for Wastewater Samples

Important files:

- The kraken2 report for each input sample found at `cecret/kraken2/*_kraken2_report.txt`. These files are useful in determining how many of the reads are of the expected organism. Cecret allows different ways to input KRAKEN_2 databases, and users should be aware this will impact the observed percentages of reads.
- The multiqc file is found at `cecret/multiqc/multiqc_report.html`. This file contains useful graphs summarizing the information obtained in the workflow.
- The summary file is found at `cecret/cecret_results.csv` and should contain key results for each analysis the files went through.

- The output of Freyja is not currently part of the Cecret workflow (but will likely be included in a future release).

Freyja can be run on the bam files found in the `aligned` subdirectory.

An individual file looks more like the following:
```
summarized      [('Other', 0.9997279990362518)]
lineages        MEASLESgenome-D8
abundances      0.99972800
resid   79.77972736234932
coverage        99.6099156914559
```

More information can be found at https://github.com/UPHL-BioNGS/Cecret/wiki/Output