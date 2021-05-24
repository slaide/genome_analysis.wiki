To determine the metabolism of the organisms in each bin, we have estimated functional annotations for each bin. For parts of the genome, we have identified potential genes, and predicted related products/proteins. These alone do not suffice to estimate the metabolism, we need the expression levels of each gene as well. 

Not all genes are expressed, expression levels vary during the cell cycle, and a higher expression level might not necessarily represent higher activity. These issues are not solved in this step though, but their solution includes determining the expression levels first and reasoning in further sections of this wiki. 

We determined the expression levels using bwa 0.7.17 to map the mRNA reads to the genome in each bin, and htseq 0.12.4 to determine the number of reads mapping to the same feature in a genome. The relevant code can be found [here(bwa)](https://github.com/slaide/genome_analysis/blob/master/rna_mapping/map_rna.sh) and [here (htseq)](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/analyze_expression.sh).

While htseq did create an output that contained the number of reads mapping to each gene, the output file is not very clear on the details of each gene. Each line in the file contains the gene ID, as seen in the gff file mentioned in the last step. This ID is unique per file, but does not contain useful information about the gene it refers to. The relevant information can be found in the gff file, where each ID is mentioned in exactly one line, that also contains more information on that gene. [This script](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/expressions_stats.py) contains code to cross-reference the data, and includes further analysis steps based on the combined data.

Below is a table containing the expression levels of the 5 most highly expressed genes in each bin, including the RPKM value for of these genes (excluding genes encoding hypothetical proteins):

|Bin number|Expression level (reads mapped)|RPKM|Gene product name|
|-----|------|-----|------|
| 2 | 36 |    79158.46 | Elongation factor Tu |
| 2 | 5 |    10278.25 | V-type ATP synthase beta chain |
| 2 | 4 |     4979.68 | Lactate utilization protein A |
| 2 | 3 |     8943.05 | Proline dehydrogenase 1 |
| 2 | 3 |     3653.12 | Membrane protein YdfJ |
| 3 | 94 |     6761.93 | Isocitrate dehydrogenase [NADP] |
| 3 | 71 |     6714.58 | NAD(P)H-quinone oxidoreductase subunit 2%2C chloroplastic |
| 3 | 50 |    15313.73 | Putative peroxiredoxin bcp |
| 3 | 44 |    21862.13 | Glutaredoxin 4 |
| 3 | 40 |     1894.22 | Ubiquinone biosynthesis O-methyltransferase%2C mitochondrial |
| 4 | 85 |    69434.29 | Elongation factor Tu |
| 4 | 35 |    16520.54 | Elongation factor G |
| 4 | 33 |    57716.52 | C-phycoerythrin class 1 subunit beta |
| 4 | 33 |    22841.88 | Ribulose bisphosphate carboxylase large chain 2 |
| 4 | 24 |    73457.39 | 30S ribosomal protein S10 |
| 5 | 57 |    95848.74 | Elongation factor Tu |
| 5 | 23 |    21965.64 | Elongation factor G |
| 5 | 21 |    25605.48 | 60 kDa chaperonin 1 |
| 5 | 10 |    18245.05 | Inositol-3-phosphate synthase |
| 5 | 9 |    17629.12 | acetoacetate decarboxylase |
| 7 | 157 |    37171.66 | DNA repair protein RadA |
| 7 | 58 |     9751.02 | Chaperone protein DnaK |
| 7 | 44 |     5878.34 | Lon protease 2 |
| 7 | 42 |     4872.89 | Vitamin B12 transporter BtuB |
| 7 | 33 |     5453.47 | Acetyl-coenzyme A synthetase |
| 9 | 242 |   169299.67 | Small heat shock protein IbpA |
| 9 | 201 |    43841.00 | cytosol aminopeptidase |
| 9 | 82 |    13755.83 | Chaperone protein DnaK |
| 9 | 72 |    80381.63 | 10 kDa chaperonin 1 |
| 9 | 58 |    11249.27 | 60 kDa chaperonin |
| 10 | 22 |    19997.73 | 60 kDa chaperonin 1 |
| 10 | 17 |    20943.10 | Elongation factor Tu |
| 10 | 9 |     3537.51 | DNA-directed RNA polymerase subunit beta |
| 10 | 8 |     6890.29 | 60 kDa chaperonin 1 |
| 10 | 7 |     2194.34 | Ferredoxin-dependent glutamate synthase 1 |
| 13 | 165 |    23025.08 | Chaperone protein DnaK |
| 13 | 98 |   134851.75 | 50S ribosomal protein L35 |
| 13 | 95 |    10479.50 | Lon protease 2 |
| 13 | 77 |     4819.52 | DNA-directed RNA polymerase subunit beta' |
| 13 | 63 |    10292.50 | 60 kDa chaperonin |
| 14 | 40 |    26256.01 | Elongation factor Tu |
| 14 | 33 |    12364.51 | Elongation factor G |
| 14 | 22 |     9297.29 | 3-methylmercaptopropionyl-CoA dehydrogenase |
| 14 | 21 |    10045.69 | 60 kDa chaperonin 2 |
| 14 | 19 |     6554.46 | Bifunctional (p)ppGpp synthase/hydrolase RelA |
| 15 | 25 |    44303.54 | Glutamate-1-semialdehyde 2%2C1-aminomutase |
| 15 | 15 |    16499.73 | Tol-Pal system protein TolB |
| 15 | 15 |    25678.12 | Type II secretion system protein E |
| 15 | 11 |    41088.01 | 50S ribosomal protein L5 |
| 15 | 10 |    13483.19 | RNA polymerase sigma factor SigA |
| 16 | 202 |    51082.60 | Polyribonucleotide nucleotidyltransferase |
| 16 | 36 |    18466.46 | Multidrug resistance protein MdtA |
| 16 | 28 |     6576.54 | Alanine--tRNA ligase |
| 16 | 13 |     7713.21 | GDP-mannose 4%2C6-dehydratase |
| 16 | 12 |     1726.13 | DNA-directed RNA polymerase subunit beta' |
| 17 | 630 |   107533.03 | 1%2C5-anhydro-D-fructose reductase |
| 17 | 353 |   165026.14 | Spore protein SP21 |
| 17 | 212 |    26883.02 | Glutamine synthetase |
| 17 | 83 |    21569.28 | Modulator of FtsH protease YccA |
| 17 | 76 |    11349.36 | Elongation factor Tu |
| 18 | 105 |    44172.86 | A-type flagellin |
| 18 | 85 |    25573.22 | 60 kDa chaperonin |
| 18 | 61 |    27868.06 | Alpha-keto acid-binding periplasmic protein TakP |
| 18 | 39 |    13682.26 | 3-hydroxylaminophenol mutase |
| 18 | 21 |     6736.29 | ATP synthase subunit alpha |
| 20 | 36 |    38683.72 | Elongation factor Tu |
| 20 | 19 |    14712.74 | 60 kDa chaperonin 1 |
| 20 | 11 |     3589.36 | DNA-directed RNA polymerase subunit beta' |
| 20 | 11 |     3885.32 | DNA-directed RNA polymerase subunit beta |
| 20 | 9 |    22104.98 | Translation initiation factor IF-3 |
| 21 | 89 |    10833.21 | Phenylalanine--tRNA ligase beta subunit |
| 21 | 46 |    29792.13 | Endoribonuclease YbeY |
| 21 | 33 |     3816.84 | ATP-dependent Clp protease ATP-binding subunit ClpC1 |
| 21 | 29 |     2126.62 | DNA-directed RNA polymerase subunit beta' |
| 21 | 24 |     5918.92 | Elongation factor Tu |
| 22 | 68 |    84985.02 | 60 kDa chaperonin |
| 22 | 14 |    13955.06 | Dipeptidyl-peptidase 5 |
| 22 | 10 |    15638.90 | Adenosylhomocysteinase |
| 22 | 9 |    13314.48 | Glycosyl hydrolase family 109 protein 1 |
| 22 | 8 |     7683.40 | Putative K(+)-stimulated pyrophosphate-energized sodium pump |
| 24 | 138 |    15854.36 | Chaperone protein DnaK |
| 24 | 121 |    20564.81 | Elongation factor Tu |
| 24 | 55 |     3253.67 | DNA-directed RNA polymerase subunit beta |
| 24 | 50 |     3519.29 | DNA-directed RNA polymerase subunit beta' |
| 24 | 34 |     6543.57 | 3-ketoacyl-CoA thiolase |

Note: The RPKM value is probably a better value to represent the expression level of the genes than just the number of mapped mRNA reads, which means that the list above does not necessarily actually contain the 5 most highly expressed genes per bin, rather the genes with the 5 highest values of mapped mRNA reads, though that is up to your definition of 'expression level of a gene'.

# Questions


## Mapping Questions

- What percentage of your reads map back to your contigs? Why do you think that is?
> I did not perform this mapping step.
- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?
> Mismatches in the sequences can be an issue, mainly with contigs based on consensus sequences. The intron/exon structure in eukaryots is one as well, which I have explained in [section 7](https://github.com/slaide/genome_analysis/wiki/Basic-Analysis-7:-Functional-annotation) (Introns/Exons do not exist in prokaryots). I therefore expect a noticable difference between prokaryotic and eukaryotic projects.
- What percentage of reads map to genes?
> There are 1557254 mRNA alignment pairs that could be aligned to genes. The actual number of aligned reads is different for each bin, though the fraction is very low for all bins: 0.038%-2.4% (598-37940).
- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
> This number is again different for all bins, and can be inferred from the results related to the prior question. What that means is hard to say, though mainly prior steps will probably need to be re-run with some changes. In the paper, they omitted a bin from further analysis after it showed only 4588 transcriptomic reads mapping to the genome, with all other bins reaching over 100k reads mapped, though they have also not given any explanations on why this might have been the case. This might be another sign that the binning did not work great as well. I am not sure what relation to the mapped data is referred to here. In bacteria I would have expected this fraction to be higher, though experience would probably be the best reference here which I simply do not have access to, to find a sophisticated explanation.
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