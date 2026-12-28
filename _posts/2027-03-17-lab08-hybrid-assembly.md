---
title: "Week 8: Nanopore reads & hybrid assembly"
date: 2027-03-17 10:25:00 -0400
categories: [Lab tutorials]
tags: [week 8, nanopore, assembly, unicycler]
---

**Lab dates:** Mar 17 (Sec. 901) / Mar 18 (Sec. 902)

> **Objectives**
>
> 1. Summarize a Nanopore long-read dataset.
> 2. Understand the advantages of hybrid genome assemblies.
> 3. Build a hybrid assembly with Unicycler.
> 4. Compare it with your short-read assembly and clean it of contaminants.
{: .prompt-info }

> **Record your work as you go.** Keep your commands, their key output and your notes in one document. You submit it on Canvas with your answers.
{: .prompt-tip }

Long reads can join fragments that short reads leave separate, giving **fewer, longer scaffolds**. Nanopore reads have a higher error rate than Illumina reads, however, and we have fewer of them. A **hybrid assembly** uses both: long reads for structure, short reads for accuracy.

## Set up

```bash
SAMPLE=S165                                   # CHANGE to your isolate
DATA=/home/abradshaw/course_data
cd ~/genome_project/$SAMPLE
mkdir -p hybrid
ln -s $DATA/raw_data/$SAMPLE/*ont*.fastq.gz raw_data/${SAMPLE}_ont.fastq.gz
ls -l raw_data/
```

## Part 1: What did our Nanopore run produce?

[NanoPlot](https://github.com/wdecoster/NanoPlot) summarizes long reads: how many, how long, how good. It's in your `qc` environment. Save as `hybrid/nanoplot.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=nanoplot
#SBATCH --partition=day-long-cpu
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=02:00:00
#SBATCH --output=../../logs/%x_%j.out
#SBATCH --error=../../logs/%x_%j.err

source ~/.bashrc
set -euo pipefail
mamba activate qc

SAMPLE=S165                                   # CHANGE to your isolate
NanoPlot --fastq ../raw_data/${SAMPLE}_ont.fastq.gz \
  --threads "$SLURM_CPUS_PER_TASK" --loglength \
  --outdir nanoplot_${SAMPLE}
```

```bash
cd hybrid
sbatch nanoplot.sh
```

Open `nanoplot_S165/NanoStats.txt` on the cluster, and copy `NanoPlot-report.html` to your laptop with `scp`, as in [week 3]({% link _posts/2027-02-03-lab03-fastq-quality.md %}#look-at-the-reports).

If the MinION run report (`report_*.pdf` or `.html`) is in your isolate's data folder, download that too.

> **Questions**
>
> 1. How many reads and how many bases did the run produce for your isolate?
> 2. What is the read-length N50, and how long is the longest read?
> 3. What is the mean read quality? Convert it to an error rate (Q10 = 1 error in 10 bases, Q20 = 1 in 100).
> 4. Your genome is roughly 2.5 Mb. What is the approximate long-read **depth** (total bases ÷ genome size)? Why is the true depth of *Synechococcus* probably lower? (Think about week 6.)
> 5. If you have the MinION run report: how many pores were active at the start, and did the read quality or pore count drop over the run?
{: .prompt-question }

## Part 2: Hybrid assembly with Unicycler

Given long reads with `-l`, Unicycler builds a hybrid assembly: SPAdes assembles the short reads, then `miniasm` and `racon` help bridge the contigs with long reads. Save as `hybrid/unicycler_hybrid.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=unicycler_hybrid
#SBATCH --partition=day-long-cpu
#SBATCH --cpus-per-task=16
#SBATCH --mem=64G
#SBATCH --time=23:00:00
#SBATCH --output=../../logs/%x_%j.out
#SBATCH --error=../../logs/%x_%j.err

source ~/.bashrc
set -euo pipefail
mamba activate assembly

SAMPLE=S165                                   # CHANGE to your isolate

unicycler \
  -1 ../clean/${SAMPLE}_R1.clean.fastq.gz \
  -2 ../clean/${SAMPLE}_R2.clean.fastq.gz \
  -l ../raw_data/${SAMPLE}_ont.fastq.gz \
  -t "$SLURM_CPUS_PER_TASK" \
  -o unicycler_hybrid
```

```bash
sbatch unicycler_hybrid.sh
```

When it's done, compare it with your week 5 assembly:

```bash
srun --partition=interactive-cpu --cpus-per-task=4 --mem=8G --time=01:00:00 --pty bash
mamba activate assembly
quast.py -t 4 -o quast_hybrid ../assembly/best_assembly.fasta unicycler_hybrid/assembly.fasta
cat quast_hybrid/report.txt
exit
```

> **Questions**
>
> {: start="6"}
> 6. Fill in:
>
>    | Assembly | Number of scaffolds | Total length | GC (%) | N50 | L90 |
>    |---|---|---|---|---|---|
>    | Short-read (week 5) | | | | | |
>    | Hybrid | | | | | |
>
> 7. Look at the end of `unicycler_hybrid/unicycler.log`. Are any of the contigs marked as **circular**? What would a circular contig of about 2.5 Mb mean?
{: .prompt-question }

## Part 3: Is the hybrid assembly clean?

Repeat the week 6 contamination checks on the new assembly. Your week 6 scripts work here without changes, because the input file has the same name:

```bash
cp unicycler_hybrid/assembly.fasta best_assembly.fasta
cp ../assembly/map_reads.sh ../assembly/blast_nt.sh .
sbatch map_reads.sh        # maps the short reads to the hybrid assembly
sbatch blast_nt.sh
```

Then build the BlobToolKit dataset, make the plots, and keep only the cyanobacterial scaffolds as in [week 6, Part 2]({% link _posts/2027-02-24-lab06-removing-contamination.md %}#part-2-finding-contaminant-scaffolds-with-blobtoolkit). Name the result `final_cyano_assembly.fasta`.

Finally, map the short reads to the clean assembly to see how much of the data it explains:

1. Open the script with `nano map_reads.sh` and change two lines:

   ```bash
   ASSEMBLY=final_cyano_assembly.fasta
   OUT=final_mapped
   ```

2. Submit it again with `sbatch map_reads.sh`. The results are in `final_mapped.flagstat.txt` and `final_mapped.pileup.txt`.

> **Questions**
>
> {: start="8"}
> 8. On the login node, run `sendsketch.sh` on `best_assembly.fasta`, as in week 6. Which genera does it list, and which are contaminants?
> 9. Include the blob plot. What percentage of the hybrid assembly (by length) is cyanobacterial?
> 10. Fill in as in week 6, question 1:
>
>     | Assembly | Number of reads | % reads mapped | Average coverage |
>     |---|---|---|---|
>     | Short-read, before removing contaminants (week 6) | | | |
>     | Hybrid, before removing contaminants | | | |
>     | Hybrid, cyanobacteria only | | | |
>
> 11. Did the long reads improve the assembly? Justify your answer with numbers.
{: .prompt-question }

> Your team will use its best final assembly for the rest of the project. If that is the hybrid, run Bakta on it before next week, as in [week 7]({% link _posts/2027-03-03-lab07-annotation.md %}#run-bakta), because the annotation you made then was of the short-read assembly. In `bakta.sh`, change the last line to `../hybrid/final_cyano_assembly.fasta` and `--output` to `bakta_final`.
{: .prompt-tip }

## What to turn in

Submit on **Canvas**: your recorded work, answers to questions 1–11 with your commands, the tables and your plots.

**Once per team**, before the week 9 lab, also submit your final assembly (`.fasta`) and its Bakta table (`.tsv`). Next week everyone compares them.

---

<small>Adapted from *The Genome Project* exercise guidebook by Javier F. Tabima Restrepo (MIT license).</small>
