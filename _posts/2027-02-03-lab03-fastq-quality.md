---
title: "Week 3: FASTQ files & read quality"
date: 2027-02-03 10:25:00 -0500
categories: [Lab tutorials]
tags: [week 3, fastq, fastqc, illumina]
---

**Lab dates:** Feb 3 (Sec. 901) / Feb 4 (Sec. 902)

> **Objectives**
>
> 1. Learn the FASTQ format, the standard file type for sequencing reads.
> 2. Understand what each line of a FASTQ record tells you.
> 3. Tell good-quality reads from bad ones with FastQC and MultiQC.
{: .prompt-info }

> **Record your work as you go.** Keep your commands, their key output and your notes in one document. You submit it on Canvas with your answers.
{: .prompt-tip }

Today we start on the Illumina reads of the *Synechococcus* isolates from the Ahlgren Lab that we will assemble and annotate this semester. Your team works on one isolate; find yours on the [Course data]({{ '/data/' | relative_url }}) tab.

The isolates were sequenced on an Illumina instrument as **paired-end** reads, **150 bp** long. Before you look at anything:

> **Questions**
>
> 1. How many FASTQ files do you expect per sample, one or two? Why?
> 2. Do you expect every read to be the same length? Which length?
{: .prompt-question }

## Set up your sample folder

Set a variable with your team's isolate so every command below works without editing:

```bash
SAMPLE=S166                                   # CHANGE to your team's isolate
DATA=/home/abradshaw/course_data

mkdir -p ~/genome_project/$SAMPLE/raw_data ~/genome_project/logs
cd ~/genome_project/$SAMPLE
ls -lh $DATA/raw_data/$SAMPLE/
```

Link (don't copy) the two Illumina files into your folder under short, consistent names:

```bash
ln -s $DATA/raw_data/$SAMPLE/*R1*.fastq.gz raw_data/${SAMPLE}_R1.fastq.gz
ln -s $DATA/raw_data/$SAMPLE/*R2*.fastq.gz raw_data/${SAMPLE}_R2.fastq.gz
ls -l raw_data/
```

> **`SAMPLE` and `DATA` are forgotten when you log out or start an interactive session.** If a command can't find your files, set them again and `cd` back to your folder. The same is true in every later lab.
{: .prompt-tip }

> The raw reads are shared and read-only. Never try to edit, move or delete them. Write all results to **your own** folder.
{: .prompt-danger }

> **Questions**
>
> {: start="3"}
> 3. What are the original names of your isolate's read files, and how big are they?
{: .prompt-question }

## Look inside a FASTQ file

The files are compressed (`.gz`). `zcat` reads them without unpacking:

```bash
zcat raw_data/${SAMPLE}_R1.fastq.gz | head -8
```

Every read takes **four lines**:

1. A header starting with `@`: the instrument, run, flow cell, position of the cluster, and which read of the pair it is
2. The DNA sequence
3. A `+` separator
4. The quality of each base, one character per base. [The Crash Course]({{ '/data-formats/' | relative_url }}#reading-the-quality-line) tab shows how to read it.

The text between the `@` and the first `:` is the **instrument ID**, and every read in the file starts with it.

> **Questions**
>
> {: start="4"}
> 4. What is your sample's instrument ID? Search for the first letters of it: which Illumina instrument starts its IDs like that?
> 5. Count the reads in each file using the fact that every read is four lines. Give the command and the result.
> 6. Are the numbers of reads in R1 and R2 the same? Should they be? Why?
{: .prompt-question }

> Counting lines in a big compressed file takes a minute or two. That's fine on the login node.
{: .prompt-tip }

Share your numbers with the other teams during lab, and fill in:

| Isolate | Instrument ID | Reads in R1 | Reads in R2 |
|---|---|---|---|
| S165 (class example) | | | |
| S166 | | | |
| S167 | | | |
| 4th isolate | | | |

## Quality control

Reads can contain adapters, low-quality ends, duplicates or contamination, all of which can compromise your results. Read this paper (on Canvas) before or during the lab:

> Zhou, X. and Rokas, A. (2014). Prevention, diagnosis and treatment of high-throughput sequencing data pathologies. *Molecular Ecology* 23(7): 1679–1700.

We'll diagnose our reads with [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) and combine the reports with [MultiQC](https://multiqc.info/). The [FastQC help pages](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/) explain every plot.

### Run FastQC as a job

Save this as `fastqc_raw.sh` in `~/genome_project/$SAMPLE`:

```bash
#!/bin/bash
#SBATCH --job-name=fastqc_raw
#SBATCH --partition=day-long-cpu
#SBATCH --cpus-per-task=2
#SBATCH --mem=4G
#SBATCH --time=02:00:00
#SBATCH --output=../logs/%x_%j.out
#SBATCH --error=../logs/%x_%j.err

source ~/.bashrc
set -euo pipefail
mamba activate qc

mkdir -p qc/raw
fastqc --threads "$SLURM_CPUS_PER_TASK" --outdir qc/raw raw_data/*.fastq.gz
multiqc --outdir qc/raw qc/raw
```

```bash
sbatch fastqc_raw.sh
squeue -u $USER
```

> **Questions**
>
> {: start="7"}
> 7. When the job is done, list `qc/raw`. What files did FastQC and MultiQC make?
{: .prompt-question }

### Look at the reports

HTML reports open in a web browser, so copy them to your laptop. **On your laptop** (not the cluster), in a new terminal:

```bash
scp "your_username@hpc.clarku.edu:~/genome_project/S166/qc/raw/*.html" .
```

(Change `S166` to your isolate.) Open the `_fastqc.html` files and `multiqc_report.html`.

> **Questions**
>
> {: start="8"}
> 8. How many reads are in each file according to FastQC? Does this match your count?
> 9. What is the read length? Is that what you expected?
> 10. What is the GC content? Look up the GC content of a published *Synechococcus* genome (e.g. WH 8101 from week 2). Does yours match?
> 11. Describe the sequence quality: per-base quality, per-tile quality and per-sequence quality scores.
> 12. Are the forward (R1) and reverse (R2) reads of similar quality? If not, how do they differ?
> 13. Which modules does FastQC flag with a warning or failure? Do any patterns look puzzling or worrying?
> 14. Outline a rough plan to improve these reads. No commands yet, but name the problems and how you'd fix each, using Zhou & Rokas as a guide.
{: .prompt-question }

## What to turn in

Submit on **Canvas**: your recorded work, answers to questions 1–14 with your commands, the completed table, and your MultiQC report.

---

<small>Adapted from *The Genome Project* exercise guidebook by Javier F. Tabima Restrepo (MIT license).</small>
