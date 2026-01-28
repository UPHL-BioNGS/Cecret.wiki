# Config files

## Using config files
The **End User** should not have to change the files in the Cecret repository in order to get the analyses that they need. Nextflow provides a flexible configuration system, which is the recommended way to customize Cecret. Please read nextflow's documentation about config files at [https://www.nextflow.io/docs/latest/config.html](https://www.nextflow.io/docs/latest/config.html?highlight=profile#configuration-file)

The general format of a config file is
```
params.<parameter that needs adjusting> = <what it needs to be adjusted to>
```

Then this config file is used with the workflow via the following
```bash
nextflow run UPHL-BioNGS/Cecret -c <path to custom config file>
```

In general, values specified in a custom config file override the default values defined in the workflow.

## Example usage

In this example case, an end user would like to use this workflow for some amplicon-based library prep of a new virus impacting human health. The end user would need to add in some reference files as well as adjust some of the parameters of the workflow. Their fastq files are already prepared in a sample sheet.

Here's a list of what they want to adjust:
- reference FASTA file
- GFF file
- amplicon scheme BED file
- primer scheme BED file
- remove duplicates
- supply a kraken2 database
- use minimap2 instead of bwa for mapping/alignment
- use docker for container management


Hypothetical config file for this new virus:
```
docker.enabled = true
// Note: `docker.runOptions` is used here to ensure output files are owned by the invoking user.
docker.runOptions = "-u \$(id -u):\$(id -g)"
params.primer_bed = '/Volumes/new_virus/primer_schemes/V9_primer.bed'
params.amplicon_bed = '/Volumes/new_virus/primer_schemes/V9_amplicon.bed'
params.reference_genome = '/Volumes/new_virus/reference.fasta'
params.gff = '/Volumes/new_virus/reference.gff'
params.kraken2 = true
params.kraken2_db = '/Volumes/Kraken2_db/'
params.markdup = true
params.relatedness = true
params.species = 'other'
params.pangolin = false
params.freyja = false
params.nextclade = false
params.vadr = false
params.aligner = 'minimap2'
```

Corresponding usage on the command line

```bash
nextflow run UPHL-BioNGS/Cecret -c new_virus.config --sample_sheet sample_sheet.csv
```

## Multiple config files

Multiple config files can be supplied using multiple `-c` flags, allowing users to layer configurations (e.g. base settings + environment-specific settings).

```bash
nextflow run UPHL-BioNGS/Cecret -c new_virus.config --sample_sheet sample_sheet.csv -c other_settings.config
```

