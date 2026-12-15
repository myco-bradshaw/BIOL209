---
title: Cheatsheets
icon: fas fa-scroll
order: 4
---

Quick references for the tools we use in lab. Keep these open while you work.

## R

Official cheatsheets from Posit (the makers of RStudio). Each link opens a PDF.

| Cheatsheet | Use it for |
|---|---|
| [Base R](https://github.com/rstudio/cheatsheets/blob/main/base-r.pdf) | Core R syntax: vectors, data frames, functions, loops |
| [RStudio IDE](https://github.com/rstudio/cheatsheets/blob/main/rstudio-ide.pdf) | Getting around RStudio and its shortcuts |
| [Data import (readr)](https://github.com/rstudio/cheatsheets/blob/main/data-import.pdf) | Reading CSV and TSV files into R |
| [Data transformation (dplyr)](https://github.com/rstudio/cheatsheets/blob/main/data-transformation.pdf) | Filtering, sorting, summarizing tables |
| [Data tidying (tidyr)](https://github.com/rstudio/cheatsheets/blob/main/tidyr.pdf) | Reshaping tables between wide and long |
| [Data visualization (ggplot2)](https://github.com/rstudio/cheatsheets/blob/main/data-visualization.pdf) | Making plots |
| [Strings (stringr)](https://github.com/rstudio/cheatsheets/blob/main/strings.pdf) | Working with text, such as gene names and IDs |
| [Regular expressions](https://github.com/rstudio/cheatsheets/blob/main/regex.pdf) | Pattern matching in text |

More: [all Posit cheatsheets](https://posit.co/resources/cheatsheets/) · [text versions you can search](https://rstudio.github.io/cheatsheets/) · in RStudio, **Help → Cheatsheets**.

## Conda and mamba

Conda installs bioinformatics software into separate *environments*. Mamba is a faster drop-in replacement: wherever you see `conda` below, you can type `mamba` instead.

- [Official conda cheat sheet](https://docs.conda.io/projects/conda/en/stable/user-guide/cheatsheet.html)
- [Mamba user guide](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html) and [micromamba user guide](https://mamba.readthedocs.io/en/latest/user_guide/micromamba.html)
- [Bioconda](https://bioconda.github.io/), the channel most bioinformatics tools come from

### Everyday commands

| Task | Command |
|---|---|
| Create an environment with tools in it | `mamba create -n assembly -c conda-forge -c bioconda fastqc spades` |
| Turn an environment on | `conda activate assembly` |
| Turn it off | `conda deactivate` |
| List your environments | `conda env list` |
| Add a tool to the active environment | `mamba install -c conda-forge -c bioconda quast` |
| See what's installed | `conda list` |
| Search for a tool | `mamba search -c bioconda prokka` |
| Save an environment to a file | `conda env export > environment.yml` |
| Rebuild an environment from a file | `mamba env create -f environment.yml` |
| Delete an environment | `conda env remove -n assembly` |

> Make one environment per project or pipeline step rather than installing everything into `base`. It avoids version conflicts and makes your work reproducible.
{: .prompt-tip }
