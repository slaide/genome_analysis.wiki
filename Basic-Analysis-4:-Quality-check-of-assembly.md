quality check of assembly page

# Questions

- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
> Nx is a number that represents a length where, if only contigs with a length of at least this value were kept and all others removed, at least x% of the genome sequence would still be left.
- How does your assembly compare with the reference assembly? What can have
caused the differences?
> We have no direct reference to use. The additional material of the paper does not include relevant information for this.
- Why do you think your assembly is better/worse than the public one?
> cannot answer, see above. (if i had to answer, i would assume that our assembly is slightly worse, because we have less data available. only 25% of the metagenome)
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes. Is this expected?
> I am not sure, but i would argue that only 'very few' contigs mapping back to the reference is a bad sign (therefore unexpected). There are multiple reasons why this could be the case, but essentially i would expect contigs from a similar metagenome to map to that metagenome more often than 'very few'.
- Does that mean your assembly is bad? Why?
> See above: not necessarily. There are multiple reasons why this could be the case, so i would not make a blanket statement that this is always bad. I would look at possible reasons for this mismatch in that dataset, and proceed based on my conclusions. I would probably expect some assembly parameters to be at fault first, and try re-running the assembly with more 'sensitive' parameters (e.g. more/lower k values for k-mer pairing).