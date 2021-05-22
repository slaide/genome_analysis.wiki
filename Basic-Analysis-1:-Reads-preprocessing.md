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
> basically fasta file combined with read quality data. four lines per segment, and multiple segments. Line 1 of a segment begins with an @ (at) symbol, then contains the name of the sequence, and an optional description. Line 2 contains the nucleotide sequence in upper case letter (ACGT). Line 3 begins with a + (plus) symbol, and then optionally contains the sequence name again, and again an optional description. Line 4 contains the PHRED quality scores of the nucleotides from the same segment, in the same order. This score is ASCII encoded, with vendor-dependent encoding tables (value range of different granularity, mapped to different ascii value range). 
* How is the quality of the data stored in the FASTQ files? How are paired reads
identified? \
> Quality: see above (PHRED score in line 4 of each segment). For paired end reads the sequence name contains an identifier that represents this read being a forward/reverse read, represented by the number 1 or 2. The position varies by vendor, e.g. Illumina reads contain this number at the end of the sequence name, before the optional description, like this: `@SRR001666.1`.
* How is the quality of your data? \
> The quality of the metagenomic reads is great see [this folder](https://github.com/slaide/genome_analysis/tree/master/qc_and_trim/dna_qc_fastqc_out), contrary to the quality of the metatranscrimtomic reads, see [this folder](https://github.com/slaide/genome_analysis/tree/master/qc_and_trim/rna_qc_fastqc_out). Both folders contain one html file per sample and read direction. There is no noticable difference between the files, so the quality description is given per folder, not per file. \
> The sequence quality of the metagenome reads is good across all available data. The GC content is fine as well, contrary to the icon shown in the html files, and the sequence length as well. \
> The metatranscriptome reads require some processing before further they will be used for further steps, because: the read quality is too low at the end of the sequences. I also expected some duplications of RNA sequences, since the transcriptome can contain multiple copies of the same RNA for higher expression levels of genes, though the most highly duplicated sequence is an Illumina adapter, which should not be the case.
* What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses? \
> The lower quality of the reads can stem from multiple sources. The issue there is that a lower quality position has a higher likelihood of being identified as the wrong nucleotide, which can lead to many further issues down the pipeline (e.g. the also shown warning about per sequence base content, which is unreliable given the low quality positions). The adapter sequence content is a systemic problem with next generation sequencing, and one the major reasons trimming will be applied. These sequences are not part of the DNA that was actually contained in the organisms that were sequenced, and therefore need to be removed.

## Trimming

- How many reads have been discarded after trimming? \
> Only the metatranscriptome data will be trimmed, so: before trimming, there were (1304686+1213040)*2 reads. \
> After trimming, there are (846970+710284)*2 left, so in total 1920944 reads (38%) have been discarded.
- How can this affect your future analyses and results? \
> This will not have a huge effect, but less reads (assuming quality is ignored as a factor) means less statistical power, and generally less data to base further assumptions on.
- How is the quality of your data after trimming? \
> The metatranscriptomic reads now fulfill our requirements, see [this folder](https://github.com/slaide/genome_analysis/tree/master/qc_and_trim/trimmed_rna_fastqc_out). Per tile sequence quality is flagged as an issue in 1 of the 2 samples, but with all other metrics being very good nonetheless, this is not actually an issue here.
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?
> from my [Workflow](https://github.com/slaide/genome_analysis/wiki/Workflow) section on trimming: \
> "`LEADING:6 TRAILING:6` remove all bases with qc below 6, until first base has qc>6 (LEADING: start at beginning/left side of read, TRAILING: start at end/right side of read) \
> `SLIDINGWINDOW:4:15` scan from 5' to 3' end, clip when average quality of window of size 15 falls below 4"