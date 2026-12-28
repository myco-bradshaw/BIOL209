---
title: "Week 2: UNIX challenge & submitting jobs to the cluster"
date: 2027-01-27 10:25:00 -0500
categories: [Lab tutorials]
tags: [week 2, unix, slurm]
---

**Lab dates:** Jan 27 (Sec. 901) / Jan 28 (Sec. 902)

> **Objectives**
>
> 1. Log in to the Clark cluster and set up the folders and software you'll use all semester.
> 2. Practice the command-line skills from Introduction to Bioinformatics on real genome files.
> 3. Write, submit and check your first SLURM job.
{: .prompt-info }

> **Record your work as you go.** Keep your commands, their key output and your notes in one document. You submit it on Canvas with your answers.
{: .prompt-tip }

## Part 1: Get set up on the cluster

### Log in

Off campus? Connect to the [Clark VPN]({{ '/vpn/' | relative_url }}) first. Then, from a terminal on your laptop:

```bash
ssh your_username@hpc.clarku.edu
```

Your prompt now ends in `@head`: you're on the **login node**. It's fine for looking at files and short commands, but anything heavy goes in a job (Part 3). See [The cluster]({{ '/cluster/' | relative_url }}) tab for the full picture.

### Make your folders

You'll keep everything for this course in one folder in your home directory:

```bash
mkdir -p ~/genome_project/unix_challenge ~/genome_project/logs
cd ~/genome_project
ls
```

### Make this week's environment

You installed mamba in [week 1]({% link _posts/2027-01-20-lab01-cluster-access-mamba.md %}). Now make `qc`, the environment for looking at and cleaning reads. You'll use it in most labs. This takes a few minutes:

```bash
mamba create -n qc -c conda-forge -c bioconda fastqc fastp multiqc seqkit nanoplot
mamba activate qc
seqkit version      # should print a version number
```

> If `mamba` is not found, go back to [week 1]({% link _posts/2027-01-20-lab01-cluster-access-mamba.md %}#troubleshooting) and finish the install first.
{: .prompt-warning }

## Part 2: The UNIX challenge

The genome of a published relative of our isolates, *Synechococcus* sp. WH 8101, is on the cluster in three FASTA files:

| File | What it holds |
|---|---|
| `Syn_WH8101.asmb.fasta` | the assembled genome |
| `Syn_WH8101.cds.fasta` | the coding sequences (genes) |
| `Syn_WH8101.aa.fasta` | the proteins |

Link them into your folder (a link is a shortcut, so nobody duplicates the data):

```bash
cd ~/genome_project/unix_challenge
ln -s /home/abradshaw/course_data/references/Syn_WH8101.*.fasta .
ls -l
```

Answer the questions below using only command-line tools (`head`, `less`, `grep`, `wc`, `cut`, `sort`, `uniq`, `tr`, pipes `|`...). These files are small, so it's fine to run these on the login node.

> **Include the command you used for every answer.** An answer without its command gets partial credit at most.
{: .prompt-warning }

> **Questions**
>
> 1. How many lines are in each FASTA file?
> 2. How many sequences are in each FASTA file?
> 3. What kind of molecule (DNA or protein) is in each file? How can you tell?
> 4. Why are `Syn_WH8101.asmb.fasta` and `Syn_WH8101.cds.fasta` different from each other?
> 5. Give at least **five** different gene or protein names from these files.
> 6. Count each nucleotide (A, T, C and G) in the whole genome file, and compare it with the nucleotide content of the coding sequence file. Report the GC content of each.
> 7. In which of the three files can you find `WP_174719562.1`, `WP_130130567.1` and `WP_130130558.1`?
> 8. Find the functions of `WP_130130185.1` and `WP_130130145.1` in `Syn_WH8101.aa.fasta` and put them in a table.
> 9. How many proteins are annotated as `hypothetical protein`?
> 10. Give two more protein functions and the number of proteins with each.
> 11. How would you pull out just the sequence names (headers) from each file?
{: .prompt-question }

> `grep -c '>' file.fasta` counts header lines. `grep -v '>' file.fasta | tr -d '\n' | wc -c` counts sequence characters. Combine `grep`, `fold -w1`, `sort` and `uniq -c` to count letters.
{: .prompt-tip }

## Part 3: Your first SLURM job

Real analyses run on the **compute nodes**, not the login node. You write a *job script* and submit it to SLURM with `sbatch`.

In `~/genome_project/unix_challenge`, make a file with `nano stats_job.sh` and paste this in. To save and close it, press **Ctrl-O**, **Enter**, then **Ctrl-X**.

```bash
#!/bin/bash
#SBATCH --job-name=wh8101_stats
#SBATCH --partition=short-cpu        # 1-hour limit: plenty for this
#SBATCH --cpus-per-task=2
#SBATCH --mem=2G
#SBATCH --time=00:10:00
#SBATCH --output=../logs/%x_%j.out
#SBATCH --error=../logs/%x_%j.err

source ~/.bashrc
set -euo pipefail
mamba activate qc

echo "Running on $(hostname)"
seqkit stats --all --tabular --threads "$SLURM_CPUS_PER_TASK" Syn_WH8101.*.fasta > wh8101_stats.tsv
echo "Finished at $(date)"
```

Submit it and watch it:

```bash
sbatch stats_job.sh          # prints: Submitted batch job 123456
squeue -u $USER              # PD = waiting, R = running; gone = finished
cat ../logs/wh8101_stats_*.out
column -t wh8101_stats.tsv
sacct -j 123456 --format=JobID,JobName,State,Elapsed,MaxRSS   # use your job ID
```

> **Questions**
>
> {: start="12"}
> 12. Paste your job script and the contents of your `.out` log. Which node did the job run on?
> 13. Do the `seqkit stats` numbers agree with your answers to questions 2 and 6? (`sum_len` is the total length; `GC(%)` is the GC content.)
> 14. What would happen to a job that needs 3 hours if you left out the `--partition` line? Which partition would you use instead? (Hint: [The cluster]({{ '/cluster/' | relative_url }}) tab.)
> 15. Why do we put heavy work in a job instead of running it on the login node?
{: .prompt-question }

## What to turn in

Submit one document on **Canvas** with your recorded work and your answers to questions 1–15, including the command for each answer.

---

<small>Adapted from *The Genome Project* exercise guidebook by Javier F. Tabima Restrepo (MIT license).</small>
