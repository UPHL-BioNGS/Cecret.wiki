## Config files

**A FILE THAT THE END USER CAN COPY AND EDIT IS FOUND AT [configs/cecret_config_template.config](configs/cecret_config_template.config)**

To get a copy of the config file, the **End User** can use the following command. This creates an `edit_me.config` file in the current directory.
```
nextflow run UPHL-BioNGS/Cecret --config_file true
```

This file contains all of the configurable parameters with their default values. Use `'-c'` to specify the edited config file. 

### Using config files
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

If the **End User** is using some sort of cloud or HPC setup, it is highly recommended that this file is copied and edited appropriately. A limited list of parameters is listed below:

### Input and output directories
* params.reads = workflow.launchDir + '/reads'
* params.single_reads = workflow.launchDir + '/single_reads'
* params.fastas = workflow.launchDir + '/fastas'
* params.multifastas = workflow.launchDir + '/multifastas'
* params.outdir = workflow.launchDir + '/cecret'

## Other useful nextflow options
* To "resume" a workflow, use `-resume` with the nextflow command
* To create a report, use `-with-report` with the nextflow command
* To use nextflow tower, use `-with-tower` with the nextflow command (reports will not be available for download from nextflow tower using this method)