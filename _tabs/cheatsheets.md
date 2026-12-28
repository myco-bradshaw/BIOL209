---
title: Cheatsheets
icon: fas fa-scroll
order: 4
---

Quick references for the tools we use. For SLURM commands and job scripts, see [The cluster]({{ '/cluster/' | relative_url }}#commands-you-will-use-every-week). For basic UNIX commands, see [week 1]({% link _posts/2027-01-20-lab01-cluster-access-mamba.md %}#find-your-way-around).

## Conda and mamba

Conda installs bioinformatics software into separate *environments*. We use **mamba**, a faster replacement that takes the same commands. If a guide you find online says `conda install` or `conda create`, you can type `mamba` instead.

- [Official conda cheat sheet](https://docs.conda.io/projects/conda/en/stable/user-guide/cheatsheet.html)
- [Mamba user guide](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html)
- [Bioconda](https://bioconda.github.io/), the channel most bioinformatics tools come from

### Everyday commands

| Task | Command |
|---|---|
| Create an environment with tools in it | `mamba create -n practice -c conda-forge -c bioconda seqkit` |
| Turn an environment on | `mamba activate practice` |
| Turn it off | `mamba deactivate` |
| List your environments | `mamba env list` |
| Add a tool to the active environment | `mamba install -c conda-forge -c bioconda csvtk` |
| See what's installed | `mamba list` |
| Search for a tool | `mamba search -c conda-forge -c bioconda fastp` |
| Save an environment to a file | `mamba env export > practice.yml` |
| Rebuild an environment from a file | `mamba env create -f practice.yml` |
| Delete an environment | `mamba env remove -n practice` |

> New to mamba? Install it with the [week 1 tutorial]({% link _posts/2027-01-20-lab01-cluster-access-mamba.md %}). If `mamba` or `mamba activate` gives an error, see its [Troubleshooting]({% link _posts/2027-01-20-lab01-cluster-access-mamba.md %}#troubleshooting).
{: .prompt-warning }

> Make one environment per project or pipeline step rather than installing everything into `base`. It avoids version conflicts and makes your work reproducible.
{: .prompt-tip }

## R

The labs don't use R, but it is a good choice for plots and tables in your project. These are the official cheatsheets from Posit (the makers of RStudio). Each link opens a PDF.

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
