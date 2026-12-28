---
title: "Week 5: Short-read genome assembly"
date: 2027-02-17 10:25:00 -0500
categories: [Lab tutorials]
tags: [week 5, assembly, spades, unicycler]
---

**Lab dates:** Feb 17 (Sec. 901) / Feb 18 (Sec. 902)

> **Objectives**
>
> 1. Assemble a genome *de novo* (without a reference) from short reads.
> 2. Test different k-mer sizes and pick the best one.
> 3. Compare two assemblers.
> 4. Use standard metrics to judge assembly quality.
{: .prompt-info }

> **Record your work as you go.** Keep your commands, their key output and your notes in one document. You submit it on Canvas with your answers.
{: .prompt-tip }

> The assembly jobs take hours. **Submit the Part 1 and Part 2 jobs during lab**, then compare the results when they finish. You need your best assembly for the week 6 lab.
{: .prompt-warning }

New to assembly? Read [Assemblies: contigs and scaffolds]({{ '/data-formats/' | relative_url }}#assemblies-contigs-and-scaffolds) in The Crash Course first. It explains contigs, scaffolds, N50 and L90.

## Set up

Make an environment with the assembly tools (once; takes a few minutes), and a folder for this lab:

```bash
mamba create -n assembly -c conda-forge -c bioconda spades unicycler quast bbmap bwa samtools seqkit

SAMPLE=S166                                   # CHANGE to your isolate
cd ~/genome_project/$SAMPLE
mkdir -p assembly
cd assembly
```

Every job script below goes in `~/genome_project/$SAMPLE/assembly`, and reads are found with relative paths from there (`../raw_data`, `../clean`).

## Part 1: How k-mer size changes an assembly

Most short-read assemblers build a *de Bruijn graph* by cutting reads into overlapping words of length *k* (k-mers). The choice of k matters. We'll assemble the **raw** and the **cleaned** reads with [SPAdes](https://github.com/ablab/spades) at three k values: 21, 47 and 121.

Instead of six scripts, use one **job array**: SLURM runs the script six times, and `$SLURM_ARRAY_TASK_ID` (0–5) identifies each run. Save as `spades_kmers.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=spades_k
#SBATCH --partition=day-long-cpu
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=12:00:00
#SBATCH --array=0-5
#SBATCH --output=../../logs/%x_%A_%a.out
#SBATCH --error=../../logs/%x_%A_%a.err

source ~/.bashrc
set -euo pipefail
mamba activate assembly

SAMPLE=S166                                   # CHANGE to your isolate

KS=(21 47 121 21 47 121)
READS=(raw raw raw clean clean clean)
K=${KS[$SLURM_ARRAY_TASK_ID]}
R=${READS[$SLURM_ARRAY_TASK_ID]}

if [ "$R" = raw ]; then
  R1=../raw_data/${SAMPLE}_R1.fastq.gz;       R2=../raw_data/${SAMPLE}_R2.fastq.gz
else
  R1=../clean/${SAMPLE}_R1.clean.fastq.gz;    R2=../clean/${SAMPLE}_R2.clean.fastq.gz
fi

spades.py -k "$K" -1 "$R1" -2 "$R2" \
  --threads "$SLURM_CPUS_PER_TASK" --memory 32 \
  -o spades_${R}_k${K}
```

```bash
sbatch spades_kmers.sh
squeue -u $USER          # you'll see six tasks, 123456_0 ... 123456_5
```

When all six are done, compare them with [QUAST](https://quast.sourceforge.net/) (quick enough for an interactive session or a short job):

```bash
srun --partition=interactive-cpu --cpus-per-task=4 --mem=8G --time=01:00:00 --pty bash
mamba activate assembly
quast.py -t 4 -o quast_kmers spades_*_k*/scaffolds.fasta
cat quast_kmers/report.txt
exit
```

Two things to know before you compare:

- QUAST's `# contigs` and `Total length` rows count only pieces of 500 bp or longer. Use those rows for every assembly.
- SPAdes corrects read errors itself before it assembles, so the raw and cleaned reads may give more similar results than you expect.

> **Longer isn't always better.** Our cultures contain other bacteria, and their DNA adds to the total length. You'll remove it in week 6. For now, judge an assembly by how fragmented it is (number of scaffolds, N50, L90) and treat a total far above 2.5 Mb as a sign of contamination.
{: .prompt-warning }

> **Questions**
>
> 1. Fill in the table (from QUAST's `report.txt`, which calls scaffolds "contigs"):
>
>    | Reads | k | Number of scaffolds | Total length | GC (%) | N50 | L90 |
>    |---|---|---|---|---|---|---|
>    | Raw | 21 | | | | | |
>    | Raw | 47 | | | | | |
>    | Raw | 121 | | | | | |
>    | Clean | 21 | | | | | |
>    | Clean | 47 | | | | | |
>    | Clean | 121 | | | | | |
>
> 2. Define a k-mer in your own words.
> 3. Pick one row of your table. What do its N50 and L90 tell you about that assembly?
> 4. Which k gave the best assembly, and did cleaning the reads help? Explain using the table.
{: .prompt-question }

## Part 2: Letting the assembler choose k (Unicycler)

Testing k by hand is slow. [Unicycler](https://github.com/rrwick/Unicycler) is a pipeline built for bacterial genomes: it runs SPAdes over a range of k values, keeps the best graph, and cleans it up. Unlike SPAdes on its own, it doesn't correct read errors first, and it discards contigs with much lower depth than the main genome, which removes some contamination. Save as `unicycler_short.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=unicycler_short
#SBATCH --partition=day-long-cpu
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=23:00:00
#SBATCH --array=0-1
#SBATCH --output=../../logs/%x_%A_%a.out
#SBATCH --error=../../logs/%x_%A_%a.err

source ~/.bashrc
set -euo pipefail
mamba activate assembly

SAMPLE=S166                                   # CHANGE to your isolate

if [ "$SLURM_ARRAY_TASK_ID" -eq 0 ]; then
  R=raw;   R1=../raw_data/${SAMPLE}_R1.fastq.gz;    R2=../raw_data/${SAMPLE}_R2.fastq.gz
else
  R=clean; R1=../clean/${SAMPLE}_R1.clean.fastq.gz; R2=../clean/${SAMPLE}_R2.clean.fastq.gz
fi

unicycler -1 "$R1" -2 "$R2" -t "$SLURM_CPUS_PER_TASK" -o unicycler_${R}
```

You can submit this at the same time as Part 1. The final assembly is `unicycler_raw/assembly.fasta` and `unicycler_clean/assembly.fasta`; the log `unicycler.log` in each folder says which k-mer it chose.

Add them to the QUAST comparison, again in an interactive session:

```bash
srun --partition=interactive-cpu --cpus-per-task=4 --mem=8G --time=01:00:00 --pty bash
mamba activate assembly
quast.py -t 4 -o quast_all spades_*_k*/scaffolds.fasta unicycler_*/assembly.fasta
cat quast_all/report.txt
exit
```

> **Questions**
>
> {: start="5"}
> 5. Which k-mer did Unicycler choose for each read set?
> 6. Which assembly is best overall: one of the SPAdes runs or a Unicycler run? Justify your choice with numbers.
{: .prompt-question }

Copy your chosen assembly to a fixed name so next week's lab can refer to it:

```bash
cp unicycler_clean/assembly.fasta best_assembly.fasta      # CHANGE if you chose another
```

## What to turn in

Submit on **Canvas**: your recorded work, answers to questions 1–6 with your commands, and the table. Write down the full path of `best_assembly.fasta`; you'll check it for contamination next week.

---

<small>Adapted from *The Genome Project* exercise guidebook by Javier F. Tabima Restrepo (MIT license).</small>
