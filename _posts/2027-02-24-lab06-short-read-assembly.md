---
title: "Week 6: Short-read assembly & removing contamination"
date: 2027-02-24 10:25:00 -0500
categories: [Lab tutorials]
tags: [week 6, assembly, spades, unicycler, blobtoolkit]
---

**Lab dates:** Feb 24 (Sec. 901) / Feb 25 (Sec. 902)

> **Objectives**
>
> 1. Understand the algorithms and programs used for *de novo* assembly.
> 2. Test different k-mer sizes and pick the best one.
> 3. Compare assemblers for short reads.
> 4. Use standard metrics to judge assembly quality.
> 5. Find and remove contaminant sequences from an assembly.
{: .prompt-info }

> **Record your work as you go.** Keep your commands, their key output and your notes in one document. You submit it on Canvas with your answers.
{: .prompt-tip }

> Several jobs in this lab take hours. **Submit the Part 1 jobs at the start of lab** and read ahead while they run. Finish Parts 3–4 before the week 7 lab, which uses your cleaned assembly.
{: .prompt-warning }

## Set up

Make an environment with the assembly tools (once; takes a few minutes), and a folder for this lab:

```bash
mamba create -n assembly -c conda-forge -c bioconda spades unicycler quast bbmap bwa samtools seqkit

SAMPLE=S165                                   # CHANGE to your isolate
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

SAMPLE=S165                                   # CHANGE to your isolate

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

For a quick one-line summary of a single assembly, BBMap's `stats.sh in=spades_clean_k47/scaffolds.fasta` also works.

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

Testing k by hand is slow. [Unicycler](https://github.com/rrwick/Unicycler) is a pipeline built for bacterial genomes: it runs SPAdes over a range of k values, keeps the best graph, and cleans it up. Save as `unicycler_short.sh`:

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

SAMPLE=S165                                   # CHANGE to your isolate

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

Copy your chosen assembly to a fixed name so the rest of the lab can refer to it:

```bash
cp unicycler_clean/assembly.fasta best_assembly.fasta      # CHANGE if you chose another
```

## Part 3: Coverage, and a first contamination check

### Read coverage

Map the cleaned reads back to your assembly to see how deeply each part is covered. Save as `map_reads.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=map_reads
#SBATCH --partition=day-long-cpu
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=04:00:00
#SBATCH --output=../../logs/%x_%j.out
#SBATCH --error=../../logs/%x_%j.err

source ~/.bashrc
set -euo pipefail
mamba activate assembly

SAMPLE=S165                                   # CHANGE to your isolate
ASSEMBLY=best_assembly.fasta                  # the assembly to map to
OUT=mapped                                    # start of the output file names
T=$SLURM_CPUS_PER_TASK

bwa index "$ASSEMBLY"
bwa mem -t "$T" "$ASSEMBLY" \
    ../clean/${SAMPLE}_R1.clean.fastq.gz ../clean/${SAMPLE}_R2.clean.fastq.gz \
  | samtools sort -@ "$T" -o "$OUT.bam" -
samtools index "$OUT.bam"

samtools flagstat "$OUT.bam" > "$OUT.flagstat.txt"
pileup.sh in="$OUT.bam" out="$OUT.coverage.txt" > "$OUT.pileup.txt" 2>&1
```

[The Crash Course]({{ '/data-formats/' | relative_url }}#sam-and-bam-aligned-reads) tab explains the BAM format.

> **Questions**
>
> {: start="7"}
> 7. From `mapped.flagstat.txt` and `mapped.pileup.txt`, fill in:
>
>    | Assembly you chose | Number of reads | % reads mapped | Average coverage |
>    |---|---|---|---|
>    | | | | |
{: .prompt-question }

### A quick sketch check

Our cultures aren't axenic, so the assembly may contain DNA from other bacteria. A **sketch** is a compact, hashed summary of a genome's k-mers. Comparing your assembly's sketch with those of NCBI RefSeq genomes shows within seconds which organisms it contains.

BBMap's `sendsketch.sh` sends the sketch to a public server, so run it **on the login node** (compute nodes may not reach the internet). It takes a few seconds:

```bash
mamba activate assembly
sendsketch.sh in=best_assembly.fasta refseq
```

The columns are: **WKID** weighted k-mer identity, **KID** k-mer identity, **ANI** average nucleotide identity, **SSU** 16S identity, **Complt** how much of the reference genome your assembly contains, **Matches** k-mers shared with the reference, **Unique** k-mers shared with that reference and no other. A WKID of 100% against *Synechococcus* would mean every k-mer in your assembly matches *Synechococcus*.

> **Questions**
>
> {: start="8"}
> 8. Which **genera** have the highest WKID scores?
> 9. What is your assembly's WKID against *Synechococcus*?
> 10. Summarize what this tells you about your assembly.
{: .prompt-question }

## Part 4: Finding contaminant scaffolds with BlobToolKit

The sketch looks at the whole assembly at once. To keep only the *Synechococcus* scaffolds we need to know the **taxonomy and coverage of every scaffold**. [BlobToolKit](https://blobtoolkit.genomehubs.org/) does this from three things:

1. your assembly (`best_assembly.fasta`)
2. your reads mapped to it (`mapped.bam`, from Part 3). Contaminants usually have a different coverage from the target genome.
3. a BLAST search of every scaffold against NCBI's `nt` database, which assigns each scaffold to a taxon

Make the BlobToolKit environment (once):

```bash
mamba create -n btk -c conda-forge -c bioconda blobtoolkit blast
```

### BLAST every scaffold

This is the slowest step (a few hours). Save as `blast_nt.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=blast_nt
#SBATCH --partition=day-long-cpu
#SBATCH --cpus-per-task=16
#SBATCH --mem=64G
#SBATCH --time=23:00:00
#SBATCH --output=../../logs/%x_%j.out
#SBATCH --error=../../logs/%x_%j.err

source ~/.bashrc
set -euo pipefail
mamba activate btk

DB=/home/abradshaw/course_data/databases

blastn -task megablast \
  -query best_assembly.fasta \
  -db $DB/nt/nt \
  -outfmt "6 qseqid staxids bitscore std" \
  -max_target_seqs 10 -max_hsps 1 -evalue 1e-25 \
  -num_threads "$SLURM_CPUS_PER_TASK" \
  -out best_assembly.blastn.out
```

> **Questions**
>
> {: start="11"}
> 11. Which BLAST program and task are we using, and why does it suit this search? What is the `nt` database?
> 12. What do `-max_target_seqs` and `-max_hsps` do?
> 13. What e-value threshold are we using, and what does an e-value mean?
{: .prompt-question }

### Build the BlobToolKit dataset

When BLAST has finished, these steps take a few minutes. Run them in an interactive session:

```bash
srun --partition=interactive-cpu --cpus-per-task=4 --mem=16G --time=02:00:00 --pty bash
mamba activate btk
SAMPLE=S165                                   # CHANGE to your isolate
DB=/home/abradshaw/course_data/databases

# 1. A "BlobDir" from the assembly (1129 is the NCBI taxon ID for Synechococcus)
blobtools create --fasta best_assembly.fasta --taxid 1129 --taxdump $DB/taxdump blobdir

# 2. Add the BLAST hits, turned into a taxon for each scaffold
blobtools add --hits best_assembly.blastn.out --taxrule bestsumorder --taxdump $DB/taxdump blobdir

# 3. Add read coverage
blobtools add --cov mapped.bam --threads 4 blobdir

# 4. Plots
blobtk plot -d blobdir -v blob       -o blobplot.png
blobtk plot -d blobdir -v cumulative -o cumulative.png
blobtk plot -d blobdir -v snail      -o snail.png

# 5. A per-phylum summary and a per-scaffold table
blobtools filter --summary summary.json --table blob_table.tsv blobdir
```

Copy the PNG files to your laptop with `scp`, as in [week 3]({% link _posts/2027-02-03-lab03-fastq-quality.md %}#look-at-the-reports).

**The blob plot** has one circle per scaffold: GC content along the bottom, coverage up the side (log scale), circle size = scaffold length, color = phylum. Scaffolds from one genome cluster together at similar GC and coverage; contaminants sit apart. The histograms along the edges sum scaffold length by GC and by coverage. **The cumulative plot** shows how much of the assembly's total length each phylum makes up.

> **Questions**
>
> {: start="14"}
> 14. Include the blob plot and cumulative plot.
> 15. Which phylum makes up the largest share of the assembly length? Which has the most scaffolds?
> 16. What percentage of the assembly (by length) is assigned to cyanobacteria?
> 17. Describe the blob plot. Do you see separate clusters? What does each one probably represent?
> 18. Open `blob_table.tsv` (`column -t blob_table.tsv | less -S`). What does each column hold, and which ones help you decide which scaffolds to keep?
{: .prompt-question }

### Keep only the cyanobacterial scaffolds

`blobtools filter` writes a new FASTA without the scaffolds you filter out. Check the exact phylum name used in your table first (NCBI now calls the phylum *Cyanobacteriota*; older databases say *Cyanobacteria*):

```bash
head -3 blob_table.tsv                       # the phylum should be the 6th column
cut -f 6 blob_table.tsv | sort | uniq -c     # CHANGE 6 if it is a different column
```

Then keep only that phylum, changing `Cyanobacteriota` below if your table spells it differently (`--invert` flips the filter, so listed phyla are kept instead of removed):

```bash
blobtools filter \
  --param bestsumorder_phylum--Keys=Cyanobacteriota \
  --invert \
  --fasta best_assembly.fasta \
  --summary STDOUT \
  blobdir
mv best_assembly.filtered.fasta ${SAMPLE}_cyano_assembly.fasta
exit
```

Back on the login node, compare the stats of the two assemblies and check the cleaned one with a sketch:

```bash
mamba activate assembly
SAMPLE=S165                                   # CHANGE to your isolate
stats.sh in=best_assembly.fasta
stats.sh in=${SAMPLE}_cyano_assembly.fasta
sendsketch.sh in=${SAMPLE}_cyano_assembly.fasta refseq
```

> **Questions**
>
> {: start="19"}
> 19. You could also list the cyanobacterial scaffolds yourself. Write one command that uses `grep` and `cut` in a pipe to print their names from `blob_table.tsv`.
> 20. Give the stats of your cleaned assembly (scaffolds, total length, GC, N50, L90) next to those of `best_assembly.fasta`.
> 21. What does `sendsketch.sh` say about the cleaned assembly? Is the contamination gone?
> 22. Summarize your final short-read assembly in your own words. Is the genome size reasonable for a marine *Synechococcus*?
{: .prompt-question }

> **What we saw last year.** In 2026, the cyanobacterial part of most isolates came out at about 2.4–2.5 Mb in 30–60 Unicycler scaffolds. S165 was the exception: more than 6 Mb in total, which is far too big for one *Synechococcus* genome, so it likely carries a close relative or several strains. Long reads (week 8) are the next step for cases like that.
{: .prompt-info }

## What to turn in

Submit on **Canvas**: your recorded work, answers to questions 1–22 with your commands, the tables, and your plots. Write down the full path of `best_assembly.fasta` and your cleaned assembly; you'll annotate it next week.

---

<small>Adapted from *The Genome Project* exercise guidebook by Javier F. Tabima Restrepo (MIT license).</small>
