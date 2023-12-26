# Config files

**A FILE THAT THE END USER CAN COPY AND EDIT IS FOUND AT [configs/cecret_config_template.config](configs/cecret_config_template.config)**

To get a copy of the config file, the **End User** can use the following command. This creates an `edit_me.config` file in the current directory.
```
nextflow run UPHL-BioNGS/Cecret --config_file true
```

This file contains all of the configurable parameters with their default values. Use `'-c'` to specify the edited config file. 

## Using config files
The **End User** should not have to change the files in the Cecret repository in order to get the analyses that they need. Nextflow has a wonderful system of config files, which are recommended. Please read nextflow's documentation about config files at [https://www.nextflow.io/docs/latest/config.html](https://www.nextflow.io/docs/latest/config.html?highlight=profile#configuration-file)

The general format of a config file is
```
param.<parameter that needs adjusting> = <what it needs to be adjusted to>
```

Then this config file is used with the workflow via the following
```
nextflow run UPHL-BioNGS/Cecret -c <path to custom config file>
```

In theory, the values specified in this config file will be used over the defaults set in the workflow.

If the **End User** is using some sort of cloud or HPC setup, it is highly recommended that this file is copied and edited appropriately.

## Example usage

In this example case, an end user would like to use this workflow for some amplicon-based library prep of the virus that causes zombification, ZOM25. The end user would need to add in some reference files as well as adjust some of the parameters of the workflow. Their fastq files are already prepared in a sample sheet.

Here's a list of what they want to adjust:
- reference file
- gff file
- amplicon scheme bedfile
- primer scheme bedfile
- remove duplicates
- supply a kraken2 database
- use minimap2 instead of bwa for mapping/alignment
- use docker for container management


Hypothetical config file for ZOM25:
```
docker.enabled = true
docker.runOptions = "-u \$(id -u):\$(id -g)"
params.primer_bed = '/Volumes/ZOM25/primer_schemes/V9_primer.bed'
params.amplicon_bed = '/Volumes/ZOM25/primer_schemes/V9_amplicon.bed'
params.reference_genome = '/Volumes/ZOM25/reference.fasta'
params.gff = '/Volumes/ZOM25/reference.gff'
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
```
nextflow run UPHL-BioNGS/Cecret -c ZOM25.config --sample_sheet sample_sheet.csv
```

