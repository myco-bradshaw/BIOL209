---
title: "Week 4: Improving Illumina read quality"
date: 2027-02-10 10:25:00 -0500
categories: [Lab tutorials]
tags: [week 4, fastp, trimming, illumina]
---

**Lab dates:** Feb 10 (Sec. 901) / Feb 11 (Sec. 902)

> **Objectives**
>
> 1. Understand quality control (QC) for sequencing experiments.
> 2. Recognize common errors in Illumina reads.
> 3. Propose a fix for each problem.
> 4. Clean reads with `fastp` and check the result.
{: .prompt-info }

> **Record your work as you go.** Keep your commands, their key output and your notes in one document. You submit it on Canvas with your answers.
{: .prompt-tip }

## The problems we found

Last week's FastQC reports showed problems that can degrade an assembly. In past years, for example, the S166 reads had:

- a high percentage of **adapter** sequence at the ends of the R2 reads
- **lower quality in the last 5–7 bases** of the reads
- a set of reads **shorter** than the expected 150 bp
- reads whose **average quality** is well below the maximum
- a **bimodal GC content** distribution (two peaks)

Check which of these your isolate has (and whether it has others) using your own reports from week 3.

> **Questions**
>
> 1. List the problems in your isolate's reads, and for each one say which FastQC module shows it.
> 2. Which of these problems can trimming fix, and which can't? (Think about the GC peaks: what could cause two of them?)
{: .prompt-question }

## Set up

```bash
SAMPLE=S166                                   # CHANGE to your isolate
cd ~/genome_project/$SAMPLE
```

## Cleaning reads with fastp

[`fastp`](https://github.com/OpenGene/fastp) trims adapters, cuts low-quality ends, drops short or poor reads and writes its own before-and-after report, all in one pass. It's already in your `qc` environment.

The options you're most likely to want:

| Problem | fastp option | What it does |
|---|---|---|
| Adapters | `--detect_adapter_for_pe` | Searches the reads for adapter sequences. (For pairs, fastp already trims adapters it finds by overlapping R1 and R2.) |
| Poor bases at the 3′ end | `--trim_tail1 N` / `--trim_tail2 N` | Cuts a fixed N bases off the end of R1 / R2 |
| | `--cut_right --cut_right_mean_quality Q` | Slides a window along each read and cuts once quality drops below Q |
| Poor bases at the 5′ start | `--trim_front1 N` / `--trim_front2 N` | Cuts N bases off the start |
| Low-quality reads | `--qualified_quality_phred Q` with `--unqualified_percent_limit P` | Drops a read if more than P% of its bases are below Q |
| | `--average_qual Q` | Drops a read whose mean quality is below Q |
| Short reads | `--length_required L` | Drops reads shorter than L after trimming |
| Duplicates | `--dedup` | Removes duplicate read pairs |
| Mismatches in overlapping pairs | `--correction` | Fixes bases where R1 and R2 overlap and disagree |

fastp only keeps a pair if **both** reads pass; a read whose partner failed goes to the "unpaired" files.

### Your cleaning job

Save this as `fastp_clean.sh` in `~/genome_project/$SAMPLE`. **Add the options in your plan** after the `--length_required` line, one per line, each ending with a space and a `\`:

```bash
#!/bin/bash
#SBATCH --job-name=fastp
#SBATCH --partition=day-long-cpu
#SBATCH --cpus-per-task=8
#SBATCH --mem=8G
#SBATCH --time=02:00:00
#SBATCH --output=../logs/%x_%j.out
#SBATCH --error=../logs/%x_%j.err

source ~/.bashrc
set -euo pipefail
mamba activate qc

SAMPLE=S166                                   # CHANGE to your isolate
mkdir -p clean qc/clean

fastp \
  --in1  raw_data/${SAMPLE}_R1.fastq.gz \
  --in2  raw_data/${SAMPLE}_R2.fastq.gz \
  --out1 clean/${SAMPLE}_R1.clean.fastq.gz \
  --out2 clean/${SAMPLE}_R2.clean.fastq.gz \
  --unpaired1 clean/${SAMPLE}_R1.unpaired.fastq.gz \
  --unpaired2 clean/${SAMPLE}_R2.unpaired.fastq.gz \
  --detect_adapter_for_pe \
  --length_required 100 \
  --thread "$SLURM_CPUS_PER_TASK" \
  --html qc/clean/${SAMPLE}_fastp.html \
  --json qc/clean/${SAMPLE}_fastp.json

# FastQC on the cleaned reads, then one MultiQC report with raw and clean side by side
# (--dirs adds the folder to each sample name, so raw and clean stay separate)
fastqc --threads "$SLURM_CPUS_PER_TASK" --outdir qc/clean clean/${SAMPLE}_R?.clean.fastq.gz
multiqc --force --dirs --outdir qc/compare qc/raw qc/clean
```

```bash
sbatch fastp_clean.sh
```

> This example removes adapters, drops reads shorter than 100 bp, and applies fastp's default quality filter (a read is dropped if more than 40% of its bases are below Q15). Decide what else your reads need and justify each value (bases trimmed, quality threshold, minimum length).
{: .prompt-warning }

> Try settings quickly before the full run: make a small test file with `zcat raw_data/${SAMPLE}_R1.fastq.gz | head -400000 > test_R1.fq` (and the same for R2), then run fastp on those in an interactive session (`srun --partition=interactive-cpu --cpus-per-task=4 --mem=4G --time=01:00:00 --pty bash`).
{: .prompt-tip }

Copy `qc/clean/${SAMPLE}_fastp.html` and `qc/compare/multiqc_report.html` to your laptop with `scp`, as in [week 3]({% link _posts/2027-02-03-lab03-fastq-quality.md %}#look-at-the-reports).

> **Questions**
>
> {: start="3"}
> 3. Fill in a table with one row per problem: the problem, the fastp option you chose, the value you chose, and why.
> 4. Paste your final `fastp` command.
> 5. From the fastp report: how many reads and bases were there before and after cleaning? What percentage of reads passed? What fraction of reads had adapters?
> 6. Compare the FastQC results before and after cleaning (the MultiQC report shows them side by side). Which problems were fixed? Which remain, and why?
> 7. Where on the cluster are your cleaned reads? (Give the full path; we'll use them for assembly.)
{: .prompt-question }

## What to turn in

Submit on **Canvas**: your recorded work, answers to questions 1–7, the fastp HTML report and your comparison MultiQC report.

---

<small>Adapted from *The Genome Project* exercise guidebook by Javier F. Tabima Restrepo (MIT license).</small>
