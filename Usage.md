# Usage

This workflow requires input files, and there are multiple ways to specify which inputs should be used:
- using files in [directories](https://github.com/UPHL-BioNGS/Cecret/wiki/Input#files-from-directories)
- using files specified in a [sample sheet](https://github.com/UPHL-BioNGS/Cecret/wiki/Input#using-a-sample-sheet)
- using params, directories and files specified in a [config file](https://github.com/UPHL-BioNGS/Cecret/wiki/config)

## Contents
- [Running Cecret](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage/_edit#running-cecret)
- [Results and outputs](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage/_edit#results-and-outputs)
- [Primer and amplicon bedfiles](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage/_edit#primer-and-amplicon-bed-files)
- [Nextclade datasets](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage/_edit#nextclade-datasets)
- [Depth and duplicate handling](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage/_edit#depth-and-duplicate-handling)
- [Optional toggles](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage/_edit#optional-toggles)
- [Relatedness analysis](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage/_edit#relatedness-analysis)
- [Kraken2 classification](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage/_edit#kraken2-classification)
- [Relatedness analysis](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage/_edit#relatedness-analysis)
- [Other useful Nextflow options](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage/_edit#other-useful-nextflow-options)

## Running Cecret

```
# using singularity on paired-end reads in a directory called 'reads'
nextflow run UPHL-BioNGS/Cecret -profile singularity --reads <directory to reads>

# using docker on samples specified in SampleSheet.csv
nextflow run UPHL-BioNGS/Cecret -profile docker --sample_sheet SampleSheet.csv

# using a config file containing all inputs
nextflow run UPHL-BioNGS/Cecret -c file.config
```

More information can be found on the [input FASTQ files](https://github.com/UPHL-BioNGS/Cecret/wiki/Input) page of this wiki.

## Results and outputs
Results are roughly organized as `params.outdir/<analysis>/sample.result/`

A file summarizing all results is found in `'params.outdir'/cecret_results.csv` and `'params.outdir'/cecret_results.txt`.

Consensus sequences can be found in `'params.outdir'/consensus` and end with `*.consensus.fa`.

More information can be found on the [results](https://github.com/UPHL-BioNGS/Cecret/wiki/Output) page of this wiki.

## Primer and amplicon BED files
The default primer scheme of the 'Cecret' workflow is the '5.3.2' primer scheme developed by [artic network for SARS-CoV-2](https://artic.network/about). Prior releases may have used a different default, which can affect consensus comparability across runs. The original primer and amplicon BED files can be found at [artic's github repo](https://github.com/artic-network/artic-ncov2019/tree/master/primer_schemes/nCoV-2019) and can be used instead of the included files. 

Setting primers with a parameter on the command line (these can also be defined in a config file)
```
# using artic V3 primers
nextflow run UPHL-BioNGS/Cecret -profile singularity --primer_set 'ncov_V3'

# using artic V4 primers
nextflow run UPHL-BioNGS/Cecret -profile singularity --primer_set 'ncov_V4'

# using artic V4.1 primers
nextflow run UPHL-BioNGS/Cecret -profile singularity --primer_set 'ncov_V4.1'

# using artic V5.3.2 primers
nextflow run UPHL-BioNGS/Cecret -profile singularity --primer_set 'ncov_V5.3.2'
```

Some "Midnight" primers are also included and can be set with `midnight_idt_V1`, `midnight_ont_V1`, `midnight_ont_V2`, `midnight_ont_V3`.

It is still possible to set 'params.primer_bed' and 'params.amplicon_bed' via the command line or in a config file with the path to the corresponding file.

## Nextclade datasets
It has been requested by some of our more sophisticated colleagues to include a way to upload a nextclade dataset separately. This scenario is possible in some cloud systems that do not allow downloading from outside sources or the use of custom nextclade dataset. To accommodate this, there are two options:
1. Use the sars.zip file in [data](https://github.com/UPHL-BioNGS/Cecret/tree/master/data). This is generally a recent nextclade dataset for SARS-CoV-2. To use this included dataset, `params.download_nextclade_dataset` must be set to false in either the command line of in a config file.

```
nextflow run UPHL-BioNGS/Cecret -profile singularity --sample_sheet input.csv --download_nextclade_dataset false
```

This included dataset, however, will only be as current as Cecret's maintainers are able to upload it. There is a GitHub actions that should attempt to update the [nextclade dataset every Tuesday](https://github.com/UPHL-BioNGS/Cecret/blob/master/.github/workflows/update_nextclade.yml), but this still has to be merged and go through testing. The end user can also create a nextclade dataset, and then feed that into this workflow with `params.predownloaded_nextclade_dataset`.

To create the nextclade dataset with nextclade
```
nextclade dataset get --name sars-cov-2 --output-zip sars.zip
```

To use with Cecret
```
nextflow run UPHL-BioNGS/Cecret -profile singularity --sample_sheet input.csv --predownloaded_nextclade_dataset sars.zip
```

Or the corresponding params can be set in a config file.

## Depth and duplicate handling

Sequencing has an intrinsic amount of error for every predicted base on a read. This error is reduced the more reads there are. As such, there is a minimum amount of depth that is required to call a base with iVar consensus, iVar variants, and bcftools variants. The main assumption of using this workflow is that the virus is clonal (i.e. only one infection represented in a sample) and created via PCR amplified libraries. The default depth for calling bases or finding variants is set with 'params.minimum_depth' with the default value being `'params.minimum_depth = 100'`. This parameter can be adjusted by the **END USER** in a config file or on the command line.

A corresponding parameter is 'params.mpileup_depth' (default of `'params.mpileup_depth = 8000'`), which is the number of reads that samtools (used by iVar) or bcftools uses to put into memory for any given position. If the **END USER** is experiencing memory issues, this number may need to be decreased.

### Duplicate handling
For library preparation methods with baits followed by PCR amplification, it is recommended to remove duplicate reads. For most other methods, removing duplicates will generally not harm anything. To remove duplicates, set the `'params.markdup'` to true. This removes duplicate reads from the aligned SAM file, which is before the primer trimming and after the filter processes. This will likely enable a lower minimum depth for variant calling (default is 100).

On the command line:
```
nextflow run UPHL-BioNGS/Cecret -profile singularity --markdup true --minimum_depth 10
```

In a config file:
```
params.markdup = true
params.minimum_depth = 10
```

### Other library prep methods

There are amplicon-based methods, bait, and amplicon-bait hybrid library preparation methods which increases the portion of reads for a relevant organism. If there is a common preparation for the **End User**, please submit an [issue](https://github.com/UPHL-BioNGS/Cecret/issues), and we can create a profile or config file. Remember that the bedfiles for the primer schemes and amplicons MUST match the reference. 

## Optional toggles

### Using fastp to clean reads instead of seqyclean

```
nextflow run UPHL-BioNGS/Cecret -profile singularity --cleaner fastp
```

Or set `params.cleaner = 'fastp'` in a config file

### Using samtools to trim amplicons instead of iVar

```
nextflow run UPHL-BioNGS/Cecret -profile singularity --trimmer samtools
```

Or set `params.trimmer = 'samtools'` in a config file

### Skipping primer trimming completely

```
nextflow run UPHL-BioNGS/Cecret -profile singularity --trimmer none
```

Or set `params.trimmer = 'none'` in a config file

### Using minimap2 to align reads instead of bwa

```
nextflow run UPHL-BioNGS/Cecret -profile singularity --aligner minimap2
```

Or set `params.aligner = 'minimap2'` in a config file

## Relatedness analysis

To create a multiple sequence alignment and corresponding phylogenetic tree and SNP matrix, set `params.relatedness = true` or

```
nextflow run UPHL-BioNGS/Cecret -profile singularity --relatedness true
```

## Kraken2 classification

Cecret already uses an image with a viral-focused database created by the Kraken2 team. The Kraken2 database will impact how reads are classified, and users may want more control over this step. Cecret allows using a decompressed directory containing the Kraken2 database files. Steps on how to include this is as follows:

Step 1. Get a kraken2 database

```
mkdir kraken2_db
cd kraken2_db
wget https://genome-idx.s3.amazonaws.com/kraken/k2_standard_08gb_20230605.tar.gz
tar -zxvf minikraken2_v2_8GB_201904.tgz
```

Step 2. Set the parameters accordingly

```
params.kraken2 = true
params.kraken2_db = 'kraken2_db'
```

## Other useful Nextflow options

- To "resume" a workflow, use `-resume` with the Nextflow command
- To create a report, use `-with-report` with the Nextflow command
- To use Nextflow tower/Seqera Platform, use `-with-tower` with the Nextflow command (reports will not be available for download using this method, but run monitoring will work)