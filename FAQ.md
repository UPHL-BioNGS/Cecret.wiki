# Frequently Asked Questions (FAQ)

## What do I do if I encounter an error?

**TELL US ABOUT IT!!!**
* [Github issue](https://github.com/UPHL-BioNGS/Cecret/issues)
* Send to someone from UPHL on slack

Be sure to include the command that was used, what config file was used, and what the **Nextflow** error was. The `.nextflow.log` file is very helpful in troubleshooting, but needs to be renamed to something like `nextflow.log.txt` to upload into GitHub issues.

## How can I contribute to this workflow?

We welcome contributions from the community! For those interested in contributing to Cecret, improving the code, or reporting issues, please read the [Contributing Guidelines](https://github.com/UPHL-BioNGS/Cecret/blob/master/CONTRIBUTING.md) for more information on how to get started.

## What is the MultiQC report?

The MultiQC report aggregates results from all samples into one file. Open `cecret/multiqc/multiqc_report.html` in a browser. It contains tables and graphs for:

- General Statistics  
- Samtools stats  
- Samtools flagstats  
- FastQC  
- iVar  
- SeqyClean  
- Fastp  
- Pangolin  
- Kraken2  

Custom sections are added for additional analyses, including Freyja.

## What if I want to test the workflow?

Test profiles download FASTQ files from ENA.
```bash
nextflow run UPHL-BioNGS/Cecret -profile {docker or singularity},test
```

Another resource is the CDC SARS-CoV-2 datasets for benchmarking:  

- Non-VoIVoC: https://github.com/CDCgov/datasets-sars-cov-2/blob/master/datasets/sars-cov-2-nonvoivoc.tsv  
- VoIVoC: https://github.com/CDCgov/datasets-sars-cov-2/blob/master/datasets/sars-cov-2-voivoc.tsv  
- Failed QC: https://github.com/CDCgov/datasets-sars-cov-2/blob/master/datasets/sars-cov-2-failedQC.tsv  

Expected run time: ~42 minutes using 250 GB RAM, 48 CPUs, with `params.maxcpus = 8` and `params.medcpus = 4`. Total CPU time: ~25.8 CPU hours.

A list of tutorials can be found at https://github.com/UPHL-BioNGS/Cecret/wiki/Tutorials

## What if I just want to annotate some SARS-CoV-2 fastas with pangolin, freyja, nextclade and vadr?
```
# for a collection of FASTA files
nextflow run UPHL-BioNGS/Cecret -profile singularity --fastas <directory with fastas>

# for a collection of FASTA and MULTIFASTA files
nextflow run UPHL-BioNGS/Cecret -profile singularity --fastas <directory with fastas> --multifastas <directory with multifastas>
```

## How do I compare sequences or create a phylogenetic tree?

```bash
# for FASTAs and multifastas
nextflow run UPHL-BioNGS/Cecret -profile singularity --relatedness true --fastas <directory> --multifastas <directory>  
# for paired-end FASTQ files, single-end FASTQ files, and FASTAs
nextflow run UPHL-BioNGS/Cecret -profile singularity --relatedness true --fastas <directory> --multifastas <directory> --reads <directory> --single_reads <directory>
```

## Is there a way to determine if certain amplicons are failing?

### With ACI

ACI is disabled by default because of how long it takes to run, it can be enabled by setting `params.aci` to `true`.

```bash
nextflow run UPHL-BioNGS/Cecret <everything else that would normally be run> --aci 
```

ACI is disabled by default. Enable with `params.aci = true`.  
Output is in `cecret/aci`:

- amplicon_depth.csv: rows = samples, columns = primers, values = reads mapping to amplicon  
- amplicon_depth.png: boxplot visualization  

### With samtools ampliconstats

`cecret/samtools_ampliconstats` contains one file per sample.  
Row 126 (`FDEPTH`) has a column per amplicon. Combine all samples with:

grep "^FDEPTH" cecret/samtools_ampliconstats/* > samtools_ampliconstats_all.tsv  

Corresponding images are in `cecret/samtools_plot_ampliconstats`.

```
grep "^FDEPTH" cecret/samtools_ampliconstats/* > samtools_ampliconstats_all.tsv
```

There are corresponding images in `cecret/samtools_plot_ampliconstats` for each sample.

## What is the difference between `params.amplicon_bed` and `params.primer_bed`?

- `primer_bed`: coordinates for each **primer**  
- `amplicon_bed`: coordinates for each **intended amplicon**  

For custom primers, provide your own primer BED file.

The primer BED file is the file with the start and stop of each **primer** sequence.

```
$ head configs/artic_V3_nCoV-2019.primer.bed
MN908947.3	30	54	nCoV-2019_1_LEFT	nCoV-2019_1	+
MN908947.3	385	410	nCoV-2019_1_RIGHT	nCoV-2019_1	-
MN908947.3	320	342	nCoV-2019_2_LEFT	nCoV-2019_2	+
MN908947.3	704	726	nCoV-2019_2_RIGHT	nCoV-2019_2	-
MN908947.3	642	664	nCoV-2019_3_LEFT	nCoV-2019_1	+
MN908947.3	1004	1028	nCoV-2019_3_RIGHT	nCoV-2019_1	-
MN908947.3	943	965	nCoV-2019_4_LEFT	nCoV-2019_2	+
MN908947.3	1312	1337	nCoV-2019_4_RIGHT	nCoV-2019_2	-
MN908947.3	1242	1264	nCoV-2019_5_LEFT	nCoV-2019_1	+
MN908947.3	1623	1651	nCoV-2019_5_RIGHT	nCoV-2019_1	-
```
The amplicon BED file is the file with the start and stop of each intended **amplicon**.
```
$ head configs/artic_V3_nCoV-2019.insert.bed <==
MN908947.3	54	385	1	1	+
MN908947.3	342	704	2	2	+
MN908947.3	664	1004	3	1	+
MN908947.3	965	1312	4	2	+
MN908947.3	1264	1623	5	1	+
MN908947.3	1595	1942	6	2	+
MN908947.3	1897	2242	7	1	+
MN908947.3	2205	2568	8	2	+
MN908947.3	2529	2880	9	1	+
MN908947.3	2850	3183	10	2	+
```
Due to the many varieties of primer BED files, it is best if the **End User** supplied this file for custom primer sequences.

## What if I am using an amplicon-based library that is not SARS-CoV-2?

First of all, this is a great thing! [Let us know](https://github.com/UPHL-BioNGS/Cecret/issues) if tools specific for your organism should be added to this workflow. There are already options for 'mpx' and 'other' species.

Change the following in your config:

- `params.reference_genome`  
- `params.primer_bed`  
- `params.species = 'other'`  

Then run the workflow normally.

Some examples have been created for these kinds of scenarios that are listed at https://github.com/UPHL-BioNGS/Cecret/wiki/Tutorials

## How do I fix the "paired reads have different names" error?

This error is from bwa. It looks something like this.

```
ERROR ~ Error executing process > 'CECRET:CONSENSUS:BWA (ERR5743893)'

Caused by:
  Process `CECRET:CONSENSUS:BWA (ERR5743893)` terminated with an error exit status (1)


Command executed:

  mkdir -p bwa logs/CECRET:CONSENSUS:BWA
  log=logs/CECRET:CONSENSUS:BWA/ERR5743893.101b24c2-b3f5-4bae-bb0e-fe153c0aa747.log
  
  # time stamp + capturing tool versions
  date > $log
  echo "bwa $(bwa 2>&1 | grep Version )" >> $log
  bwa_version=$(bwa 2>&1 | grep Version | awk '{print $NF}')
  
  # index the reference fasta file
  bwa index MN908947.3.fasta
  
  # bwa mem command
  bwa mem        -t 12       MN908947.3.fasta       ERR5743893_clean_PE1.fastq.gz ERR5743893_clean_PE2.fastq.gz       > bwa/ERR5743893.sam
  
  cat <<-END_VERSIONS > versions.yml
  "CECRET:CONSENSUS:BWA":
    bwa: $(bwa 2>&1 | grep Version | awk '{print $NF}')
    container: staphb/bwa:0.7.19
  END_VERSIONS

Command exit status:
  1

Command output:
  (empty)

Command error:
  [bwa_index] Pack FASTA... 0.00 sec
  [bwa_index] Construct BWT for the packed sequence...
  [bwa_index] 0.01 seconds elapse.
  [bwa_index] Update BWT... 0.00 sec
  [bwa_index] Pack forward-only FASTA... 0.00 sec
  [bwa_index] Construct SA from BWT and Occ... 0.00 sec
  [main] Version: 0.7.19-r1273
  [main] CMD: bwa index MN908947.3.fasta
  [main] Real time: 0.018 sec; CPU: 0.011 sec
  [M::bwa_idx_load_from_disk] read 0 ALT contigs
  [M::process] read 333450 sequences (65032307 bp)...
  [M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (1, 161952, 81, 9)
  [M::mem_pestat] skip orientation FF as there are not enough pairs
  [M::mem_pestat] analyzing insert size distribution for orientation FR...
  [M::mem_pestat] (25, 50, 75) percentile: (381, 387, 393)
  [M::mem_pestat] low and high boundaries for computing mean and std.dev: (357, 417)
  [M::mem_pestat] mean and std.dev: (389.66, 10.23)
  [M::mem_pestat] low and high boundaries for proper pairs: (345, 431)
  [M::mem_pestat] analyzing insert size distribution for orientation RF...
  [M::mem_pestat] (25, 50, 75) percentile: (3275, 7351, 8711)
  [M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 19583)
  [M::mem_pestat] mean and std.dev: (5738.27, 3096.21)
  [M::mem_pestat] low and high boundaries for proper pairs: (1, 25019)
  [M::mem_pestat] skip orientation RR as there are not enough pairs
  [M::mem_pestat] skip orientation RF
  [mem_sam_pe] paired reads have different names: "ERR5743893.198327", "ERR5743893.198566"

Work dir:
  /Volumes/NGS_2/Bioinformatics/eriny/testing_cecret/2025-06-24/work/75/d0edc6e410e2b2d18ab5dc00f2a12e

Container:
  staphb/bwa:0.7.19

Tip: when you have fixed the problem you can continue the execution adding the option `-resume` to the run command line

 -- Check '.nextflow.log' file for details
```

There is not an option to fix this in the workflow, but reads can be pre-processed with something like BBTools' [repair.sh](https://archive.jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/repair-guide/). 

```bash
repair.sh in1=broken1.fq in2=broken2.fq out1=fixed1.fq out2=fixed2.fq outs=singletons.fq repair
```

Then the `fixed` files can be used as input.


This is generally due to how the FASTQ files were created.

Alternatively, switching to using minimap2 instead of bwa will bypass this. 

```bash
nextflow run UPHL-BioNGS/Cecret <normal flags and params> --aligner minimap2
```

## What if I need to filter out human reads, or I only want reads that map to my reference?

Although not perfect, if `'params.filter = true'`, then only the reads that were mapped to the reference are returned. This _should_ eliminate all human contamination (as long as human is not part of the supplied reference) and all "problematic" incidental findings.

## I only want a consensus FASTA. How do I remove all extras?

Set optional outputs to false in a config file:

```
params.species = 'none'
params.fastqc = false
params.ivar_variants = false
params.samtools_stats = false
params.samtools_coverage = false
params.samtools_depth = false
params.samtools_flagstat = false
params.samtools_ampliconstats = false
params.samtools_plot_ampliconstats = false
params.aci = false
params.pangolin = false
params.freyja = false
params.nextclade = false
params.vadr = false
params.multiqc = false
```
And, yes, this means I added some bells and whistles so the **End User** could turn off the bells and whistles. /irony

## Can I get images of my SNPs and indels?

Yes, set `params.igv_reports = true`.

## Where did the SAM files go?

SAM files remain in the Nextflow work directory. Only BAM files are published due to size.

## Where did the *err files go?

Personally, we liked having `stderr` saved to a file because some of the tools using in this workflow print to `stderr` instead of `stdout`. We have found, however, that this puts all the error text into a file, which a lot of new-to-nextflow users had a hard time finding. It was easier to assist and troubleshoot with **End Users** when `stderr` was printed normally.

## How do I resume a failed workflow?

Use the `-resume` flag:  
```bash
nextflow run UPHL-BioNGS/Cecret <flags> -resume
```

## Can I use a custom reference genome?

Set `params.reference_genome` to your genome FASTA. Update `params.species` and `params.primer_bed` if needed.

## What happens if Nextflow reports missing parameters?

Check your `nextflow.config` and any profile-specific config files. Some parameters are required depending on the chosen profile.

## How can I troubleshoot multi-sample failures?

Check `{params.outdir}/pipeline_info/`:

- timeline-*.html: process timelines  
- report-*.html: commands and resource usage  
- trace-*.txt: full execution trace

## Future development of Cecret

Cecret is actively maintained to ensure stability and support, but no new features are being added at this time. Our current focus is on building tutorials, example datasets, and guidance to help users run the workflow effectively.

