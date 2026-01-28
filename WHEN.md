# Genomic Alignment Strategies

CECRET uses a Reference-Based Alignment approach to creating a consensus sequence. This is not suitable for all organisms. Below are some notes and considerations to determine if the CECRET workflow will create usable consensus sequences for an organism.

## 1. Executive Summary: The "Divergence Threshold"
When processing sequencing data, the choice between **Reference-Based Alignment** and **De Novo/Iterative Assembly** is not a matter of preference; it is determined strictly by the biological distance between the sample and the reference.

* **Reference-Based Mapping** acts as a *filter*: It assumes the sample fits a known template. Reads that do not match the template are discarded as noise.
* **De Novo / Iterative Assembly** acts as a *net*: It assumes the sample is unknown or highly divergent. It constructs the sequence from the reads themselves to preserve novel variation.

---

## 2. Case Study: Why SARS-CoV-2 Workflows Fail for Flu

While "Map-to-Reference" became the gold standard for SARS-CoV-2 (due to the singular dominance of the Wuhan-Hu-1 reference), applying that same rigid logic to Influenza is a recipe for data loss.

### A. Viral Architecture & Diversity
The primary difference lies in **viral architecture** and **antigenic drift**.

| Feature | SARS-CoV-2 | Influenza A |
| :--- | :--- | :--- |
| **Genome Structure** | Single contiguous RNA strand. | **8 separate distinct segments** (PB2, PB1, PA, HA, NP, NA, M, NS). |
| **Diversity** | Relative stability (Omicron is ~99% identical to Wuhan). | **Extreme Diversity.** H1 vs H3 subtypes are too divergent to align. |
| **Mechanism of Change** | Mutation (Drift). | Mutation (Drift) + **Reassortment (Shift)**. |



### B. The Specific Failures
1.  **The Identity Trap (Drift):** Most aligners (BWA, Bowtie2) rely on "seed" matches. If the sequence identity between the sample (e.g., H3N2) and the reference (e.g., H1N1) is low, the reads will fail to map. This will result in an empty consensus sequence and a corresponding assumption that sequencing failed, even with millions of valid reads.
2.  **The Reassortment Trap (Shift):** Because Flu segments shuffle, there cannot be assumptions that because the Hemagglutinin (HA) matches Reference X, the Neuraminidase (NA) will also match Reference X. A static reference forces a "chimeric" mapping that often discards the reassorted segments.

### C. The Solution: Iterative Refinement
Consensus creation for organisms like influenza, must use **Iterative Refinement** (e.g., tools like **IRMA**).
1.  **Binning:** The tool scans reads against a massive database of *all* known flu segments.
2.  **Selection:** It picks the best matching reference for *each* of the 8 segments independently.
3.  **Looping:** It maps reads, calls a consensus, makes that consensus the *new* reference, and maps again until the reads align perfectly.

---

## 3. Generalized Strategy Selection Matrix

To decide which approach to use for any organism, compare the data against these three tiers.

### Strategy Tier 1: Static Reference-Based Alignment
* **"The Cookie Cutter Approach"**
* **Logic:** The organism has a stable, contiguous genome. The goal is often variant calling (finding small differences like SNPs).
* **Requirements:**
    * Sequence Identity: >95% relative to reference.
    * Genome Structure: Collinear (gene order is fixed).
* **Best For:** SARS-CoV-2, Monkeypox, M. tuberculosis.

### Strategy Tier 2: Iterative Refinement / Bait-and-Build
* **"The Elastic Mold Approach"**
* **Logic:** The organism is known but highly variable. A single static reference is too rigid. We need to "bait" the reads with a database of targets to catch the diversity.
* **Requirements:**
    * Sequence Identity: Variable (80–95%).
    * Structure: Segmented or prone to hyper-mutation.
    * Population: Quasispecies (high intra-host diversity).
* **Best For:** Influenza (IRMA), HIV, HCV.

### Strategy Tier 3: De Novo Assembly
* **"The Blank Slate Approach"**
* **Logic:** There is no suitable reference, or the genome has undergone massive structural changes (large insertions/deletions) that make mapping impossible.
* **Requirements:**
    * Sequence Identity: Unknown or <80%.
    * Structure: Unknown, circular permutations, or highly repetitive.
* **Best For:** Novel Pathogen Discovery, Bacterial Plasmids/Accessory Genomes.

---

## 4. Warnings & Pitfalls: The Amplicon Drop-Out Trap

### The Mechanism
Bioinformatic pipelines often assume that zero coverage means "bad sample." In amplicon sequencing, **zero coverage is a biological signal.**

* **The Rule:** Amplicon sequencing relies on primer pairs. If a virus mutates *within* the primer binding site (even a single SNP), the primer may fail to anneal.
* **The Result:** That segment is never amplified. The sequencer never sees it. The aligner reports a gap.



### The "Coverage Cliff" Symptom
How to distinguish degraded RNA from Amplicon Drop-out:
* **Degraded Sample:** Coverage is "lumpy" or gradually fades out (Hill shape).
* **Amplicon Drop-out:** Observable **"Coverage Cliffs."** The read depth is high, drops vertically to near-zero for a fixed length, then shoots back up (Box shape).

### The "Ghost Deletion" Fallacy
A dangerous interpretation error occurs when bioinformaticians confuse **Drop-out** with **True Deletions**.
* **The Mistake:** "The aligner shows a gap in the Spike gene. The virus has deleted this region!"
* **The Reality:** The virus *has* the gene, but it also has a mutation in the primer that was supposed to catch it. There is not a true deletion in this instance.
---

## 6. Glossary
* **Antigenic Drift:** Gradual accumulation of mutations (SNPs) over time.
* **Antigenic Shift:** Sudden, major change due to reassortment of segments (e.g., Influenza).
* **Seed-and-Extend:** The algorithm used by standard aligners (BWA/Bowtie) which requires a high-fidelity match to start alignment.
* **Soft-Clipping:** When an aligner ignores the ends of a read because they don't match the reference (often hiding true variation).
* **Split Reads:** Reads that align to two discontinuous parts of the reference, indicating a structural variant or deletion.