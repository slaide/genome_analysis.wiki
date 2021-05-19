pre-trim qc
* reads qc using fastqc cli https://www.bioinformatics.babraham.ac.uk/projects/fastqc/ ca. 15m
* output should be different between rna and dna: rna sequencing should result in some very repetetive sequences, while dna should not \
> `$ fastqc seq1_1.fastq.gz seq1_2.fastq.gz seq2_1.fastq.gz seq2_2.fastq.gz -o outdir`
* input all sequences at once. so one run for all dna reads, and one for all rna reads
* `-o outdir` : outdir must alredy exist

trimming
* `$ trimmomatic PE` paired end mode
* `-threads 2`
* `-basein in_1.fastq.gz` paired end mode requires two files (forward and reverse reads), but trimmomatic will automaticall select in_2.fastq.gz based on the naming scheme of the first file (see trimmomatic documentation for more specific information on inferrable names)
* `-baseout out_dir`
* `ILLUMINACLIP:TruSeq3-SE:2:30:10` illumina specific clip settings
* `LEADING:6 TRAILING:6` remove all bases with qc below 6, until first base has qc>6 (LEADING: start at beginning/left side of read, TRAILING: start at end/right side of read)
* `SLIDINGWINDOW:4:15` scan from 5' to 3' end, clip when average quality of window of size 15 falls below 4
* `AVQQUAL:20` remove reads with average quality below 20
* `MINLEN:30` remove reads with len under 30

post-trim qc
* again using fastqc, again ca. 15m
* expect quality in acceptable range for rna (dna was already fine) \
* -> that in fact was the result of the run

metagnome assembly
* using megahit https://github.com/voutcn/megahit ca. 4.5h \
> `megahit -t 2 --kmin-1pass` (settings from student manual to avoid crash due to oom) \
> `--k-min 65 --k-max 105 --k-step 10` (settings from paper "using the following settings: -mink 65 -maxk 105 -step 10") \
> `-1 $SNIC_TMP/in/SRR4342129_1.paired.trimmed.fastq.gz,$SNIC_TMP/in/SRR4342133_1.paired.trimmed.fastq.gz` (use combined data from both samples, from paper "The primary assembly utilized all reads") \
> `-2 $SNIC_TMP/in/SRR4342129_2.paired.trimmed.fastq.gz,$SNIC_TMP/in/SRR4342133_2.paired.trimmed.fastq.gz`

metagenome assembly qc
* using quast http://quast.sourceforge.net/docs/manual.html ca. 2m (metaquast is also available, but that was not finished after 2 hours so i used quast. the scores differ between the programs, and metaquast is more 'specific' to metagenome assemblies, though there is no apparent advantage for this application)
> `quast.py -t 2 -o $SNIC_TMP/out_qc $SNIC_TMP/in/combined.contigs.fa`
* looks good, i think. for a metagenome nx graph it seems to follow expectations according to one reference (https://genomebiology.biomedcentral.com/articles/10.1186/gb-2012-13-12-r122)

binning (assembly contigs from different organisms into separate genomes)
* using metabat https://bitbucket.org/berkeleylab/metabat/wiki/Home ca. 30m
* 26 bins found
* one fa (fasta) file per bin produced, which each contain all contigs of that bin

binning qc
* using checkm https://github.com/Ecogenomics/CheckM/wiki/Quick-Start ca. 2h
> for lineage_wf use 4 cores and flag --reduced_tree (otherwise will oom), also rename files with dots in their names (default naming scheme from metabat)
* per bin, 4 files containing identified genes, lineage-specific marker genes and marker sets, genome statistics and placement in reference genome tree (using marker genes)
* paper cleaned bins using `checkm modify` where outliers were removed, according to: gc content, coding content and tetranucleotide frequency. i could not get that to work (checkm modiy takes a file as input where 'to be removed' contigs are marked, but i dont know in which format, checkm outliers might produce suche a file, but if i tell the outerliers function to just take a fa file, it complains about gene file missing, while saying it is incompatible with the gene option ???, and when provided with the faa files from the checkm qc that do include gene files, the program crashes with some python key error)
* so i have filtered the bins manually: all bins with contamination above or completeness under 10% are removed, so out of 26 bins from metabat, 17 remain

metagenome annotation
* using Prokka https://github.com/tseemann/prokka ca. 1h \
> output gff files contain fasta sequences at the end. to remove: \
> `wc -l file.gff` to count lines \
> `awk -v line='##FASTA' '$0==line{print NR}' file.gff` to find line that begins the fasta section of the file \
> `sed -n 'linewithfastaheader+1,linesinfilep' file.gff | sed /\>/g | wc -l` to count lines containing fasta sequences \
> then make sure that the sum of linewithfastaheader+1+linescontainingfastasequences==linesinfile, which means that the fasta section is the last section of the file, and no important information afterwards is present \
> then `head -linewithfastaheader file.gff > file_nofa.gff` to print the contents of the gff file without the fasta section to a new file
* output per bin: among others, gff file (master file with sequences and annotations, can be viewed in artemis)

phylogenetic placement (organisms novel?)
* use blastn (search for existing similar genomes) https://www.ncbi.nlm.nih.gov/books/NBK279690/
* Phylophlan (reconstruct highly accurate phylogeny) https://github.com/biobakery/phylophlan ca. 6h \
> `phylophlan -i -t prokka_out` \
> `-i` does NOT specify the input! instead, it means that the input will be `i`ntegrated into the tree \
> `-t` perform taxonomic refinement/correction \
> need to load python, biopython, muscle, FastTree and usearch/5.2.32 manually beforehand \
> folder structure must be in a specific format. input for the program is then automaticall `./input/prokka_ou/*.faa` \
> looks like it saves result from each step to be reused if the program is rerun with the same inputs

rna mapping
* map rna to genomic data using BWA http://bio-bwa.sourceforge.net/bwa.shtml ca. 4-6h \
> script file used for paper contains trimmed rna reads in a file call *_combined_trimmed.fastq (one such file per sample, of which we have two, i think). in combination with the script using alignment functions for _single_ ended reads, even though we actually have paired end ones, makes me guess that they pooled the forward and reverse rna reads. with the bins genomes also pooled, it becomes apparent that the mapping process does not require separation of any of the data (aside from separation of dna/rna). \
> ergo the paired end rna reads have been pooled for processing with bwa \
> `cat mapping_output.sam |  awk '{if ($3!="*" && substr($0,0,3)=="SRR"){print $3}}' | wc -l` can be used to count the lines (reads) that were mapped to some part of the (reference) genome

expression analysis
* read counting using HTSeq (python package) (bam alignment files must be sorted by position before, and feature files .gff must not contain nucleotide sequences, remove manually if necessary) https://htseq.readthedocs.io/en/release_0.9.1/count.html#count \
> each line of the output file contains the gene id and the number of rna reads mapped to it. the gene ids are not really useful though, what we want is the name/function of the protein. the prokka (mapping) output contains information about the predicted genes. for all genes, including those with no homologous protein in the uniprot database, an entry called product can be found in the file, which contains the name of the protein encoded by the gene, or 'hypothetical protein' if no similar gene could be found in the database. the gene name and uniprot id are also included for those genes that are similar to ones from uniprot. \
> `for file in $(ls ./*.csv); do gto=$(cat $file | awk -v delim="," 'BEGIN {FS=","} ; {if($2!='0'){print $2}}' | wc -l) ; wholefilelines=$(cat $file | wc -l ); echo "$gto / $wholefilelines = " ; echo "$gto / $wholefilelines" | bc -l ; done` to calculate the fraction of genes with at least one rna fragment mapped to them (python script to visualize this should really be used instead)

visualization tools:
* IGV (reads, genome/genomic annotation e.g. from Prokka annotation step) http://software.broadinstitute.org/software/igv/userguide
* Artemis (view genomic annotation, e.g. from Prokka annotation step) ftp://ftp.sanger.ac.uk/pub/resources/software/artemis/artemis.pdf

maybe useful tools, but probably not
* transcriptome assembly: trinity v2.4.0 https://github.com/trinityrnaseq/trinityrnaseq/wiki/Running-Trinity (mapping should be enough for this paper)
* Artemis Comparison Tool (ACT) for visual pairwise comparison of n dna sequences ftp://ftp.sanger.ac.uk/pub/resources/software/act/v17.0.1/act.pdf