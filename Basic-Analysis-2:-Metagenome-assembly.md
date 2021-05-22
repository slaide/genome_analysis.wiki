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
* What is the difference between a ‘contig’ and a ‘unitig’? \
> A unitig is a group of reads that can be aligned in a way where they overlap each other (partially), with no gaps in the resulting sequence, and no mismatches. A contig contains multiple unitigs, also aligned in a way where there is no gap in the resulting sequence, though this resulting sequence may be the consensus of the unitigs (mismatches solved by using the most common base in that position).
* What is the difference between a ‘contig’ and a ‘scaffold’? \
> A scaffold is a group of contigs, ordered in a known way. This order represents a sequence of known length, where contigs may overlap (mismatches solved e.g. using consensus), and the sequence may include gaps of known length (either proof or estimation of gap size is valid).
* What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer? \
> k-mers are sequences of length k. They are used for assembly because there is a fixed number of possible k-mers for each k, which makes hashing these values very efficient, which can be used for fast assembly, where identical k-mers can be extended until certain criteria are met. \
> There is no k value that is guaranteed to produce good results, so I used the same values the paper, which we are supposed to replicate, use as well. (k=65,75,85,95,105) \
> A smaller k can lead to better results because a larger number of overlapping regions can be found. The biggest downside is related to its advantage: More matches means more sequence matches to be extended etc., which can lead to massive increases in required cpu hours. \
> The dis-/advantages of big k values are the inverse of the points mentioned for small k values: smaller overlapping regions will be missed, which also means that less cpu hours are required.
* Some assemblers can include a read-correction step before doing the assembly.
What is this step doing? \
> ????
* How different do different assemblers perform for the same data? \
> ???? The result depends on the algorithm implemented in the assembler, so there is no general answer. For similar settings the assemblers should produce similar results, but there is no general proof to verify this assumption, and it is also heavily dependent on the assembler.
* Can you see any other letter appart from AGTC in your assembly? If so, what are
those? \
> I cannot see any other letters (outside of the sequence names). See [this script](https://github.com/slaide/genome_analysis/blob/master/assembly_and_qc/check_nucleotide_letters.py) that was used to answer this question.