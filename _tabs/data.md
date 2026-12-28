---
title: Course data
icon: fas fa-database
order: 7
---

Where our *Synechococcus* sequencing data is stored, what it contains, and how to use it on the cluster.

> **Leave the raw reads where they are.** They are too large for a laptop, and copies waste shared disk space. The labs show you how to link to them instead.
{: .prompt-info }

## Where the data lives

All course data is in **`/home/abradshaw/course_data`** on the cluster. The folders below are inside it.

| What | Folder |
|---|---|
| Raw sequencing reads (read-only), one folder per isolate | <mark>[raw_data/ISOLATE]</mark> |
| Reference genome, *Synechococcus* sp. WH 8101 (week 2) | <mark>[references]</mark> |
| Finished genomes and annotations to compare (week 9) | <mark>[comparative]</mark> |
| Your team's shared folder | <mark>[teams/TEAM_NAME]</mark> |

## Datasets

Each team works on one marine *Synechococcus* isolate from the Ahlgren Lab. S165 is a class example of a culture that may hold more than one strain (see [week 6]({% link _posts/2027-02-24-lab06-removing-contamination.md %})), so no team is assigned to it.

| Isolate | Team | Illumina reads (paired-end, 150 bp) | Oxford Nanopore reads |
|---|---|---|---|
| S165 | None (class example) | <mark>[file names, size]</mark> | <mark>[file name, size]</mark> |
| S166 | <mark>[Team]</mark> | <mark>[file names, size]</mark> | <mark>[file name, size]</mark> |
| S167 | <mark>[Team]</mark> | <mark>[file names, size]</mark> | <mark>[file name, size]</mark> |
| <mark>[4th isolate]</mark> | <mark>[Team]</mark> | <mark>[file names, size]</mark> | <mark>[file name, size]</mark> |

### Shared reference databases

Some tools need large databases. They are downloaded once for the whole class; **don't download your own copies**.

| Database | Used by | Folder |
|---|---|---|
| NCBI `nt` (BLAST) | BlobToolKit, weeks 6 and 8 | `/home/abradshaw/nt` |
| NCBI taxonomy (`new_taxdump`) | BlobToolKit, weeks 6 and 8 | <mark>[databases/taxdump]</mark> |
| Bakta database (light) | Bakta, week 7 | <mark>[databases/bakta/db-light]</mark> |

## Getting the data into your workspace

You link the reads into your own folder, `~/genome_project/ISOLATE/raw_data`, in the labs: Illumina reads in [week 3]({% link _posts/2027-02-03-lab03-fastq-quality.md %}#set-up-your-sample-folder) and Nanopore reads in [week 8]({% link _posts/2027-03-17-lab08-hybrid-assembly.md %}#set-up).

## Rules for working with shared data

1. **Never edit or delete raw data.** Every analysis starts from these files. Write your results to your own folder or your team's folder.
2. **Keep large outputs on the cluster.** Don't copy reads or alignment (`.bam`) files to your laptop.
3. **Name files consistently,** for example `S166_R1.clean.fastq.gz`, so your team can follow your pipeline.
4. **Write down what you ran.** Keep your commands in a script or document so every result can be reproduced.

## Useful public data

- [NCBI Genome: *Synechococcus*](https://www.ncbi.nlm.nih.gov/datasets/genome/?taxon=1129): published reference genomes to compare our assemblies against.
- [NCBI Sequence Read Archive (SRA)](https://www.ncbi.nlm.nih.gov/sra): raw reads from other sequencing projects.
