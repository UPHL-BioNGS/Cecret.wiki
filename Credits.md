# Credits

Cecret is a Nextflow workflow that integrates a variety of bioinformatic tools. This workflow would not be possible without the contributions of these projects and their developers.

## Image Credits

- Cecret lake images: from [Intermountain Healthcare Sports Performance Services](https://intermountainhealthcare.org/locations/live-well-centers/services/sports-performance-services)  
- PNG images for tools: created by the Cecret development team

## Tool Credits

### Quality Control and Read Processing
- [FastQC](https://github.com/s-andrews/FastQC) – provides QC metrics for raw and cleaned reads  
- [SeqyClean](https://github.com/ibest/seqyclean) – read cleaning  
- [fastp](https://github.com/OpenGene/fastp) – optional read cleaning; faster alternative to SeqyClean  

### Alignment and Variant Calling
- [BWA](http://bio-bwa.sourceforge.net/) – aligning reads to reference sequences  
- [minimap2](https://github.com/lh3/minimap2) – alternative aligner to BWA  
- [iVar](https://andersen-lab.github.io/ivar/html/manualpage.html) – variant calling and consensus generation; optional primer trimming  
- [bcftools](https://samtools.github.io/bcftools/) – variant identification  
- [samtools](http://www.htslib.org/) – QC metrics, sorting, duplication marking, BAM-to-FASTQ conversion  

### Amplicon Coverage and Depth
- [ACI](https://github.com/erinyoung/ACI) – depth estimation over amplicons  
- [artic network](https://github.com/artic-network) – alignment and consensus for nanopore reads; supports amplicon sequencing  
- [bbnorm](https://jgi.doe.gov/data-and-tools/bbtools/) – optional read normalization  

### Phylogenetics and Relatedness
- [MAFFT](https://mafft.cbrc.jp/alignment/software/) – multiple sequence alignment (optional; requires `relatedness = true`)  
- [Nextalign](https://github.com/neherlab/nextalign) – multiple sequence alignment for phylogenetics (optional; `msa = nextalign`)  
- [IQ-TREE](http://www.iqtree.org/) – phylogenetic tree generation (optional; requires `relatedness = true`)  
- [snp-dists](https://github.com/tseemann/snp-dists) – SNP distance calculation for relatedness (optional; `relatedness = true`)  
- [phyTreeViz](https://github.com/moshi4/phyTreeViz) – visualization of Newick phylogenetic trees  
- [heatcluster](https://github.com/DrB-S/heatcluster) – visualization of SNP matrices  

### Lineage and Clade Classification
- [Nextclade](https://clades.nextstrain.org/) – clade classification  
- [Pangolin](https://github.com/cov-lineages/pangolin) – lineage classification  
- [pango-collapse](https://github.com/MDU-PHL/pango-collapse) – collapsing lineages for analysis  
- [Freyja](https://github.com/andersen-lab/Freyja) – multiple lineage deconvolution for SARS-CoV-2  

### Read Classification
- [Kraken2](https://ccb.jhu.edu/software/kraken2/) – read classification against taxonomic databases  

### Visualization
- [IGV-reports](https://github.com/igvteam/igv-reports) – interactive visualization of variants and coverage  

### Reporting and Summaries
- [MultiQC](https://multiqc.info/) – aggregates QC metrics and workflow results into a single report  

### Annotation
- [VADR](https://github.com/ncbi/vadr) – annotates FASTA sequences with reference models  

---

## Container Registries

Container images for Cecret tools are available from:  
- [staphb Docker Hub](https://hub.docker.com/u/staphb)  
- [UPHL Quay](https://quay.io/organization/uphl)  
- [Biocontainers Quay](https://quay.io/organization/biocontainers)  

---

## How to Cite

Fastq files were assembled and analyzed using the Cecret workflow ([https://github.com/UPHL-BioNGS/Cecret](https://github.com/UPHL-BioNGS/Cecret)), version vX.Y.Z.
