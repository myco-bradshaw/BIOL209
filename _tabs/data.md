---
title: Course data
icon: fas fa-database
order: 6
---

Everything you need to know about the sequencing data for our *Synechococcus* genomes: where it lives, what's in it, and how to work with it on the cluster.

> Data files are kept on the cluster, not on this website. The raw reads are far too large to download to a laptop, and all analyses run on the cluster anyway.
{: .prompt-info }

## Where the data lives

| What | Location on the cluster |
|---|---|
| Raw sequencing reads (read-only) | <mark>[/home/abradshaw/course_data/raw_data]</mark> |
| Reference genomes | <mark>[/home/abradshaw/course_data/references]</mark> |
| Your team's shared working folder | <mark>[/home/abradshaw/course_data/teams/TEAM_NAME]</mark> |

## Datasets

| Strain | Team | Data type | Files | Approx. size |
|---|---|---|---|---|
| S165 | <mark>[Team]</mark> | Illumina paired-end, 150 bp | <mark>[file names]</mark> | <mark>[size]</mark> |
| S165 | <mark>[Team]</mark> | Oxford Nanopore | <mark>[file name]</mark> | <mark>[size]</mark> |
| S166 | <mark>[Team]</mark> | Illumina paired-end, 150 bp | <mark>[file names]</mark> | <mark>[size]</mark> |
| S166 | <mark>[Team]</mark> | Oxford Nanopore | <mark>[file name]</mark> | <mark>[size]</mark> |
| S167 | <mark>[Team]</mark> | Illumina paired-end, 150 bp | <mark>[file names]</mark> | <mark>[size]</mark> |
| S167 | <mark>[Team]</mark> | Oxford Nanopore | <mark>[file name]</mark> | <mark>[size]</mark> |
| <mark>[4th isolate]</mark> | <mark>[Team]</mark> | Illumina paired-end, 150 bp | <mark>[file names]</mark> | <mark>[size]</mark> |
| <mark>[4th isolate]</mark> | <mark>[Team]</mark> | Oxford Nanopore | <mark>[file name]</mark> | <mark>[size]</mark> |

All four are marine *Synechococcus* isolates from the Ahlgren Lab. The lab tutorials expect each isolate's reads in their own folder, `/home/abradshaw/course_data/raw_data/ISOLATE/`, with `R1`, `R2` and `ont` in the file names.

### Shared reference databases

Some tools need large databases. They are downloaded once for the whole class; **don't download your own copies**.

| Database | Used by | Location |
|---|---|---|
| NCBI `nt` (BLAST) | BlobToolKit, week 6 | <mark>[/home/abradshaw/course_data/databases/nt]</mark> |
| NCBI taxonomy (`new_taxdump`) | BlobToolKit, week 6 | <mark>[/home/abradshaw/course_data/databases/taxdump]</mark> |
| Bakta database (light) | Bakta, week 7 | <mark>[/home/abradshaw/course_data/databases/bakta/db-light]</mark> |
| *Synechococcus* sp. WH 8101 FASTA files | UNIX challenge, week 2 | <mark>[/home/abradshaw/course_data/references]</mark> |

## Getting the data into your workspace

Don't copy the raw reads; they're large and everyone would end up with their own duplicate. Make a *symbolic link* instead, which acts like a shortcut to the original file:

```bash
# Go to your project folder
cd ~/genome_project

# Make a folder for raw data and link the files into it
mkdir -p raw_data
ln -s /home/abradshaw/course_data/raw_data/STRAIN/*.fastq.gz raw_data/

# Check that the links work
ls -lh raw_data/
```

Then check that the files arrived intact by comparing checksums with the ones the instructor provides:

```bash
md5sum raw_data/*.fastq.gz
```

## Rules for working with shared data

1. **Never edit or delete raw data.** Every analysis starts from these files. Write your results to your own folder or your team's folder.
2. **Keep large outputs on the cluster.** Assemblies, alignments and intermediate files stay in your team folder, not on your laptop.
3. **Name files consistently,** for example `STRAIN_step_tool.ext` (`SYN01_trimmed_fastp.fastq.gz`), so your team can follow your pipeline.
4. **Write down what you ran.** Keep your commands in a script or lab notebook so every result can be reproduced.

## Useful public data

- [NCBI Genome: *Synechococcus*](https://www.ncbi.nlm.nih.gov/datasets/genome/?taxon=1129): published reference genomes to compare our assemblies against.
- [NCBI Sequence Read Archive (SRA)](https://www.ncbi.nlm.nih.gov/sra): raw reads from other sequencing projects.
