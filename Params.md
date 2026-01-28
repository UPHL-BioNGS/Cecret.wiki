# Cecret Workflow Parameters

This page documents the main parameters you can adjust when running the Cecret workflow. Defaults assume paired-end Illumina SARS-CoV-2 sequencing with ARTIC primers V5.3.2.

For full details, including all parameters and default values, see the [Cecret config files wiki](https://github.com/UPHL-BioNGS/Cecret/wiki/config) and [nextflow_schema.json](https://github.com/UPHL-BioNGS/Cecret/blob/master/nextflow_schema.json).

---

## 1. Adjusting Parameters

Parameters can be adjusted in two ways:

- **Command-line overrides**: Use `--<param_name> <value>` to override defaults for a single run.  

```bash
nextflow run UPHL-BioNGS/Cecret --relatedness true --fastas fastas
```  
  > This will turn on the multiple sequence alignment and phylogenetic tree workflow.

- **Config files**: For multiple parameter changes or repeated runs, use a config file with `-c <path_to_config>`
```bash
nextflow run UPHL-BioNGS/Cecret -c file.config
```

---

## 2. Common Input Parameters

- **sample_sheet**: CSV with `sample,fastq_1,fastq_2`. Default: none.  
- **reads / single_reads / nanopore**: Optional directories with raw reads.  
- **reference_genome**: Path to reference FASTA.  
- **primer_bed / amplicon_bed / primer_set**: Reference BED files or pre-defined primer sets. Default: `ncov_V5.3.2`.  
- **species**: Workflow species. Options: `sarscov2`, `mpx`, `other`. Default: `sarscov2`.  
- **outdir**: Output directory. Default: `cecret`.  

---

## 3. Workflow Toggles

- **relatedness**: Run alignment + phylogenetic tree. Default: false.  
- **markdup**: Remove duplicates. Default: false.  
- **kraken2**: Run taxonomic classification. Default: true.  
- **freyja**: Run Freyja lineage deconvolution. Default: true.  
- **nextclade**: Run Nextclade QC. Default: true.  
- **pangolin**: Run Pangolin lineage assignment. Default: true.  
- **vadr**: Run VADR QC. Default: true.  

Other toggles include **artic, fastqc, multiqc, samtools_qc, iqtree, heatcluster, phytreeviz**, etc. Most defaults are enabled (true) or disabled (false) depending on the process.

---

## 4. Containers and Profiles

- Profiles enable containerized execution: **docker, singularity, apptainer, podman**.  
- Each profile sets the appropriate container system and runtime options.  
- For example, `-profile docker` will run processes in Docker containers.

---

## 5. Notes

- Short parameter adjustments are easiest on the command line.  
- For complex adjustments (custom primers, reference genomes, or large parameter sets), use a config file.  
- All default process options (aligner, trimmer, cleaner, etc.) are described in the [config wiki page](https://github.com/UPHL-BioNGS/Cecret/wiki/config).  
- Execution reports, timeline, DAG, and trace files are automatically generated in `${params.outdir}/pipeline_info`.

