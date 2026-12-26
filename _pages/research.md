---
title: "Research"
permalink: /research/
layout: single
author_profile: true
toc: true
toc_label: "Projects"
---

My research sits between biology and computation. I'm interested in **bioinformatics, genomics, and immunology**, motivated by a wish to help find vaccines and drugs for diseases that have been killing people back home in Togo. Across yeast and *C. elegans*, I've done both wet-lab work and computational analysis, and I've presented three research posters at Davidson's Verna Miller Case Symposium.

## Pioneer factor activity of EOR-1 in *C. elegans*

**Summer 2026 | Genomics laboratory, Davidson College | Advisor: Dr. Debbie Thurtle-Schmidt, PhD**

In the summer of 2026, I joined a genomic laboratory as a research assistant to investigate the pioneer activity of the transcription factor EOR-1 in *Caenorhabditis elegans*, commonly known as worms. Pioneer factor activity promotes chromatin accessibility in the motif region of the transcription factor. I hypothesized that EOR-1 promotes chromatin accessibility and is therefore a pioneer factor. I used ATAC sequencing to compare chromatin accessibility between wild type worms and *eor-1(ok1127)* mutants.

My responsibilities extended from strain confirmation and ATAC-seq library preparation to computational analysis. After a first unsuccessful ATAC-seq attempt, I adapted the nuclei isolation procedure, using a homogenizer as the alternative previously used by a peer. With insights from previous protocols, I modified the thawing and nuclei extraction solutions. To make my protocol more efficient through automation, I wrote a program that calculates the number of amplification cycles needed in library preparation from qPCR results, and I verified its output against manual calculations before adding it to my protocol. Finally, I used Galaxy to analyze the sequencing data and compare chromatin accessibility between strains.

**Keywords:** pioneer factor, chromatin accessibility, ATAC-seq, *C. elegans*, EOR-1\
**Methods and tools:** worm strain maintenance, PCR genotyping, qPCR, ATAC-seq, Python script for cycle calculation, Galaxy\
**Presentation:** Verna Miller Case Symposium, September 2026

{% include figure image_path="/assets/images/research/poster-eor1.png" alt="Research poster on EOR-1 pioneer factor activity" caption="Poster: EOR-1 pioneer factor activity in C. elegans." %}

[Download the poster (PDF)]({{ '/assets/posters/poster-eor1.pdf' | relative_url }})

## Recharacterizing the function of NHR-48

**Davidson College | Presented April 2026 with a research partner**

On this project, my roles included analysis and interpretation of RNA sequencing data with Galaxy. I also analyzed immunoprecipitation sequencing data to explore the effect of NHR-48 on gene expression. In collaboration, we identified genes impacted by NHR-48 regulation. Using the available literature, I connected our findings to existing research on NHR-48 and on similar nuclear hormone receptors such as DAF-12. I gave a presentation in the lab on our findings as we set the foundation for future experiments, and my team presented at the Verna Miller Case Symposium.

**Keywords:** differential gene expression, RNA-seq, nuclear hormone receptors, NHR-48, NHR-25\
**Methods and tools:** RNA-seq analysis, immunoprecipitation sequencing analysis, R studio, Galaxy\
**Presented:** Verna Miller Case Symposium, April 2026

{% include figure image_path="/assets/images/research/poster-nhr.png" alt="Research poster on NHR-25 and NHR-48" caption="Poster: differential gene expression analysis of NHR-25 and NHR-48." %}

[Download the poster (PDF)]({{ '/assets/posters/poster-nhr.pdf' | relative_url }})

## Shadowing cancer research at MD Anderson

**December 2025 to January 2026 | Laboratory of Dr. Anil Sood, Department of Gynecologic Oncology and Reproductive Medicine, UT MD Anderson Cancer Center**

From early December 2025 to late January 2026, I shadowed the laboratory of Dr. Anil Sood as a research observer, following biomedical researchers in their routine work to learn about cancer research and clinical applications. Each week, I attended the lab meetings, where every researcher gave an update on their research, and I used the chance to ask questions of the researchers and Dr. Sood. The experience exposed me to drug testing, side effect characterization, and techniques used in cancer research. I watched researchers perform nuclei extraction and protein quantification assays while they explained the protocols and their uses. In a month, I gained experience in cancer research that led me to question how molecular differences affect therapies.

## Matching yeast promoters to genes (RISE)

**Summer 2024 | Advisor: Dr. Laurie Heyer, Davidson College**

Research on gene expression requires an understanding of promoters. Yeast has a small genome, but it is still hard to know which genes are encoded by which promoters. The solution is a genomic database that matches every yeast gene one-to-one with its encoding promoters. To build it, I spent the summer of 2024 with Dr. Laurie Heyer working on an annotation project in *Saccharomyces cerevisiae*. I designed a distance-matching Python algorithm to pair promoters with their encoding genes. Along the way, I learned to identify promoter regions and their functions, and I learned the Linux environment. I spent time adapting and optimizing the algorithm for the best outcome, and using computational tools and genetic data, I produced a local genomic database.

**Keywords:** promoters, *S. cerevisiae*, genome annotation, algorithm design\
**Methods and tools:** Python, Linux\
**Presented:** Verna Miller Case Symposium, September 2024

{% include figure image_path="/assets/images/research/poster-yeast.png" alt="Research poster on yeast promoter matching" caption="Poster: matching yeast promoters to their encoding genes." %}

[Download the poster (PDF)]({{ '/assets/posters/poster-yeast.pdf' | relative_url }})
