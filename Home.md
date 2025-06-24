# Welcome to the Cecret wiki!

**C**onsensus **E**xtraction and **C**ontig **R**econstruction using **E**nriched libraries against a **T**emplate (CECRET)


```mermaid
---
Cecret
---
flowchart LR
fastq --> cleaning
cleaning --> A[alignment to reference]
A --> B[primer trimming according to primer schema]
B --> consensus
```


## Introduction

This workflow is for intended for amplicon-based NGS libraries and a single reference. There are options to skip primer removal, but there are no options to skip alignment to a reference. 

There are several [references](https://github.com/UPHL-BioNGS/Cecret/tree/master/genomes) and [primer schemes](https://github.com/UPHL-BioNGS/Cecret/tree/master/schema) supplied with this workflow which are listed in their corresponding subspecies workflow. More can be added if the reference is small. Please [submit an issue](https://github.com/UPHL-BioNGS/Cecret/issues) to let us know what else we should include.

The primer scheme and reference fasta file may also be supplied by the end user.

It is possible to use this workflow to simply annotate fastas generated from any workflow or downloaded from [GISAID](https://www.gisaid.org/) or [NCBI](https://www.ncbi.nlm.nih.gov/sars-cov-2/). There are also options for multiple sequence alignment (MSA) and phylogenetic tree creation from the fasta files.

Cecret is also part of the [staphb-toolkit](https://github.com/StaPH-B/staphb_toolkit).

### History

Cecret was originally developed by [@erinyoung](https://github.com/erinyoung) at the [Utah Public Health Laborotory](https://uphl.utah.gov/) for SARS-COV-2 sequencing with the [artic](https://artic.network/ncov-2019/ncov2019-bioinformatics-sop.html)/Illumina hybrid library prep workflow for MiSeq data with protocols [here](https://www.protocols.io/view/sars-cov-2-sequencing-on-illumina-miseq-using-arti-bffyjjpw) and [here](https://www.protocols.io/view/sars-cov-2-sequencing-on-illumina-miseq-using-arti-bfefjjbn). This nextflow workflow, however, is flexible for many additional organisms and primer schemes as long as the reference genome is "_small_" and "_good enough_." In 2022, [@tives82](https://github.com/tives82) added in contributions for Monkeypox virus, including converting IDT's primer scheme to NC_063383.1 coordinates. We are grateful to everyone that has contributed to this repo.

### Library preparation considerations

The library preparation method greatly impacts which bioinformatic tools are recommended for creating a consensus sequence. For example, amplicon-based library preparation methods will required primer trimming and an elevated minimum depth for base-calling. Some bait-derived library preparation methods have a PCR amplification step, and PCR duplicates will need to be removed. This has added complexity and several (admittedly confusing) options to this workflow. Please submit an [issue](https://github.com/UPHL-BioNGS/Cecret/issues) if/when you run into issues.

## Dependencies

- [Nextflow](https://www.nextflow.io/docs/latest/getstarted.html)
- [Singularity](https://singularity.lbl.gov/install-linux) or [Docker](https://docs.docker.com/get-docker/) - set the profile as singularity or docker during runtime

## Quickstart
The default usage of Cecret is to run on fastq files for SARS-CoV-2 sequencing.

```
nextflow run UPHL-BioNGS/Cecret -profile singularity --reads reads 
```

There are a lot of ways this workflow can be adjusted. Cecret includes 100+ parameters, which is a lot of text to read through. We've divided this wiki into sections of reading, but please [create an issue](https://github.com/UPHL-BioNGS/Cecret/issues) if something is unclear.

A selection of wiki pages:
- [Usage](https://github.com/UPHL-BioNGS/Cecret/wiki/Usage)
- [Interpreting results from this workflow]()
- [SARS-CoV-2]()
  - [Consensus generation and lineage calling from Illumina reads]()
    - [Single-end]()
    - [Paired-end]()
  - [Consensus generation and lineage calling from nanopore reads with an artic-like primer scheme]()
  - [Starting with fasta files]()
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
  - [Designing a artic-like primer scheme and formatting a bedfile]()
  - [Choosing a reference genome and corresponding gff file]()
  - [Deciding if Cecret is right for an organism]()
  - [Frequently Asked Questions (FAQ)](https://github.com/UPHL-BioNGS/Cecret/wiki/FAQ)

A complete list of all params with their default values can be found in (Cecret/nextflow_schema.json)[https://github.com/UPHL-BioNGS/Cecret/blob/master/nextflow_schema.json]

## References

Cecret is a nextflow workflow that strings together a variety of tools, and would not be possible without them.

- [aci](https://github.com/erinyoung/ACI) - for depth estimation over amplicons
- [artic network](https://github.com/artic-network) - for aligning and consensus creation of nanopore reads
- [bbnorm](https://archive.jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbnorm-guide/) - for normalizing reads prior to alignment
- [bwa](http://bio-bwa.sourceforge.net/) - for aligning reads to the reference
- [fastp](https://github.com/OpenGene/fastp) - for cleaning reads ; optional, faster alternative to seqyclean
- [fastqc](https://github.com/s-andrews/FastQC) - for QC metrics
- [freyja](https://github.com/andersen-lab/Freyja) - for multiple SARS-CoV-2 lineage classifications
- [heatcluster](https://github.com/DrB-S/heatcluster) - for visualization of a SNP matrix
- [igv-reports](https://github.com/igvteam/igv-reports) - for creating igv-reports for each suspected variant
- [iqtree2](http://www.iqtree.org/) - for phylogenetic tree generation (optional, relatedness must be set to "true")
- [ivar](https://andersen-lab.github.io/ivar/html/manualpage.html) - calling variants and creating a consensus fasta; optional primer trimmer
- [kraken2](https://ccb.jhu.edu/software/kraken2/) - for read classification
- [mafft](https://mafft.cbrc.jp/alignment/software/) - for multiple sequence alignment (optional, relatedness must be set to "true")
- [minimap2](https://github.com/lh3/minimap2) - an alternative to bwa
- [multiqc](https://multiqc.info/) - summary of results
- [nextclade](https://clades.nextstrain.org/) - for SARS-CoV-2 clade classification
- [pangolin](https://github.com/cov-lineages/pangolin) - for SARS-CoV-2 lineage classification
- [pango_aliasor](https://github.com/corneliusroemer/pango_aliasor) - to identify parent pangolin lineages
- [phytreeviv](https://github.com/moshi4/phyTreeViz) - for visualization of the phylogenetic tree
- [samtools](http://www.htslib.org/) - for QC metrics and sorting; optional primer trimmer; optional converting bam to fastq files; optional duplication marking
- [seqyclean](https://github.com/ibest/seqyclean) - for cleaning reads
- [snp-dists](https://github.com/tseemann/snp-dists) - for relatedness determination (optional, relatedness must be set to "true")
- [vadr](https://github.com/ncbi/vadr) - for annotating fastas like NCBI
