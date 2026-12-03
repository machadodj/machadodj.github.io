---
title: Do Dengue Viruses Swap Pieces of Their Genomes?
description: Our paper in Molecular Phylogenetics and Evolution screens 6,905 dengue genomes and finds 66 recombination events, 29 of them new.
image: images/20261203_DengueRecombination.png
tags:
  - dengue
  - recombination
  - viruses
  - phylogenetics
  - collaboration
  - publication
author: Denis Jacob Machado
member: Denis_Jacob_Machado
---

{% include link.html link="support" text="Support Us" icon="fas fa-heart" style="button" %}
{:.center}

{% include figure.html image="images/20261203_DengueRecombination.png" caption="The story in one picture. Scan the QR code to open the paper in Molecular Phylogenetics and Evolution." width="600px" %}
{:.center}

# A new paper on recombination in dengue virus

Our paper "Evidence for recombination in dengue virus genomes" is now online in *Molecular Phylogenetics and Evolution*. It is a collaboration between the Phyloinformatics Lab at UNC Charlotte and the [National Laboratory for Scientific Computing (LNCC)](https://lncc.br/index.php) in Brazil. [Hugo de Paula Oliveira](https://phyloinformatics.com/members/Hugo_Oliveira.html) led the work. His coauthors are [Paula Prieto-Oliveira](https://phyloinformatics.com/members/Paula_Prieto_Oliveira.html), [Kary Ocaña](https://phyloinformatics.com/members/Kary_Ocana.html), and I.

## Why recombination matters

Dengue virus causes hundreds of millions of infections every year. For a long time, researchers treated it as a virus that changes mostly by accumulating single mutations. Recombination is another route. When two viruses infect the same cell, a new genome can inherit pieces from both. If that happens often, it matters for tracking new variants and for judging the safety of live-attenuated vaccines.

## What we did and found

We screened 6,905 complete dengue genomes from all four serotypes. The genomes came from 82 countries and from samples collected between 1944 and 2023. We searched them for recombination with seven detection methods in RDP5.

- We found 66 recombination events in 53 genomes. Twenty-nine of those genomes had not been described as recombinants before.
- Four events cross serotypes, and two of those are uncertain. The events span 14 genotypes and four continents.
- Events cluster in the non-structural genes NS3 (19), NS5 (18), and NS2A (12). The capsid gene carried none.
- Recombinants sit closer to their major parents in the tree. Removing them disturbs the tree no more than removing other genomes, which suggests that short recombinant regions cause little phylogenetic conflict.
- Recombinants are depleted, not enriched, in the largest sequencing repositories. Their breakpoints also do not follow the most variable alignment columns. A technical origin still cannot be excluded for every event.

## A new tool

We also introduce RECOSIM, an unsupervised machine-learning tool that detects recombination. On simulated alignments with known recombinants, it reached higher precision than RDP5: 93.4% against 80.0% over random topologies, and 98.1% against 39.3% over empirical topologies. Both tools recovered fewer than half of the events, so detection is still an open problem.

## Thank you

The Brazilian National Council for Scientific and Technological Development (CNPq) funded this work through the project "ARISE in HPC" (grant 444558/2024-1). CAPES supported Hugo with a master's scholarship. We also thank the LNCC and UNC Charlotte for institutional and computational support, including the Center for Computational Intelligence to Predict Health and Environmental Risks (CIPHER), the Department of Bioinformatics and Genomics, the College of Computing and Informatics, and University Research Computing.

The supplementary tables, figures, sequences, and scripts are on Zenodo. RECOSIM is open source.

{% include link.html link="https://doi.org/10.1016/j.ympev.2026.108782" text="Read the paper in Molecular Phylogenetics and Evolution" icon="fas fa-arrow-right" flip=true %}
{:.center}

{% include link.html link="https://doi.org/10.5281/zenodo.23421876" text="Supplementary data on Zenodo" icon="fas fa-database" style="button" %}
{:.center}

{% include link.html link="https://gitlab.com/phyloinformatics/recosim" text="RECOSIM on GitLab" icon="fab fa-gitlab" style="button" %}
{:.center}

{% include link.html link="https://phyloinformatics.com/2026/06/22/Recombination.html" text="Read our announcement of the preprint" icon="fas fa-arrow-right" flip=true %}
{:.center}
