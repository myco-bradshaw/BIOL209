---
title: "Week 9: Comparing genomes"
date: 2027-03-24 10:25:00 -0400
categories: [Lab tutorials]
tags: [week 9, comparative genomics, fastani, mummer]
---

**Lab dates:** Mar 24 (Sec. 901) / Mar 25 (Sec. 902)

> **Objectives**
>
> 1. Measure how similar the class's *Synechococcus* genomes are.
> 2. Align two genomes and count the SNPs between them.
> 3. Find the genes two genomes share, and the genes only one has.
{: .prompt-info }

> **Record your work as you go.** Keep your commands, their key output and your notes in one document. You submit it on Canvas with your answers.
{: .prompt-tip }

You'll compare your isolate with the other class isolates and a published reference, *Synechococcus* sp. WH 8101. Each command takes seconds to a few minutes, so there are no job scripts this week.

## Set up

Make the environment (once), on the login node:

```bash
mamba create -n compare -c conda-forge -c bioconda fastani mummer4
```

Start an interactive session and link the genomes into a new folder:

```bash
srun --partition=interactive-cpu --cpus-per-task=4 --mem=8G --time=02:00:00 --pty bash
mamba activate compare

SAMPLE=S165                    # CHANGE to your isolate
SHARED=/home/abradshaw/course_data/comparative

mkdir -p ~/genome_project/comparative
cd ~/genome_project/comparative
ln -s $SHARED/genomes/*.fasta .
ls
```

You should see one FASTA file per isolate, plus `WH8101.fasta`.

## Part 1: How similar are the genomes?

**Average nucleotide identity (ANI)** is the average percentage of matching bases across the regions two genomes share. Two bacteria with an ANI of about 95% or more are usually considered the same species.

Compare every genome with every other using [FastANI](https://github.com/ParBLiSS/FastANI):

```bash
ls *.fasta > genomes.txt
fastANI --ql genomes.txt --rl genomes.txt -t 4 -o ani.tsv
```

Show the results for your isolate, most similar first:

```bash
grep "^$SAMPLE" ani.tsv | sort -k3,3nr
```

The columns are: your genome, the other genome, ANI (%), fragments of your genome that matched, and total fragments in your genome. FastANI leaves out pairs with an ANI much below 80%, so a missing genome is a distant one.

> **Questions**
>
> 1. Make a table of your isolate's ANI to each of the other genomes. Write "too distant" for any that are missing.
> 2. Why does your isolate have an ANI of about 100% with itself?
> 3. Which genome is closest to yours? Are they the same species by the 95% rule?
{: .prompt-question }

## Part 2: How many SNPs separate two genomes?

A **SNP** is a difference in a single base. To find SNPs, align the genomes and look for mismatches. `dnadiff`, part of [MUMmer](https://github.com/mummer4/mummer), does both.

Compare your genome with the **closest class isolate** from Part 1. If no isolate was listed, choose any one.

```bash
OTHER=S166      # CHANGE to the isolate you chose
dnadiff -p snps $SAMPLE.fasta $OTHER.fasta
```

Pull three lines out of the report:

```bash
grep -E "AlignedBases|TotalSNPs" snps.report
grep -m 1 "AvgIdentity" snps.report
```

The first number on each line is for your genome and the second is for the other one. `AlignedBases` also gives the percentage of each genome that aligned.

> **Questions**
>
> {: start="4"}
> 4. What percentage of your genome aligned to the other one? What might the unaligned part be?
> 5. How many SNPs are there? Divide by the number of aligned bases to get SNPs per 1,000 bases.
> 6. SNPs are counted only in aligned regions. Why could two distantly related genomes give a misleadingly low SNP count?
{: .prompt-question }

## Part 3: Which genes do they share?

Bakta gave a short name, such as `psbA`, to each gene it recognized. Names are in column 7 of its `.tsv` file. Make a sorted list of the names in each genome:

```bash
for G in $SAMPLE $OTHER; do
  grep -v '^#' $SHARED/annotations/$G.tsv | cut -f 7 \
    | grep -v '^$' | sort -u > $G.genes.txt
done
wc -l *.genes.txt
```

`comm` compares two sorted lists:

```bash
comm -12 $SAMPLE.genes.txt $OTHER.genes.txt > shared.txt       # both
comm -23 $SAMPLE.genes.txt $OTHER.genes.txt > only_mine.txt    # yours only
comm -13 $SAMPLE.genes.txt $OTHER.genes.txt > only_other.txt   # other only
wc -l shared.txt only_mine.txt only_other.txt
```

Look up what a gene does (replace `psbA` with a name from your lists):

```bash
grep -w "psbA" $SHARED/annotations/$SAMPLE.tsv | cut -f 7,8
```

For a gene in `only_other.txt`, use `$OTHER.tsv` instead. When you're done, type `exit` to end the session.

> **Questions**
>
> {: start="7"}
> 7. Draw a two-circle Venn diagram with the number of shared genes and the number found only in each genome.
> 8. Choose one shared gene and one found in only one genome. What does each do?
> 9. This method skips genes without a name, including hypothetical proteins. Give one other reason a gene could be missing from your list even though the bacterium has it.
> 10. In 3–4 sentences, summarize how similar the two genomes are, using your ANI, SNP and gene results.
{: .prompt-question }

> Matching names is a quick first look. For your project, compare the protein sequences with an orthology method from the week 8 lectures.
{: .prompt-tip }

## What to turn in

Submit on **Canvas**: your recorded work, answers to questions 1–10 with your commands, the ANI table and the Venn diagram.
