We were provided with sequencing data from 2 water samples, each obtained at a different site. For each of the samples, one run was performed to sequence the metagenome, and one for the metatranscriptome. The data was sequenced on 2x100bp lanes of the Illumina HiSeq2000, resulting in 101bp reads.

For site D1, the metagenome run id is SRR4342129, and the metatranscriptome run id is SRR4342137.
For site D3, the metagenome run id is SRR4342133, and the metatranscriptome run id is SRR4342139.

More data on these runs is available here, with an example of one run given: https://www.ncbi.nlm.nih.gov/sra/?term=SRR4342133

# Pre-Trim QC

To determine the quality, and other statistics, of those reads, I performed a quality control (qc) step first. I used FastQC v0.11.9 for this (https://www.bioinformatics.babraham.ac.uk/projects/fastqc/).

The script for the FastQC run to determine initial read quality can be found [here](https://github.com/slaide/genome_analysis/blob/master/qc_and_trim/qc_pre_trim.sh).

??? results picture or similar

The results showed that the quality of the metagenomic reads required no trimming, it was already in an acceptable range. The metatranscriptomic reads did require trimming, however.

# Trimming

Trimming was performed by trimmomatic v0.36 (http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf).

The script that executed trimmomatic can be found [here](https://github.com/slaide/genome_analysis/blob/master/qc_and_trim/trim_rna.sh).

The reads from both metatranscriptome runs were trimmed using this software.

# Post-Trim QC

QC was performed afterwards, with the same settings as used before, to check if the trimming had the desired effect, which it had.

The script for the FastQC run to determine trimmed read quality can be found [here](https://github.com/slaide/genome_analysis/blob/master/qc_and_trim/qc_post_trim.sh).
??? pictures? dna qc will not be shown again here, since it was not trimmed because the quality was already sufficient

# Questions

## Read QC

* What is the structure of a FASTQ file? \
> basically fasta file combined with read quality data. four lines per segment, and multiple segments. Line 1 of a segment begins with an @ (at) symbol, then contains the name and the sequence, and an optional description. Line 2 contains the nucleotide sequence in upper case letter (ACGT). Line 3 begins with a + (plus) symbol, and then optionally contains the sequence name again, and again an optional description. Line 4 contains the PHRED quality scores of the nucleotides from the same segment, in the same order. This score is ASCII encoded, with vendor-dependent encoding tables (value range of different granularity, mapped to different ascii value range). 
* How is the quality of the data stored in the FASTQ files? How are paired reads
identified?
* How is the quality of your data?
* What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?

## Trimming

- How many reads have been discarded after trimming?
- How can this affect your future analyses and results?
- How is the quality of your data after trimming?
- What do the LEADING, TRAILING and SLIDINGWINDOW options do? \
> from my [Workflow]() section: \
* "`LEADING:6 TRAILING:6` remove all bases with qc below 6, until first base has qc>6 (LEADING: start at beginning/left side of read, TRAILING: start at end/right side of read)
* `SLIDINGWINDOW:4:15` scan from 5' to 3' end, clip when average quality of window of size 15 falls below 4"