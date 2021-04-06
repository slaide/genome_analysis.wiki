quality check and trimming of reads
* reads qc using fastqc cli https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
* then trimming using trimmomatic http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf
* trimmed reads qc using fastqc again

metagnome assembly
* using megahit --kmin-1pass https://github.com/voutcn/megahit

metagenome assembly qc
* using quast http://quast.sourceforge.net/docs/manual.html
* using mapping with BWA (also used for other purposes, need to look into this further)

binning (assembly contigs from different organisms into separate genomes)
* using metabat https://bitbucket.org/berkeleylab/metabat/wiki/Home

binning qc
* using checkm https://github.com/Ecogenomics/CheckM/wiki/Quick-Start
* > for lineage_wf use 4 cores and flag --reduced_tree (otherwise will oom), also rename files with dots in their names (default naming scheme from metabat)

metagenome annotation
* using Prokka https://github.com/tseemann/prokka

phylogenetic placement (organisms novel?)
* use blastn (search for existing similar genomes)
* Phylophlan (reconstruct highly accurate phylogeny) contrary to student manual, this is installed on uppmax (v0.99?) https://github.com/biobakery/phylophlan

expression analysis
* transcriptome assembly using trinity v2.4.0 https://github.com/trinityrnaseq/trinityrnaseq/wiki/Running-Trinity (might also be omitted since mapping can suffice, would be better to do both though, just to be sure)
* map rna to genomic data using BWA http://bio-bwa.sourceforge.net/bwa.shtml
* read counting using HTSeq (python package) (bam alignment files must be sorted by position before, and feature files .gff must not contain nucleotide sequences, remove manually if necessary) https://htseq.readthedocs.io/en/release_0.9.1/count.html#count
* (differential expression between bins using R package DESeq2 (in Bioconductor package), cannot be done for metagenomic project?)

visualization of many different things, if wanted:
* IGV (reads, genome/genomic annotation e.g. from Prokka annotation step) http://software.broadinstitute.org/software/igv/userguide
* Artemis (view genomic annotation, e.g. from Prokka annotation step) ftp://ftp.sanger.ac.uk/pub/resources/software/artemis/artemis.pdf
* Artemis Comparison Tool (ACT) for pairwise comparison of n dna sequences ftp://ftp.sanger.ac.uk/pub/resources/software/act/v17.0.1/act.pdf