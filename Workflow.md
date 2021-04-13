quality check and trimming of reads
* reads qc using fastqc cli https://www.bioinformatics.babraham.ac.uk/projects/fastqc/ ca. 15m
> $ fastqc seq1 ... seqn -o outdir
> outdir must exist before run
> input all dna sequences at once (rna at once, though in a separate run)
> output should be different: rna sequencing should result in some very repetetive sequences, while dna should not
* then trimming using trimmomatic http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf (no time mentioned in appendix II so probably not needed? 1-60 min per file for the other projects)
* trimmed reads qc using fastqc again ca. 15m

metagnome assembly
* using megahit --kmin-1pass https://github.com/voutcn/megahit ca. 6h

metagenome assembly qc
* using quast http://quast.sourceforge.net/docs/manual.html ca. 45m
* using mapping with BWA (also used for other purposes, need to look into this further) ca. 4-6h

binning (assembly contigs from different organisms into separate genomes)
* using metabat https://bitbucket.org/berkeleylab/metabat/wiki/Home ca. 30m

binning qc
* using checkm https://github.com/Ecogenomics/CheckM/wiki/Quick-Start ca. 2h
* > for lineage_wf use 4 cores and flag --reduced_tree (otherwise will oom), also rename files with dots in their names (default naming scheme from metabat)

metagenome annotation
* using Prokka https://github.com/tseemann/prokka ca. 1h

phylogenetic placement (organisms novel?)
* use blastn (search for existing similar genomes) https://www.ncbi.nlm.nih.gov/books/NBK279690/
* Phylophlan (reconstruct highly accurate phylogeny) contrary to student manual, this is installed on uppmax (v0.99?) https://github.com/biobakery/phylophlan ca. 6h

expression analysis
* transcriptome assembly using trinity v2.4.0 https://github.com/trinityrnaseq/trinityrnaseq/wiki/Running-Trinity (might also be omitted since mapping can suffice, would be better to do both though, just to be sure) (also no time mentioned for project 4, so mapping might be enough?)
* map rna to genomic data using BWA http://bio-bwa.sourceforge.net/bwa.shtml ca. 4-6h
* read counting using HTSeq (python package) (bam alignment files must be sorted by position before, and feature files .gff must not contain nucleotide sequences, remove manually if necessary) https://htseq.readthedocs.io/en/release_0.9.1/count.html#count (again, no time mentioned for project 4, so maybe not required?)
* (differential expression between bins using R package DESeq2 (in Bioconductor package), cannot be done for metagenomic project?)

visualization of many different things, if wanted:
* IGV (reads, genome/genomic annotation e.g. from Prokka annotation step) http://software.broadinstitute.org/software/igv/userguide
* Artemis (view genomic annotation, e.g. from Prokka annotation step) ftp://ftp.sanger.ac.uk/pub/resources/software/artemis/artemis.pdf
* Artemis Comparison Tool (ACT) for pairwise comparison of n dna sequences ftp://ftp.sanger.ac.uk/pub/resources/software/act/v17.0.1/act.pdf