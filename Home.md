# Welcome to the CECRET wiki!

**C**onsensus **E**xtraction and **C**ontig **R**econstruction using **E**nriched libraries against a **T**emplate (CECRET)


```mermaid
---
CECRET
---
flowchart LR

subgraph INPUT
    FASTQ[FASTQ reads]
end

subgraph PREP[Pre-processing]
    CLEANING[Read cleaning / QC]
end

subgraph MAP[Mapping]
    ALIGN[Alignment to reference FASTA]
    TRIM[Primer trimming]
end

subgraph OUTPUT
    CONS[Consensus FASTA]
end

FASTQ --> CLEANING --> ALIGN --> TRIM --> CONS

```


## Introduction

This workflow is intended for amplicon-based NGS libraries and a single reference genome. There are options to skip primer removal, but there are no options to skip alignment to a reference. 

Several [references](https://github.com/UPHL-BioNGS/Cecret/tree/master/genomes) and [primer schemes](https://github.com/UPHL-BioNGS/Cecret/tree/master/schema) are supplied with this workflow and are listed in their corresponding subspecies workflows. More can be added if the reference is small. Please [submit an issue](https://github.com/UPHL-BioNGS/Cecret/issues) to let us know what else we should include.

The primer scheme BED file and reference FASTA file may also be supplied by the end user.

It is possible to use this workflow to simply annotate FASTA files generated from any workflow or downloaded from [GISAID](https://www.gisaid.org/) or [NCBI](https://www.ncbi.nlm.nih.gov/sars-cov-2/). There are also options for multiple sequence alignment (MSA) and phylogenetic tree creation from the FASTA files.

CECRET is also part of the [staphb-toolkit](https://github.com/StaPH-B/staphb_toolkit).

### History

CECRET was originally developed by [@erinyoung](https://github.com/erinyoung) at the [Utah Public Health Laboratory](https://uphl.utah.gov/) for SARS-COV-2 sequencing with the [ARTIC](https://artic.network/ncov-2019/ncov2019-bioinformatics-sop.html)/Illumina hybrid library prep workflow for MiSeq data with protocols [here](https://www.protocols.io/view/sars-cov-2-sequencing-on-illumina-miseq-using-arti-bffyjjpw) and [here](https://www.protocols.io/view/sars-cov-2-sequencing-on-illumina-miseq-using-arti-bfefjjbn). This Nextflow workflow, however, is flexible enough to support many additional organisms and primer schemes as long as the reference genome is "_small_" and "_good enough_." In 2022, [@tives82](https://github.com/tives82) added in contributions for Monkeypox virus, including converting IDT's primer scheme to NC_063383.1 coordinates. We are grateful to everyone that has contributed to this repo.

### Library preparation considerations

The library preparation method greatly impacts which bioinformatic tools are recommended for creating a consensus sequence. For example, amplicon-based library preparation methods will require primer trimming and an elevated minimum depth for base calling. Some bait-derived library preparation methods have a PCR amplification step, and PCR duplicates will need to be removed. These differences add complexity and result in several (admittedly confusing) options within this workflow. Please submit an [issue](https://github.com/UPHL-BioNGS/Cecret/issues) if/when you run into issues.

## Dependencies

- [Nextflow](https://www.nextflow.io/docs/latest/getstarted.html)
- [Singularity](https://singularity.lbl.gov/install-linux) or [Docker](https://docs.docker.com/get-docker/) - set the profile as singularity or docker during runtime

## Quickstart
The default usage of CECRET is to run on FASTQ files for SARS-CoV-2 sequencing.

```
nextflow run UPHL-BioNGS/Cecret -profile singularity --reads reads 
```

There are a lot of ways this workflow can be adjusted. CECRET includes 100+ parameters, which is a lot of text to read through. We've divided this wiki into sections of reading, but please [create an issue](https://github.com/UPHL-BioNGS/Cecret/issues) if something is unclear.

A selection of wiki pages:
- [Usage](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage)
- [Interpreting results from this workflow]()
- [SARS-CoV-2]()
  - [Consensus generation and lineage calling from Illumina reads]()
    - [Single-end]()
    - [Paired-end]()
  - [Consensus generation and lineage calling from Nanopore reads with an ARTIC-like primer scheme]()
  - [Starting with FASTA files]()
  - [Phylogenetic analysis]()
  - [Wastewater sequencing]()
- [MPOX]()
  - [Consensus generation and lineage calling from Illumina reads]()
  - [Lineage determination from nextclade and vadr quality assessment]()
  - [Phylogenetic analysis of samples with multiple sequence alignment, phylogenetic tree creation, and snp matrix creation]()
- ["Other" organisms]()
  - [Consensus generation]()
  - [Lineage determination from nextclade for supported organisms]()
  - [lycanthropy example]()
- [General information]()
  - [Designing a ARTIC-like primer scheme and formatting a BED file]()
  - [Choosing a reference genome and corresponding GFF file]()
  - [Deciding if CECRET is right for an organism]()
  - [Frequently Asked Questions (FAQ)](https://github.com/UPHL-BioNGS/Cecret/wiki/FAQ)

A complete list of all params with their default values can be found in [Cecret/nextflow_schema.json](https://github.com/UPHL-BioNGS/Cecret/blob/master/nextflow_schema.json)

## References

[CECRET](https://github.com/UPHL-BioNGS/Cecret) is a [Nextflow](https://www.nextflow.io/) workflow that integrates a variety of external tools. This workflow would not be possible without the following software packages and resources.

- [aci](https://github.com/erinyoung/ACI) – Estimates sequencing depth across amplicons
- [ARTIC Network](https://github.com/artic-network) – Tools and resources for amplicon-based viral sequencing, including alignment and consensus generation for Nanopore reads
- [bbnorm](https://archive.jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbnorm-guide/) – Normalizes read depth prior to alignment
- [bwa](http://bio-bwa.sourceforge.net/) – Aligns short reads to a reference genome
- [fastp](https://github.com/OpenGene/fastp) – Performs read trimming, filtering, and quality control; optional faster alternative to SeqyClean
- [FastQC](https://github.com/s-andrews/FastQC) – Generates per-sample quality control metrics
- [freyja](https://github.com/andersen-lab/Freyja) – Estimates relative abundances of SARS-CoV-2 lineages in mixed samples
- [heatcluster](https://github.com/DrB-S/heatcluster) – Visualizes SNP matrices using hierarchical clustering
- [igv-reports](https://github.com/igvteam/igv-reports) – Generates IGV-compatible HTML reports
- [IQ-TREE](http://www.iqtree.org/) – Builds phylogenetic trees using maximum likelihood methods
- [iVar](https://andersen-lab.github.io/ivar/html/manualpage.html) – Trims primers, calls variants, and generates consensus sequences
- [Kraken2](https://ccb.jhu.edu/software/kraken2/) – Performs taxonomic classification of sequencing reads
- [MAFFT](https://mafft.cbrc.jp/alignment/software/) – Generates multiple sequence alignments
- [minimap2](https://github.com/lh3/minimap2) – Aligns long or short reads to a reference genome; alternative to BWA
- [MultiQC](https://multiqc.info/) – Aggregates QC results from multiple tools into a single report
- [Nextclade](https://clades.nextstrain.org/) – Assigns clades and performs quality assessment for viral genomes
- [Pangolin](https://github.com/cov-lineages/pangolin) – Assigns SARS-CoV-2 Pango lineages
- [pango_aliasor](https://github.com/corneliusroemer/pango_aliasor) – Resolves Pango lineage aliases to their parent lineages
- [phyTreeViz](https://github.com/moshi4/phyTreeViz) – Visualizes phylogenetic trees
- [samtools](http://www.htslib.org/) – Manipulates SAM/BAM files, generates QC metrics, and supports optional primer trimming and duplicate marking
- [SeqyClean](https://github.com/ibest/seqyclean) – Cleans and filters sequencing reads
- [snp-dists](https://github.com/tseemann/snp-dists) – Calculates SNP distances between aligned sequences
- [VADR](https://github.com/ncbi/vadr) – Annotates viral FASTA files and performs NCBI-style validation checks