---
title: Color Your Plots Like a Poison Dart Frog
description: Our new free packages for Python and R bring 107 color palettes from frogs and Appalachian amphibians to your figures.
image: images/20261215_Phylopalettes.png
tags:
  - software
  - open source
  - data visualization
  - frogs
  - amphibians
author: Denis Jacob Machado
member: Denis_Jacob_Machado
---

{% include link.html link="support" text="Support Us" icon="fas fa-heart" style="button" %}
{:.center}

{% include figure.html image="images/20261215_Phylopalettes.png" caption="Six of the 107 palettes. Code draws the spot patterns, so they do not copy the markings of any animal. Scan the QR code for the user guide." width="600px" %}
{:.center}

# Colors with a species name

Many of us pick plot colors from the same few defaults. Frogs and salamanders have far better ideas. We turned their colors into **phylopalettes**, two small packages for Python and R. **phylofrogs** has 71 palettes from frogs, with many South American poison dart frogs. **phyloappalachia** has 57 palettes from amphibians of the Appalachian Mountains. The two share 21 species palettes, for 107 palettes in total. Each palette carries the name of its species.

## Built to be read

A pretty palette is not enough if a reader cannot tell the colors apart. We tested every palette under simulations of the main kinds of color blindness. Each palette records how many of its colors stay clearly different, and the packages return that many by default. Some palettes also give a scale from low to high, and some give a scale around a middle value. The blue end of the second kind of scale is computed, because few frogs could help us there.

## Try it

In Python:

```bash
pip install "git+https://gitlab.com/phyloinformatics/phylopalettes.git#subdirectory=python/phylofrogs"
```

```python
import phylofrogs

colors = phylofrogs.palette("oophaga_pumilio")
```

In R:

```r
install.packages("remotes")
remotes::install_git("https://gitlab.com/phyloinformatics/phylopalettes.git", subdir = "r/phylofrogs")
```

For the Appalachian palettes, replace `phylofrogs` with `phyloappalachia`. The [user guide](https://gitlab.com/phyloinformatics/phylopalettes/-/wikis/home) shows every palette, explains how to choose one, and comes as a PDF too.

## Where the colors come from

We created the palettes from photos of amphibians available online, with manually checked classification. We checked the taxonomy against [Amphibian Species of the World](https://amphibiansoftheworld.amnh.org/).

## Good company

Other packages bring animal colors to plots, and they inspired us. See [fishualize](https://github.com/nschiett/fishualize) for fishes and [poisonfrogs](https://github.com/laurenoconnelllab/poisonfrogs) for poison frogs. Our packages are independent of both.

The code and the palettes are free under the GNU General Public License, version 3 or later.

{% include link.html link="https://gitlab.com/phyloinformatics/phylopalettes" text="phylopalettes on GitLab" icon="fab fa-gitlab" style="button" %}
{:.center}

{% include link.html link="https://gitlab.com/phyloinformatics/phylopalettes/-/wikis/home" text="Read the user guide" icon="fas fa-arrow-right" flip=true %}
{:.center}
