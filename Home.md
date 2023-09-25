Welcome to the Cecret wiki!


# Cecret

Named after the beautiful [Cecret lake](https://en.wikipedia.org/wiki/Cecret_Lake)

Location: 40.570°N 111.622°W , Elevation: 9,875 feet (3,010 m), [Hiking level: easy](https://www.alltrails.com/trail/us/utah/cecret-lake-trail)

|                                       ||
|:-------------------------------------:|:-------------------------------------:|
| <img src="https://intermountainhealthcare.org/-/media/images/enterpriseserviceslines/live-well/healthy-hikes/cecret-lake/cecret-lake-md-13.jpg" width="500"/> | <img src="https://intermountainhealthcare.org/-/media/images/enterpriseserviceslines/live-well/healthy-hikes/cecret-lake/cecret-lake-md-1.jpg" width="500" /> |
| <img src="https://intermountainhealthcare.org/-/media/images/enterpriseserviceslines/live-well/healthy-hikes/cecret-lake/cecret-lake-md-10.jpg" width="500" /> | <img src="https://intermountainhealthcare.org/-/media/images/enterpriseserviceslines/live-well/healthy-hikes/cecret-lake/cecret-lake-md-11.jpg" width="500" /> |

([Image credit: Intermountain Healthcare](https://intermountainhealthcare.org/services/wellness-preventive-medicine/live-well/move-well/healthy-hikes/find-a-hike/cecret-lake/))


Table of Contents:
- [Introduction](https://github.com/UPHL-BioNGS/Cecret#introduction)
- [Dependencies](https://github.com/UPHL-BioNGS/Cecret#dependencies)
- [Usage](https://github.com/UPHL-BioNGS/Cecret#usage)
  - [Using a sample sheet](https://github.com/UPHL-BioNGS/Cecret#using-a-sample-sheet)
- [Input and output directories](https://github.com/UPHL-BioNGS/Cecret#input-and-output-directories)
- [Quality Assessment](https://github.com/UPHL-BioNGS/Cecret#quality-assessment)
- [Full workflow](https://github.com/UPHL-BioNGS/Cecret#full-workflow)
- [Determining primer and amplicon bedfiles](https://github.com/UPHL-BioNGS/Cecret#determining-primer-and-amplicon-bedfiles)
- [Using the included nextclade dataset](https://github.com/UPHL-BioNGS/Cecret#using-the-included-nextclade-dataset)
- [Determining CPU usage](https://github.com/UPHL-BioNGS/Cecret#determining-cpu-usage)
- [Determining depth for base calls](https://github.com/UPHL-BioNGS/Cecret#determining-depth-for-base-calls)
- [Determining if duplicates should be taken into account](https://github.com/UPHL-BioNGS/Cecret#determining-if-duplicates-should-be-taken-into-account)
- [SARS-CoV-2 Wastewater](https://github.com/UPHL-BioNGS/Cecret#wastewater)
- [Monkeypox](https://github.com/UPHL-BioNGS/Cecret#monkeypox)
- [Updating Cecret](https://github.com/UPHL-BioNGS/Cecret#updating-cecret)
- [Optional toggles:](https://github.com/UPHL-BioNGS/Cecret#optional-toggles)
- [Determining relatedness or creating trees](https://github.com/UPHL-BioNGS/Cecret#determining-relatedness)
- [Classified reads with Kraken2](https://github.com/UPHL-BioNGS/Cecret#classify-reads-with-kraken2)
- [Main components](https://github.com/UPHL-BioNGS/Cecret#the-main-components-of-cecret-are)
- [Turning off unneeded processes](https://github.com/UPHL-BioNGS/Cecret#turning-off-unneeded-processes)
- [Final file structure](https://github.com/UPHL-BioNGS/Cecret#final-file-structure)
- [Config files](https://github.com/UPHL-BioNGS/Cecret#config-files)
   - [Using config files](https://github.com/UPHL-BioNGS/Cecret#using-config-files)
- [Frequently Asked Questions (aka FAQ)](https://github.com/UPHL-BioNGS/Cecret#frequently-asked-questions-aka-faq)

## Introduction

Cecret was originally developed by [@erinyoung](https://github.com/erinyoung) at the [Utah Public Health Laborotory](https://uphl.utah.gov/) for SARS-COV-2 sequencing with the [artic](https://artic.network/ncov-2019/ncov2019-bioinformatics-sop.html)/Illumina hybrid library prep workflow for MiSeq data with protocols [here](https://www.protocols.io/view/sars-cov-2-sequencing-on-illumina-miseq-using-arti-bffyjjpw) and [here](https://www.protocols.io/view/sars-cov-2-sequencing-on-illumina-miseq-using-arti-bfefjjbn). This nextflow workflow, however, is flexible for many additional organisms and primer schemes as long as the reference genome is "_small_" and "_good enough_." In 2022, [@tives82](https://github.com/tives82) added in contributions for Monkeypox virus, including converting IDT's primer scheme to NC_063383.1 coordinates. We are grateful to everyone that has contributed to this repo.

The nextflow workflow was built to work on linux-based operating systems. Additional config options are needed for cloud batch usage.

The library preparation method greatly impacts which bioinformatic tools are recommended for creating a consensus sequence. For example, amplicon-based library prepation methods will required primer trimming and an elevated minimum depth for base-calling. Some bait-derived library prepation methods have a PCR amplification step, and PCR duplicates will need to be removed. This has added complexity and several (admittedly confusing) options to this workflow. Please submit an [issue](https://github.com/UPHL-BioNGS/Cecret/issues) if/when you run into issues.

It is possible to use this workflow to simply annotate fastas generated from any workflow or downloaded from [GISAID](https://www.gisaid.org/) or [NCBI](https://www.ncbi.nlm.nih.gov/sars-cov-2/). There are also options for multiple sequence alignment (MSA) and phylogenetic tree creation from the fasta files.

Cecret is also part of the [staphb-toolkit](https://github.com/StaPH-B/staphb_toolkit).

## Dependencies

- [Nextflow](https://www.nextflow.io/docs/latest/getstarted.html)
- [Singularity](https://singularity.lbl.gov/install-linux) or [Docker](https://docs.docker.com/get-docker/) - set the profile as singularity or docker during runtime