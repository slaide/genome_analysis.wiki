We were provided with sequencing data from 2 water samples, each obtained at a different site. For each of the samples, one run was performed to sequence the metagenome, and one for the metatranscriptome. The data was sequenced on 2x100bp lanes of the Illumina HiSeq2000, resulting in 101bp reads.

For site D1, the metagenome run id is SRR4342129, and the metatranscriptome run id is SRR4342137.
For site D3, the metagenome run id is SRR4342133, and the metatranscriptome run id is SRR4342139.

More data on these runs is available here, with an example of one run given: https://www.ncbi.nlm.nih.gov/sra/?term=SRR4342133

To determine the quality, and other statistics, of those reads, I performed a quality control (qc) step first. I used FastQC v0.11.9 for this (https://www.bioinformatics.babraham.ac.uk/projects/fastqc/).

??? script? outdir must already exist and be empty when fastqc starts
??? results picture or similar

The results showed that the quality of the metagenomic reads required no trimming, it was already in an acceptable range. The metatranscriptomic reads did require trimming, however.

Trimming was performed by trimmomatic v0.36 (http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf).

The trimmomatic settings used are shown below:
* `$ trimmomatic PE` paired end mode
* `-threads 2`
* `-basein in_1.fastq.gz` paired end mode requires two files (forward and reverse reads), but trimmomatic will automaticall select in_2.fastq.gz based on the naming scheme of the first file (see trimmomatic documentation for more specific information on inferrable names)
* `-baseout out_dir`
* `ILLUMINACLIP:TruSeq3-SE:2:30:10` illumina specific clip settings
* `LEADING:6 TRAILING:6` remove all bases with qc below 6, until first base has qc>6
* `SLIDINGWINDOW:4:15` scan from 5' to 3' end, clip when average quality of window of size 15 falls below 4
* `AVQQUAL:20` remove reads with average quality below 20
* `MINLEN:30` remove reads with len under 30

The reads from both metatranscriptome runs were trimmed using this software.

QC was performed afterwards, with the same settings as used before, to check if the trimming had the desired effect, which it had.

??? pictures? dna qc will not be shown again here, since it was not trimmed because the quality was already sufficient