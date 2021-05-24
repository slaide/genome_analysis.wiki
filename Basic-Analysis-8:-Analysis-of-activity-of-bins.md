To determine the metabolism of the organisms in each bin, we have estimated functional annotations for each bin. For parts of the genome, we have identified potential genes, and predicted related products/proteins. These alone do not suffice to estimate the metabolism, we need the expression levels of each gene as well. 

Not all genes are expressed, expression levels vary during the cell cycle, and a higher expression level might not necessarily represent higher activity. These issues are not solved in this step though, but their solution includes determining the expression levels first and reasoning in further sections of this wiki. 

We determined the expression levels using bwa 0.7.17 to map the mRNA reads to the genome in each bin, and htseq 0.12.4 to determine the number of reads mapping to the same feature in a genome. The relevant code can be found [here(bwa)](https://github.com/slaide/genome_analysis/blob/master/rna_mapping/map_rna.sh) and [here (htseq)](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/analyze_expression.sh).

While htseq did create an output that contained the number of reads mapping to each gene, the output file is not very clear on the details of each gene. Each line in the file contains the gene ID, as seen in the gff file mentioned in the last step. This ID is unique per file, but does not contain useful information about the gene it refers to. The relevant information can be found in the gff file, where each ID is mentioned in exactly one line, that also contains more information on that gene. [This script](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/expressions_stats.py) contains code to cross-reference the data, and includes further analysis steps based on the combined data.

# Questions


## Mapping Questions

- What percentage of your reads map back to your contigs? Why do you think that is?
> I did not perform this mapping step.
- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?
> Mismatches in the sequences can be an issue, mainly with contigs based on consensus sequences. The intron/exon structure in eukaryots is one as well, which I have explained in [section 7](https://github.com/slaide/genome_analysis/wiki/Basic-Analysis-7:-Functional-annotation) (Introns/Exons do not exist in prokaryots). I therefore expect a noticable difference between prokaryotic and eukaryotic projects.
- What percentage of reads map to genes?
> There are 1557254 mRNA alignment pairs that could be aligned to genes. The actual number of aligned reads is different for each bin, though the fraction is very low for all bins: 0.038%-2.4%.
- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
> This number is again different for all bins, and can be inferred from the results related to the prior question. What that means is hard to say, though mainly prior steps will probably need to be re-run with some changes. In the paper, they omitted a bin from further analysis after it showed only 4588 transcriptomic reads mapping to the genome, with all other bins reaching over 100k reads mapped, though they have also not given any explanations on why this might have been the case. I am not sure what relation to the mapped data is referred to here. In bacteria I would have expected this fraction to be higher, though experience would probably be the best reference here which I simply do not have access to, to find a sophisticated explanation.
- What do you interpret from your read coverage differences across the genome?
> I did not look at read coverage across differences across the genome of each bin.
- Do you see big differences between replicates?
> We do not have any replicates to answer this question.

## Post-Mapping Analysis (SAMTools)

- What is the structure of a SAM file, and how does it relate to a BAM file?
> A SAM file is essentially a tab-seperated file (tsv) containing sequences and information about their alignment to a reference. It contains an optional header section, and an alignment section. It can contain many different things, that are exhaustively explained in its [specification](https://samtools.github.io/hts-specs/SAMv1.pdf). Most importantly though, the alignment section contains multiple lines, each one containing a seperate sequence with the position in the reference it was aligned to.
> BAM files contain the same information as SAM files, but in a binary representation (the specification is also contained in the SAM specification mentioned above). SAM files are human-readable, where all data is represented in text format, which uses a lot more resources than a binary representation, but can very easily be viewed by a human, e.g. with any text editor. BAM files take up a lot less space, and are easier for a program to extract the information from, and will therefore be a lot lighter on resources when being read from/written to/stored.
- What is the structure of vcf and bcf files?
> VCF (Variant Call Format) contains variant data for some sequence, e.g. SNPs. The file includes multiple lines, each containing information about one variation, and also lines with meta-information about the files' contents. \
> BCV  (Binary variant Call Format) is to VCF essentially what BAM is to SAM: A binary representation of information that can also be contained in a VCF file, which makes it more efficient to store and use for computations, though unreadable to humans without prior conversion to VCF or similar.
- How many SNPs and INDELs do you get?
> I did not perform any operations that produced any data to answer this question.
- How is the quality of those variants?
> I did not perform any operations that produced any data to answer this question.
- What is the difference between the variant quality, the mapping quality and the
fastq quality?
> I did not perform any operations that produced any data to answer this question.
- How are these variants distributed along the genome?
> I did not perform any operations that produced any data to answer this question.

## Read Counting Questions (HTSeq)

- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?
> The distribution of counts per gene can be seen in the graphic below:
![](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/all_genes_expression_level.png)
> The graphic below contains the same data, without genes that are not expressed, and those with unique expression levels (essentially those with very high expression levels) to improve readability.
![](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/genes_with_relevant_expression_levels.png)
> Most genes are not expressed at all, or only very little. I would argue that a count of at least 1 means that a gene is expressed, though in practice this might not be noticable. (A single protein per cell is very unlikely to have any effect on the cell)
- In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data only
from the read counts?
> We only have a single set of data available (the whole metagenome/-transcriptome), where we approximate data at basically every step, which probably makes it hard to prove a hypothesis, because the cumulative margin of error is so big. \
> We can still infer useful data from the data, where noise is rather unlikely to be the only source: Some genes have an expression level far above that of other genes, which makes it unlikely that these genes actually have a far lower expression level in reality (or at least relative to the other genes). This also depends on the gene being hypothetical or already characterized though. For our goals here, highly expressed genes are likely to be related to the metabolism, which is exactly what we want to infer about the organism present in the samples. With sufficient information about the proteins they encode, we might be able to infer some parts of the metabolism that are relevant to us.