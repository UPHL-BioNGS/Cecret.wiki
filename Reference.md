# Selecting a Reference Genome for Amplicon Sequencing

In public health bioinformatics, selecting a reference genome involves more than finding a biological match; it requires ensuring that the downstream laboratory and bioinformatic workflows produce something accurate and relevant.

This guide outlines a generalizable process for reference selection, using Mpox (Monkeypox virus) as a concrete case study.

## The Core Concept: The "Coordinate System" Dependency

In amplicon sequencing, the **primer scheme** (the physical pool of primers) and the **reference genome** are computationally linked.

Bioinformatic pipelines typically rely on a BED file defining the start and end coordinates of every primer. **These coordinates are specific to a single reference genome.** Using a reference genome that differs from the one used to generate the BED file will cause the pipeline to look for primers in incorrect locations, leading to primer trimming failures and the introduction of artificial mutations into the consensus sequence.

## Generalizable Workflow: The 3-Step Selection Process

When processing a new pathogen sample, the following decision matrix can be applied:

### Step 1: Determine the "Design Reference"
The first step is identifying the genome used by the primer scheme designer.
* **Procedure:** Consult the documentation for the primer kit (e.g., "Midnight", "VarSkip", "Artic V3").
* **Rationale:** Utilizing the *Design Reference* ensures the primer trimming coordinates (BED file) match the FASTA sequence perfectly. This is the standard default for routine surveillance.

### Step 2: Assess Biological Distance
Determine if the sample belongs to a lineage significantly different from the *Design Reference*.
* **Procedure:** Run a genomic distance sketch (using tools like `Mash`) on the raw reads against a database of reference genomes.
* **Decision logic:**
    * **High Similarity (>99%):** Retain the *Design Reference*.
    * **Significant Divergence (<95-98%):** A **Matched Reference** may be required. Mapping significantly divergent reads to the *Design Reference* can cause "reference bias," where reads fail to map to variable regions, resulting in coverage gaps.

### Step 3: Reconciliation (The "Lift-over")
If a Matched Reference is selected due to biological divergence, the FASTA file cannot simply be swapped. The primer coordinates must also be **re-mapped**.
* **Procedure:** Align the primer sequences to the new Matched Reference to generate a specific BED file for that genome.
* **Toolchain:** `bwa mem` (align primers to new reference) -> `bedtools` (convert alignment to BED format).

---

## Concrete Example: Mpox (Monkeypox Virus)

Mpox illustrates this challenge effectively. The virus has distinct clades with structural differences, yet laboratories often utilize a single primer scheme for both.

### The Scenario
* **Clade I (Central African):** Historically associated with higher severity; contains distinct genomic insertions/deletions.
* **Clade IIb (West African/Global 2022):** The driver of the 2022 global outbreak.

### Application of the Workflow

**1. Determine the Design Reference**
Most labs utilize the **ARTIC primer scheme**. The standard ARTIC Mpox scheme was designed using the reference genome **`M5312_HM12Rivers`**.
* *Note:* `M5312_HM12Rivers` is a **Clade II** sequence.

**2. Assess Biological Distance**
`mash screen` is performed on the raw reads.
* **Result A (Global Outbreak Case):** The tool returns top hits for *Clade IIb* genomes.
    * *Decision:* Use the standard `M5312_HM12Rivers` reference. The primers match, the coordinates match, and the biology is sufficiently similar.
* **Result B (New Cluster):** The tool returns top hits for *Clade I* (e.g., a DRC strain).
    * *Decision:* Mapping Clade I reads to the Clade II reference (`M5312`) will result in data loss. Clade I contains regions not present in Clade II; reads originating from these regions will be discarded during alignment.

**3. Reconciliation**
For Result B (Clade I sample), simply downloading a Clade I reference from GenBank is insufficient, as the standard BED file coordinates point to the Clade II genome.

* **Correct Procedure:**
    1.  Select a high-quality Clade I reference (e.g., `NC_003310`).
    2.  Perform an *in silico* PCR: Align the primer sequences to `NC_003310`.
    3.  Generate a new BED file: `primers_cladeI.bed`.
    4.  Execute the pipeline using:
        * Reference: `NC_003310.fasta`
        * Primers: `primers_cladeI.bed`

## Summary of Reference Selection

| Feature | Scenario | Action |
| :--- | :--- | :--- |
| **Identity** | Sample is >99% identical to the primer design reference. | **Use Design Reference.** (Standard for surveillance). |
| **Divergence** | Sample is <95% identical (e.g., different Clade/Serotype). | **Use Matched Reference.** The BED file must be regenerated for primer trimming. |
| **Completeness** | Reference is a "Contig" or "Scaffold" (contains gaps). | **Avoid.** Use a "Complete Genome" or "RefSeq" assembly to ensure coordinate stability. |