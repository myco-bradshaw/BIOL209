---
title: "The Crash Course: Genomics data formats"
icon: fas fa-dna
order: 8
---

Genomics runs on a small set of file types, and nearly all of them are plain text you can read yourself. This page explains the ones you'll meet in this course: what each file is, what it looks like inside, and what to watch out for.

{% include formats-map.html %}

## At a glance

| File | Extensions | What it holds | First used |
|---|---|---|---|
| [FASTA](#fasta-sequences) | `.fasta` `.fa` `.fna` `.ffn` `.faa` | Sequences: DNA, RNA or protein | [Week 2]({% link _posts/2027-01-27-lab02-unix-cluster.md %}) |
| [FASTQ](#fastq-sequencing-reads) | `.fastq` `.fq` | Sequencing reads, with a quality for every base | [Week 3]({% link _posts/2027-02-03-lab03-fastq-quality.md %}) |
| [Assembly](#assemblies-contigs-and-scaffolds) | `.fasta` `.gfa` | A genome rebuilt from reads | [Week 6]({% link _posts/2027-02-24-lab06-short-read-assembly.md %}) |
| [SAM / BAM](#sam-and-bam-aligned-reads) | `.sam` `.bam` | Where each read lands on a genome | [Week 6]({% link _posts/2027-02-24-lab06-short-read-assembly.md %}) |
| [GFF3](#gff3-feature-coordinates) | `.gff3` `.gff` | Where the genes and other features are | [Week 7]({% link _posts/2027-03-03-lab07-annotation.md %}) |
| [GenBank](#genbank-sequence-and-annotation-together) | `.gbff` `.gbk` `.gb` | Sequence and annotation in one file | [Week 7]({% link _posts/2027-03-03-lab07-annotation.md %}) |
| [VCF](#vcf-variants) | `.vcf` | Positions where genomes differ | Week 9 lectures |

A `.gz` on the end, as in `reads.fastq.gz`, means the file is compressed. Look inside with `zcat file.gz | head`; most tools read `.gz` files directly.

> **One example runs through this page.** It's a made-up 120-base contig, `contig_1`, with one gene on it. You'll see the same bases as FASTA, FASTQ, SAM, GFF3, GenBank and VCF, so you can trace them from file to file.
{: .prompt-info }

## FASTA: sequences

A FASTA file stores sequences and nothing else. Each record has two parts:

1. A **header** line starting with `>`. The first word is the sequence's **ID**; anything after the first space is a description.
2. The **sequence**, on one line or wrapped over many.

```text
>contig_1 made-up example
TTGACATATTCAGCGATAAGGAGGTACATCATGAAAGTTCTGGCTCGTGACATCGGTAAC
CTGTTCGAACAGTGGCCATCTGGTCGTTAACCTTGCAGCGGCTTCGGCCGCTGCATTTTT
```

The line breaks inside the sequence mean nothing. These two lines are one 120-base sequence.

In DNA, `N` means "some base, but we don't know which". Lowercase letters are still bases; they often mark repeats.

### Multi-FASTA

A **multi-FASTA** is a FASTA file with more than one record, one after another. It isn't a separate format, and the extension is the same. Most FASTA files you'll use are multi-FASTAs: a draft genome has one record per contig, and a protein file has one per protein.

```text
>contig_1
TTGACATATTCAGCGATAAGGAGGTACATCATGAAAGTTCTGGCTCGTGACATCGGTAAC
CTGTTCGAACAGTGGCCATCTGGTCGTTAACCTTGCAGCGGCTTCGGCCGCTGCATTTTT
>contig_2
GGCATTACCGTTAGCAAGCTTGCACGTACG
>contig_3
ATGCCGTAATTGCGGCTAACGTTA
```

Count the **sequences** by counting headers, not lines:

```bash
grep -c '>' genome.fasta      # prints 3 for the example above
```

> Always put quotes around `'>'`. Without them the shell reads `>` as "write output to a file", and `grep -c > genome.fasta` **erases your file**.
{: .prompt-danger }

### What the extensions tell you

`.fasta` and `.fa` can hold any kind of sequence. These three are more specific:

| Extension | Holds | In our example |
|---|---|---|
| `.fna` | Nucleotides, usually the whole genome | all of `contig_1`, 120 bases |
| `.ffn` | Nucleotides, one record per gene or feature | `ATGAAAGTTCTG...GGTCGTTAA`, 60 bases |
| `.faa` | Amino acids, one record per protein | `MKVLARDIGNLFEQWPSGR`, 19 amino acids |

The 60-base gene is 20 codons, but the last one (`TAA`) is a stop codon, so the protein has 19 amino acids.

## FASTQ: sequencing reads

A **read** is the sequence of one DNA fragment as reported by the sequencer. FASTQ is FASTA plus a quality score for every base. Each read takes exactly **four lines**:

```text
@read_1
CGTGACATCGGTAACTTGTTCGAACAGTGG
+
IIIIIIIIIIIIIIIIIIIIIIIHHGF?:5
```

1. `@` and the read's name. Real names are longer and record the instrument, the run and the position on the flow cell.
2. The bases
3. A `+` separator
4. The **quality** of each base, one character per base, so lines 2 and 4 are always the same length

### Reading the quality line

Each character stands for a **Phred score**, *Q*, which says how likely that base is to be wrong:

| Character | Q | Chance the base is wrong |
|---|---|---|
| `+` | 10 | 1 in 10 |
| `5` | 20 | 1 in 100 |
| `?` | 30 | 1 in 1,000 |
| `I` | 40 | 1 in 10,000 |

In `read_1`, quality is high (`I`) for most of the read and drops to `5` at the last base. That fall towards the end is typical of Illumina reads.

### Paired-end and long reads

- **Illumina paired-end** reads come as two files, `_R1` and `_R2`, one for each end of the same DNA fragments. Read 1 in one file pairs with read 1 in the other, so **both files must keep the same reads in the same order**.
- **Oxford Nanopore** reads come as one file. The reads are much longer and vary in length.

> Count reads by dividing the number of lines by four: `echo $(( $(zcat reads.fastq.gz | wc -l) / 4 ))`. Don't count `@` signs, because `@` is also a quality character.
{: .prompt-warning }

## Assemblies: contigs and scaffolds

No sequencer reads a whole bacterial chromosome in one go. An **assembler** finds overlaps between reads and merges them into longer pieces. The result, the **assembly**, is your best reconstruction of the genome.

{% include contig-scaffold-diagram.html %}

| Term | What it is | Contains gaps? |
|---|---|---|
| **Contig** | A continuous stretch of sequence built from overlapping reads | No |
| **Scaffold** | Contigs placed in the right order and direction, with the space between them filled by `N`s | Usually |
| **Complete genome** | Every chromosome and plasmid as one unbroken sequence | No |

**Why do contigs end?** Usually because of repeats. If the same sequence, such as an rRNA operon, occurs in several places and is longer than the reads, the assembler can't tell which way to continue. Read pairs or long reads that span the repeat can link the contigs on either side.

**What does a gap look like?** A run of `N`s. This scaffold is two contigs joined across a gap:

```text
>scaffold_1
ATGCCGTAATTGCGGCTAACGTTANNNNNNNNNNNNNNNNNNNNGGCATTACCGTTAGCA
```

The number of `N`s is an estimate of the gap's length. A run of exactly 100 often just means "a gap of unknown size".

> People use *contig* and *scaffold* loosely, and so do programs. QUAST's report says "# contigs" even when you give it scaffolds, and a scaffold can be a single contig with no gaps. When the difference matters, check the file for `N`s.
{: .prompt-info }

### What an assembly file looks like

It's a multi-FASTA with one record per contig or scaffold, usually longest first. The headers depend on the assembler:

| Assembler | Example header |
|---|---|
| SPAdes | `>NODE_1_length_237403_cov_243.207` |
| Unicycler | `>1 length=2487310 depth=1.00x circular=true` |

- **length** is the length in bases.
- **cov** and **depth** say how heavily that piece was covered by reads. SPAdes reports *k-mer* coverage, which is lower than true read coverage. Unicycler reports depth relative to the genome, so `1.00x` is normal and `3.00x` suggests a repeat or a plasmid with about three copies.
- **circular=true** means the two ends join up, as a finished bacterial chromosome or plasmid should.

SPAdes writes both `contigs.fasta` and `scaffolds.fasta`. We use the scaffolds in week 6.

You'll also see a **`.gfa`** file, the *assembly graph*. It holds the pieces **and** how they connect, including the tangles the assembler couldn't resolve. Open it in [Bandage](https://rrwick.github.io/Bandage/) to see it as a picture.

### Is it a good assembly?

| Measure | What it tells you | Better is |
|---|---|---|
| Total length | How much genome you assembled | Close to the expected size |
| Number of contigs | How fragmented it is | Lower |
| **N50** | Contigs this long **or longer** hold at least half the assembly | Higher |
| **L50** | How many contigs it takes to reach that half | Lower |
| **L90** | The same, for 90% of the assembly | Lower |

**Worked example.** Five contigs of 100, 80, 60, 40 and 20 kb add up to 300 kb, so half is 150 kb. Count from the longest: 100 is not enough, but 100 + 80 = 180 is. The contig that got us past half is 80 kb long, so **N50 = 80 kb** and **L50 = 2**. For 90% (270 kb) we need four contigs, so **L90 = 4**.

> A high N50 doesn't prove an assembly is correct. Contigs joined by mistake raise N50 too, and contamination adds length. Always look at several measures together.
{: .prompt-warning }

### How finished is a published genome?

NCBI gives every genome an **assembly level**, from least to most finished:

1. **Contig:** contigs only, nothing joined
2. **Scaffold:** some contigs joined across gaps
3. **Chromosome:** at least one chromosome put together, but gaps may remain
4. **Complete genome:** all chromosomes present, with no gaps

"Draft genome" usually means one of the first two.

## Annotations: what's in the genome

An assembly is just letters. An **annotation** says where the genes are and what they probably do.

### GFF3: feature coordinates

One feature per line, in **nine tab-separated columns**. Lines starting with `#` are comments or settings. (Scroll sideways to see a whole line.)

```text
##gff-version 3
contig_1	Pyrodigal	CDS	31	90	.	+	0	ID=GENE_00001;product=hypothetical protein
```

| # | Column | In our example |
|---|---|---|
| 1 | Sequence ID (must match the FASTA header) | `contig_1` |
| 2 | Source: the program or database | `Pyrodigal`, a gene finder |
| 3 | Feature type | `CDS`, a protein-coding sequence |
| 4 | Start | `31` |
| 5 | End | `90` |
| 6 | Score (`.` means none) | `.` |
| 7 | Strand, `+` or `-` | `+` |
| 8 | Phase: bases to skip to reach the first whole codon (0, 1 or 2) | `0` |
| 9 | Attributes, as `name=value` pairs split by `;` | ID and product |

Start is always the smaller number, even for genes on the `-` strand. Some programs, including Bakta, also add the whole genome sequence to the end of the file, after a `##FASTA` line.

### GenBank: sequence and annotation together

A GenBank file (`.gbff`, `.gbk`) is laid out for people to read. It has the same information as the GFF3 plus the sequence, grouped by contig, and `//` ends each record. This one is shortened:

```text
LOCUS       contig_1                 120 bp    DNA     linear   BCT 01-JAN-2027
FEATURES             Location/Qualifiers
     CDS             31..90
                     /locus_tag="GENE_00001"
                     /product="hypothetical protein"
                     /translation="MKVLARDIGNLFEQWPSGR"
ORIGIN
        1 ttgacatatt cagcgataag gaggtacatc atgaaagttc tggctcgtga catcggtaac
       61 ctgttcgaac agtggccatc tggtcgttaa ccttgcagcg gcttcggccg ctgcattttt
//
```

A gene on the reverse strand is written `complement(31..90)`.

> **Which one do I use?** GFF3 for command-line tools and genome browsers, GenBank for programs that want sequence and genes in one file, `.faa` for protein searches, and the `.tsv` table from Bakta for counting and filtering.
{: .prompt-tip }

## Alignments and variants

### SAM and BAM: aligned reads

*Mapping* finds where each read belongs on a genome. The result is a **SAM** file: header lines starting with `@`, then one line per alignment.

```text
@SQ	SN:contig_1	LN:120
read_1	0	contig_1	46	60	30M	*	0	0	CGTGACATCGGTAACTTGTTCGAACAGTGG	IIIIIIIIIIIIIIIIIIIIIIIHHGF?:5
```

The columns you'll use most:

| # | Column | In our example |
|---|---|---|
| 1 | Read name | `read_1` |
| 2 | Flag: a number that encodes yes/no facts, such as unmapped (4) or reverse strand (16) | `0`: mapped, forward strand |
| 3 | Sequence it mapped to | `contig_1` |
| 4 | Leftmost position | `46` |
| 5 | Mapping quality: confidence that this is the right place | `60`: very confident |
| 6 | CIGAR: how the read lines up | `30M`: 30 bases aligned, no insertions or deletions |
| 10, 11 | The read's bases and qualities, as in the FASTQ | |

In a CIGAR, `M` is aligned (match **or** mismatch), `I` an insertion, `D` a deletion and `S` bases ignored at the end of the read. Decode any flag with [Explain SAM Flags](https://broadinstitute.github.io/picard/explain-flags.html).

**BAM** is the same information, compressed. It isn't text, so `head` and `less` show gibberish. Use samtools:

```bash
samtools view -h mapped.bam | head      # read it as SAM
samtools flagstat mapped.bam            # how many reads mapped?
```

Many tools need the BAM **sorted** by position and **indexed**. The index is a small extra file, `mapped.bam.bai`, that lets a program jump straight to one region. Keep the two files together.

### VCF: variants

A VCF file lists positions where a sample differs from the reference. Lines starting with `##` describe the file, the `#CHROM` line names the columns, and then there's one line per variant.

```text
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	S165
contig_1	61	.	C	T	225	PASS	DP=35	GT	1
```

At position 61 of `contig_1`, the reference has `C` and the sample has `T`. `DP=35` says 35 reads cover the position. `GT` is the genotype: `0` is the reference base and `1` is the alternative. Bacteria have one copy of the chromosome, so there's one number; in humans you'd see two, such as `0/1`.

You can see this variant in `read_1`. The read starts at position 46, so position 61 is its 16th base: a `T`, where `contig_1` has a `C`. A difference in a single base like this is a **SNP**.

## Coverage and depth

You'll need these words from the week 6 assembly lab on. **Depth** is the average number of reads covering each base:

> depth = total bases sequenced ÷ genome size

One million pairs of 150-base reads is 300 million bases. For a 2.5 Mb genome, that's 300 ÷ 2.5 = **120x**.

People often say **coverage** to mean depth. It can also mean **breadth**, the percentage of the genome covered by at least one read. "120x coverage" is depth; "98% coverage" is breadth.

## Common traps

- **IDs that don't match.** If the FASTA says `contig_1` but the GFF3 says `1`, tools fail or quietly find nothing. Compare the IDs first with `grep '>' genome.fasta | head`.
- **Off-by-one positions.** GFF3, GenBank, SAM and VCF count from 1. **BED**, a simple table of regions (`.bed`), counts from 0 and leaves out the end position. Our gene is `31` to `90` in GFF3 but `30` to `90` in BED, so check which one a tool expects.
- **Editing in Word or Excel.** They can add hidden characters, or change gene names and numbers. Use `nano`, or a plain text editor such as VS Code.
- **Windows line endings.** An invisible extra character on every line breaks scripts and IDs. Check with `file genome.fasta`. If it says `CRLF`, run `sed -i 's/\r$//' genome.fasta`.
- **Trusting the extension.** Renaming a file doesn't change what's in it. Look inside with `head`, or `zcat file.gz | head`.

## Look inside any file

```bash
head genome.fasta                      # first 10 lines
less -S annotation.gff3                # scroll without wrapping; q to quit
zcat reads_R1.fastq.gz | head -4       # first read of a compressed FASTQ
seqkit stats *.fasta                   # number of sequences and lengths
samtools view -h mapped.bam | head     # a BAM as text
```

`seqkit` is in your `qc` environment and `samtools` is in your `assembly` environment.

## Read more

The official definitions, for when you need the fine print: [SAM/BAM and VCF](https://samtools.github.io/hts-specs/), [GFF3](https://github.com/The-Sequence-Ontology/Specifications/blob/master/gff3.md), [GFA](https://github.com/GFA-spec/GFA-spec), [GenBank](https://www.ncbi.nlm.nih.gov/genbank/samplerecord/). For assembler output, see [SPAdes](https://github.com/ablab/spades/blob/main/docs/output.md), [Unicycler](https://github.com/rrwick/Unicycler#output-files), [QUAST](https://quast.sourceforge.net/docs/manual.html) and [Bakta](https://github.com/oschwengers/bakta#output). NCBI explains its [assembly levels](https://www.ncbi.nlm.nih.gov/assembly/help/).
