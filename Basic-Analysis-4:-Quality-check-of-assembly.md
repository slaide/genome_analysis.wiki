Assembling the reads into contigs is a very important step towards metagenome annotation, and therefore requires a quality check to ensure that the assembly quality fits certain criteria. This step is even more important since we do not have a reference genome that can assist the assembly.

The quality check is performed with quast, using [this script file](https://github.com/slaide/genome_analysis/blob/master/assembly_and_qc/combine_data_assemby_and_qc.sh) (the file also contains the code that performs the assembly).

While we do not have a reference genome to assist this assembly, we are using a subset of the data used in [Thrash et. al. 2017](https://doi.org/10.1128/mBio.01017-17), which mentiones some metrics from their assembly. While we cannot be certain that their numbers are 'good', we can assume that our results should be somewhat similar to theirs. This of course is not something that you can usually do with other projects, but since we have the option here, I am going to use it.

Our total genome length is 231Mbp, while theirs is 217Mbo, which is close enough, given our subset of 25% of their DNA reads, and the use of a different assembler. Our longest contig has a length of 266kbp, while theirs is 495kbp, which I assume is close enough to not be an indicator for systemic issues. For more details on our results, see [the quast report](https://github.com/slaide/genome_analysis/blob/master/assembly_and_qc/dna_qc_combined/out_qc/report.html) (which needs to be viewed in a local copy of the repository, since the html file is not self contained).

The GC content is rather evenly distributed around 50% (see the report above), which is also fine.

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