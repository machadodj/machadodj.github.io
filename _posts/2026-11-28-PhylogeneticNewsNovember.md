---
title: "Phylogenetic News: November 2026"
description: "A summary of what November 2026 brought to phylogenetics: parsimony papers in Cladistics, giant trees, evolution that favors simplicity, and new twigs on the human family tree."
tags:
  - phylogenetics
  - news
  - systematics
  - parsimony
  - phylogenomics
  - human evolution
author: Denis Jacob Machado
member: Denis_Jacob_Machado
---

{% include link.html link="support" text="Support Us" icon="fas fa-heart" style="button" %}
{:.center}

# Parsimony, giant trees, and a crowded human family tree

I added a November 2026 entry on phylogenetics to Phyloinformatics News, the public page where I keep my notes on the field. This post summarizes the entry. The page has the full list and links every source. I compiled it from EurekAlert! releases, journal pages, preprint servers, and the EvolDir archive, and I checked each item against its source on November 28.

{% include link.html link="https://www.notion.so/phyloinformatics/Phyloinformatics-News-9ae8df065d89437e91e670911c27d7e0" text="Open Phyloinformatics News" icon="fas fa-arrow-right" flip=true %}
{:.center}

## Cladistics had a strong month

*Cladistics* published five papers in November. Three of them concern method and theory, and all three come from the parsimony and dynamic homology tradition.

Goloboff and Maier [show how to handle topological constraints](https://doi.org/10.1111/cla.70083) during tree search. They tested the approach on a human mitochondrial haplotype dataset of more than 175,000 taxa. Wheeler [proposes cost estimators](https://doi.org/10.1111/cla.70079) that make network search feasible, because scoring even one network is NP-hard. Nakamura, Wheeler, and Grant [tested the claim that genomic data swamp morphology](https://doi.org/10.1111/cla.70082) in total evidence analysis. Across 63 empirical datasets, the claim failed. Even a few morphological characters changed topology and support, and some maximally supported molecular clades did not survive.

Crabb, Oyston, and Wills [compared parsimony, likelihood, and Bayesian inference](https://doi.org/10.1111/cla.70072) on 38 morphological datasets. Single trees looked alike across methods. The full collections of trees did not. Most-parsimonious tree collections sat closer to molecular phylogenies than Bayesian or likelihood bootstrap collections did.

## Trees at scale and tools for checking them

Carruthers and colleagues released a [dated tree of 128,270 euphyllophyte species](https://doi.org/10.1002/aps3.70092), the largest for that group. Allard, Craig, and Kumar posted [TaxaAudit](https://doi.org/10.64898/2026.11.09.765192), a model that screened 5,865 published phylogenies and flagged 516 NCBI taxa whose monophyly published trees repeatedly contradict. The preprint is not peer reviewed. [Clade Studio](https://github.com/EliVHD/clade-studio) is a free tree editor that runs in the browser and exports editable SVG figures. Its author says it is an early release and not actively maintained.

## Evolution does not march toward complexity

Three comparative studies point the same way. An Oxford team found that flowering plants move from complex to simple leaves [at least eight times more often](https://doi.org/10.7554/eLife.110692) than the reverse. A Cornell team found that fish schooling arose about 60 times and was lost about 320 times over 350 million years. Harvard researchers found that synapsids reached upright posture by a winding path, [with a temporary reversal](https://doi.org/10.1126/sciadv.aeg4662) toward a sprawling stance.

## Deep time, discordance, and wings

Du and colleagues analyzed 1,367 single-copy orthologs from 101 species and [supported a monophyletic Palaeoptera](https://doi.org/10.1073/pnas.2614706123), which implies a single origin of insect wings. In spruce, incomplete lineage sorting explained about 28% of gene tree conflict and gene flow only about 7%. A Göttingen team showed that the algae closest to land plants began as single cells and evolved filaments several times. A [time-calibrated tree of woodcocks and snipes](https://doi.org/10.1073/pnas.2530196123), built with ancient DNA, shows repeated island colonization. Phylogenetic comparative methods also tied migration to [roughly double the extinction rate](https://doi.org/10.1371/journal.pbio.3004072) in ungulates over the last 100,000 years.

## Human evolution

Three results kept the human family tree in the news. Towle [proposed folding *Australopithecus* and *Paranthropus* into *Homo*](https://doi.org/10.1002/ajpa.70344) as a clade-based genus. This is a proposal, not an adopted change. Enamel proteins from six *Homo erectus* teeth in China share a variant with Denisovans. A *Nature* study of four teeth from caves in Guangxi placed one specimen, by its proteins, as sister to the common ancestor of Neanderthals, Denisovans, and *H. sapiens*. The authors say more evidence is needed.

## Pathogens and training

The 2026 Bundibugyo outbreak in the Democratic Republic of the Congo now has 982 analyzed genomes and a most recent common ancestor of circulating lineages dated to February 2026, with preliminary results. A new [generalized lineage nomenclature](https://doi.org/10.1038/s41564-026-02468-3) extends Pango naming beyond SARS-CoV-2. A phylogenomics course from Physalia runs from November 30 to December 4, and a course on morphological phylogenetics from Transmitting Science runs in February 2027.

## What I take from the month

The strongest papers this month test an assumption instead of repeating it. Total evidence analysis did not let molecules swamp morphology. Parsimony tree collections sat closer to molecular trees than the alternatives did. Large trees built from public data still depend on the names behind them, and TaxaAudit targets exactly that problem.
