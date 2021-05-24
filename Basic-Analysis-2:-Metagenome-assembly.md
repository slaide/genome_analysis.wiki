The next towards determining the metabolic function of the organisms contained in these samples is to assemble the reads into contigs.

The metagenomic reads will be assembled only. We do not need to assemble the metatranscriptome, since we only need the RNA reads to determine the expression level of the genes found in each organism, which can be done with reads/does not require contigs.

The assembly was performed with megahit v1.2.9 (https://github.com/voutcn/megahit).

The script that contains the relevant code can be found [here](https://github.com/slaide/genome_analysis/blob/master/assembly_and_qc/combine_data_assemby_and_qc.sh) (this script also contains the code to perform assembly qc. See the next wiki section for further information).

# Questions

* What information can you get from the plots and reports given by the assembler (if
you get any)?
> The program produced output showing the intermediate steps (e.g. de Bruijn graph construction, step-wise tip removal) that have lead to the construction of the final assembly, which is not relevant here though.
* What intermediate steps generate informative output about the assembly?
> The only relevant output from an 'intermediate' step was this: `346472 contigs, total 291644318 bp, min 200 bp, max 266140 bp, avg 841 bp, N50 980 bp`, which was the last output from the program before it terminated.
* How many contigs do you expect? How many do you obtain?
> I did not have any expectations regarding the number of contigs, since we do not yet know which organisms to expect in our metagenome. There is a formula ([Lander and Waterman 1988](https://pubmed.ncbi.nlm.nih.gov/3294162/)) that can be used to estimate the number of contigs of an assembly (that should be expected), though given our missing knowledge about the metagenome, we cannot calculate a value using that formula. As seen above, the assembly produced `346472 contigs`.
* What is the difference between a ‘contig’ and a ‘unitig’?
> A unitig is a group of reads that can be aligned in a way where they overlap each other (partially), with no gaps in the resulting sequence, and no mismatches. A contig contains multiple unitigs, also aligned in a way where there is no gap in the resulting sequence, though this resulting sequence may be the consensus of the unitigs (mismatches solved by using the most common base in that position).
* What is the difference between a ‘contig’ and a ‘scaffold’?
> A scaffold is a group of contigs, ordered in a known way. This order represents a sequence of known length, where contigs may overlap (mismatches solved e.g. using consensus), and the sequence may include gaps of known length (either proof or estimation of gap size is valid).
* What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer? \
> k-mers are sequences of length k. They are used for assembly because there is a fixed number of possible k-mers for each k, which makes hashing these values very efficient, which can be used for fast assembly, where identical k-mers can be extended until certain criteria are met. \
> There is no k value that is guaranteed to produce good results, so I used the same values the paper, which we are supposed to replicate, use as well. (k=65,75,85,95,105) \
> A smaller k can lead to better results because a larger number of overlapping regions can be found. The biggest downside is related to its advantage: More matches means more sequence matches to be extended etc., which can lead to massive increases in required cpu hours. \
> The dis-/advantages of big k values are the inverse of the points mentioned for small k values: smaller overlapping regions will be missed, which also means that less cpu hours are required.
* Some assemblers can include a read-correction step before doing the assembly. What is this step doing?
> Generally, it replaces some nucleotides within the reads with other ones, depending on some assumptions. The more specific mechanisms depend highly on the algorithm that is used, of which there are many, with drastic differences. One example would be the replacement of nucleotides based on expected k-mer frequencies.
* How different do different assemblers perform for the same data?
> The result depends on the algorithm implemented in the assembler, so there is no general answer. For similar settings the assemblers should produce similar results, but this is impossible to verify.
* Can you see any other letter appart from AGTC in your assembly? If so, what are those?
> I cannot see any other letters. See [this script](https://github.com/slaide/genome_analysis/blob/master/assembly_and_qc/check_nucleotide_letters.py) that was used to answer this question. (There could have been some letters N in the assembly, which are nucleotides that could not be unambiguously identified)