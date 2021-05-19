The next towards determining the metabolic function of the organisms contained in these samples is to assemble the reads into contigs.

The metagenomic reads will be assembled only. We do not need to assemble the metatranscriptome, since we only need the RNA reads to determine the expression level of the genes found in each organism, which can be done with reads/does not require contigs.

The assembly was performed with megahit v1.2.9 (https://github.com/voutcn/megahit).

I used the settings listed below:
* `megahit -t 2 --kmin-1pass` kmin-1pass was used to prevent out of memory errors
* `--k-min 65 --k-max 105 --k-step 10` the paper this workflow is based on used these settings
* `-1 $SNIC_TMP/in/SRR4342129_1.paired.trimmed.fastq.gz,$SNIC_TMP/in/SRR4342133_1.paired.trimmed.fastq.gz` again, the paper this workflow is based on combined the metagnome from both (all) samples. The goal was to determine the metabolic role of organisms in dead zones of the golf of mexico, with no differentiation between the sites after the sample retrieval.
* `-2 $SNIC_TMP/in/SRR4342129_2.paired.trimmed.fastq.gz,$SNIC_TMP/in/SRR4342133_2.paired.trimmed.fastq.gz`

# Questions

* What information can you get from the plots and reports given by the assembler (if
you get any)?
* What intermediate steps generate informative output about the assembly?
* How many contigs do you expect? How many do you obtain?
* What is the difference between a ‘contig’ and a ‘unitig’?
* What is the difference between a ‘contig’ and a ‘scaffold’?
* What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?
* Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
* How different do different assemblers perform for the same data?
* Can you see any other letter appart from AGTC in your assembly? If so, what are
those?