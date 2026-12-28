---
title: "Week 6: Finding & removing contamination"
date: 2027-02-24 10:25:00 -0500
categories: [Lab tutorials]
tags: [week 6, assembly, contamination, blobtoolkit]
---

**Lab dates:** Feb 24 (Sec. 901) / Feb 25 (Sec. 902)

> **Objectives**
>
> 1. Measure how deeply your reads cover your assembly.
> 2. Identify which organisms are in your assembly.
> 3. Find and remove contaminant scaffolds.
{: .prompt-info }

> **Record your work as you go.** Keep your commands, their key output and your notes in one document. You submit it on Canvas with your answers.
{: .prompt-tip }

> The BLAST job takes a few hours. **At the start of lab, make the `btk` environment, then submit two jobs:** [read mapping](#read-coverage) and [BLAST](#part-2-finding-contaminant-scaffolds-with-blobtoolkit). Finish before the week 7 lab, which uses your cleaned assembly.
{: .prompt-warning }

## Set up

You'll work on the `best_assembly.fasta` you chose in [week 5]({% link _posts/2027-02-17-lab05-short-read-assembly.md %}), in the same folder:

```bash
SAMPLE=S165                                   # CHANGE to your isolate
cd ~/genome_project/$SAMPLE/assembly
ls best_assembly.fasta
```

## Part 1: Coverage, and a first contamination check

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
> 1. From `mapped.flagstat.txt` and `mapped.pileup.txt`, fill in:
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
> {: start="2"}
> 2. Which **genera** have the highest WKID scores?
> 3. What is your assembly's WKID against *Synechococcus*?
> 4. Summarize what this tells you about your assembly.
{: .prompt-question }

## Part 2: Finding contaminant scaffolds with BlobToolKit

The sketch looks at the whole assembly at once. To keep only the *Synechococcus* scaffolds we need to know the **taxonomy and coverage of every scaffold**. [BlobToolKit](https://blobtoolkit.genomehubs.org/) does this from three things:

1. your assembly (`best_assembly.fasta`)
2. your reads mapped to it (`mapped.bam`, from Part 1). Contaminants usually have a different coverage from the target genome.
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
> {: start="5"}
> 5. Which BLAST program and task are we using, and why does it suit this search? What is the `nt` database?
> 6. What do `-max_target_seqs` and `-max_hsps` do?
> 7. What e-value threshold are we using, and what does an e-value mean?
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
> {: start="8"}
> 8. Include the blob plot and cumulative plot.
> 9. Which phylum makes up the largest share of the assembly length? Which has the most scaffolds?
> 10. What percentage of the assembly (by length) is assigned to cyanobacteria?
> 11. Describe the blob plot. Do you see separate clusters? What does each one probably represent?
> 12. Open `blob_table.tsv` (`column -t blob_table.tsv | less -S`). What does each column hold, and which ones help you decide which scaffolds to keep?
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
> {: start="13"}
> 13. You could also list the cyanobacterial scaffolds yourself. Write one command that uses `grep` and `cut` in a pipe to print their names from `blob_table.tsv`.
> 14. Give the stats of your cleaned assembly (scaffolds, total length, GC, N50, L90) next to those of `best_assembly.fasta`.
> 15. What does `sendsketch.sh` say about the cleaned assembly? Is the contamination gone?
> 16. Summarize your final short-read assembly in your own words. Is the genome size reasonable for a marine *Synechococcus*?
{: .prompt-question }

> **What we saw last year.** In 2026, the cyanobacterial part of most isolates came out at about 2.4–2.5 Mb in 30–60 Unicycler scaffolds. S165 was the exception: more than 6 Mb in total, which is far too big for one *Synechococcus* genome, so it likely carries a close relative or several strains. Long reads (week 8) are the next step for cases like that.
{: .prompt-info }

## What to turn in

Submit on **Canvas**: your recorded work, answers to questions 1–16 with your commands, the table and your plots. Write down the full path of your cleaned assembly; you'll annotate it next week.

---

<small>Adapted from *The Genome Project* exercise guidebook by Javier F. Tabima Restrepo (MIT license).</small>
