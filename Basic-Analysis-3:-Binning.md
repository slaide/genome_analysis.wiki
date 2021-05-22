After the assembly, we now need to seperate the contigs into groups, each of which represent a different species. The metagenome we have used so far contained DNA of multiple organisms, of unknown but likely multiple species. There are multiple factors that can be used to determine which species a contig originated from, e.g. the GC content, or tetranucleotide frequencies.

I used the program metabat to automatically sort the contigs into bins, based on the metrics built into the program. 

# Questions

- Metabat uses information about the contig coverage and tetranucleotide frequency
to classify contigs into bins. What are they? Why are they suitable features to use? \
> Tetranucleotide frequencies is the set of frequencies for all possible nucleotide 4-mers. Contig coverage is an aggregation of the number of reads covering each segment of a contig. Tetranucleotide frequencies can be characteristic for certain clade, and contig coverage will be a similar value for all contigs from the same organism. These metrics combined can be a good way to determine which bin each contig belongs into.
- Check how many contigs you have in your metagenome assembly. And look at
how many contigs are in your bins.
- Do the numbers add up? Is this expected? What does it mean? \
> the numbers dont quite add up, which is possible. From the metabat output: `Number of target contigs: 13327 of large (>= 2500) and 48182 of small ones (>=1000 & <2500).` and `92.73% (67943318 bases) of large (>=2500) and 0.00% (0 bases) of small (<2500) contigs were binned.`. ???what does this mean???