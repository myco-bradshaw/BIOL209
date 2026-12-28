---
title: "Week 7: Gene prediction & annotation"
date: 2027-03-03 10:25:00 -0500
categories: [Lab tutorials]
tags: [week 7, annotation, bakta]
---

**Lab dates:** Mar 3 (Sec. 901) / Mar 4 (Sec. 902)

> **Objectives**
>
> 1. Predict and annotate the genes in your assembled genome.
> 2. Understand the standard annotation file formats.
> 3. Summarize an annotation from the command line.
{: .prompt-info }

> **Record your work as you go.** Keep your commands, their key output and your notes in one document. You submit it on Canvas with your answers.
{: .prompt-tip }

Annotation identifies **where the genes are** (gene prediction) and **what they do** (functional annotation). Bacterial annotation combines *ab initio* gene finders, which spot genes from sequence signals such as start and stop codons, with homology searches against databases of known proteins and RNAs.

We'll use [Bakta](https://github.com/oschwengers/bakta), a bacterial annotation pipeline. It finds tRNAs, rRNAs, other non-coding RNAs, CRISPR arrays and protein-coding genes, then names the proteins by matching them against large reference databases.

## Set up

Make the Bakta environment (once):

```bash
mamba create -n bakta -c conda-forge -c bioconda "bakta>=1.12" python=3.12
```

Bakta needs a large reference database. It's already downloaded for the class, so **don't download your own**:

```bash
ls /home/abradshaw/course_data/databases/bakta/db-light
```

We'll annotate the cleaned, cyanobacteria-only assembly you made in week 6:

```bash
SAMPLE=S165                                   # CHANGE to your isolate
cd ~/genome_project/$SAMPLE
mkdir -p annotation
ls assembly/${SAMPLE}_cyano_assembly.fasta
```

## Run Bakta

Save as `annotation/bakta.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=bakta
#SBATCH --partition=day-long-cpu
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=06:00:00
#SBATCH --output=../../logs/%x_%j.out
#SBATCH --error=../../logs/%x_%j.err

source ~/.bashrc
set -euo pipefail
mamba activate bakta

SAMPLE=S165                                   # CHANGE to your isolate
DB=/home/abradshaw/course_data/databases/bakta/db-light

bakta --db "$DB" \
  --genus Synechococcus --strain "$SAMPLE" \
  --prefix "$SAMPLE" \
  --output bakta_${SAMPLE} \
  --threads "$SLURM_CPUS_PER_TASK" \
  ../assembly/${SAMPLE}_cyano_assembly.fasta
```

```bash
cd annotation
sbatch bakta.sh
```

It usually finishes within an hour or two.

## Bakta output files

```bash
ls -lh bakta_S165/                            # CHANGE to your isolate
```

> **Questions**
>
> 1. Use `head` (or `less -S`) to look at each of these files, and explain in a sentence what each contains. [The Crash Course]({{ '/data-formats/' | relative_url }}) tab and the [Bakta documentation](https://github.com/oschwengers/bakta#output) will help.
>
>    | File | What it contains |
>    |---|---|
>    | `.fna` | |
>    | `.ffn` | |
>    | `.faa` | |
>    | `.gff3` | |
>    | `.gbff` | |
>    | `.tsv` | |
>    | `.txt` | |
>    | `.hypotheticals.tsv` / `.hypotheticals.faa` | |
>    | `.png` / `.svg` | |
>
> 2. Using command-line tools, count the predicted proteins and each type of feature (CDS, tRNA, tmRNA, rRNA, ncRNA...). (Hint: the second column of the `.tsv` is the feature type; lines starting with `#` are headers.)
> 3. Open the `.txt` summary. How many CDS did Bakta find? Does that match your count?
> 4. Define rRNA, tRNA and tmRNA (cite your sources) and give how many of each your genome has. How many rRNA operons would you expect in a *Synechococcus*?
> 5. Copy one `CDS` line from your `.gff3` file. What does each of its nine columns tell you about that gene?
> 6. Include the circular genome plot (`.png`) and describe what it shows.
{: .prompt-question }

## Summarize the gene functions

The 8th column of the `.tsv` file is the product (the predicted function). Count how often each one appears among the protein-coding genes (`cds`):

```bash
awk -F'\t' '$2 == "cds"' bakta_S165/S165.tsv | cut -f 8 | sort | uniq -c | sort -nr > gene_counts.txt
head -20 gene_counts.txt
```

> **Questions**
>
> {: start="7"}
> 7. What is the most common annotation?
> 8. What is the most common annotation that is **not** a hypothetical or uncharacterized protein?
> 9. What are the five most common annotations in your genome? Do any make sense for a photosynthetic marine bacterium?
> 10. What percentage of your CDS are hypothetical? We used Bakta's smaller `light` database. How might the full database change this number?
{: .prompt-question }

## A closer look at hypothetical proteins

Pick **three** proteins at random from `bakta_S165/S165.hypotheticals.faa` (in your `qc` environment, `seqkit shuffle FILE | seqkit head -n 3` does this) and search each on [InterProScan](https://www.ebi.ac.uk/interpro/search/sequence/), which looks for known protein domains and families.

> **Questions**
>
> {: start="11"}
> 11. Did InterProScan find a domain or family for any of them? Give what it found.
> 12. Why might a protein have no annotation at all?
> 13. Give the full path to your `.faa` file.
{: .prompt-question }

## What to turn in

Submit on **Canvas**: your recorded work, answers to questions 1–13 with your commands, the file table and the genome plot.

---

<small>Adapted from *The Genome Project* exercise guidebook by Javier F. Tabima Restrepo (MIT license).</small>
