Functional annotation is used in preparation for the answer to the question the paper we are mostly trying to replicate originally asked: What are the metabolic roles of the organisms in the sampels taken from the dead zones of the gulf of mexico?

To determine these roles, we need to determine the expression levels of their genes first. To do that, we also need to first determine which genes their genomes contain. For that purpose, we have assembled and binned the DNA reads already, so now we need to identify which regions of the genome are likely to contain which genes, or protein coding regions (CDS), which we can do using different approaches.

One approach is the use a software called prokka. This software uses multiple algorithms to identify different features, like genes and CDS'. We used version 1.45 of this software, which was run using [this script](https://github.com/slaide/genome_analysis/blob/master/annotation/prokka.sh).

The software produces multiple different files as output per bin, an example of which can be seen in [this folder](https://github.com/slaide/genome_analysis/tree/master/annotation/prokka_out/bin_2). Of those files, only the gff file is relevant to us, since it contains the genome annotation we required for further analysis. These files can contain a fasta section, which contains the nucleotide sequence of the bin, which will result in an error in software used in the next step. Therefore, I have stripped the gff file of this section, using [this script](https://github.com/slaide/genome_analysis/blob/master/annotation/remove_fasta_sequences_from_gff_files.sh).

# Questions

- What types of features are detected by the software? Which ones are more reliable
a priori?
> The software searches for multiple features, and has found the following in the dataset: genes using BLAST+, CDS (protein coding sequences) using Prodigal, tRNA/tmRNA using Aragorn, rRNA using Barrnap, and CRISPR arrays using minced. ('found' means proposed features, though with sufficient likelihood)
- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?
> I found the following features a corresponding number of times, across all bins:

|Feature type|occurences|
|-----|------|
| gene | 28353 |
| CDS | 27873 |
| tRNA | 463 |
| tmRNA | 8 |
| rRNA | 9 |
| CRISPR | 1 |

> The referenced paper found 140347 genes (of which for 17827 they did not find any signs of expression), and did not mention other features. This is a huge discrepancy that I can only attribute to the use of different algorithms and/or databases used for the functional annotation. Also, with the already mentioned difference in total genome length, there are some obvious differences between our assemblies that can also explain differences at this step.
- Why is it more difficult to do the functional annotation in eukaryotic genomes?
> Because eukaryotic genomes have an intron/exon structure: a gene sequence is either coding (exon) or non-coding (intron). Functional annotation requires mapping of RNA transcripts to the genome, and while these transcripts themselves are the result of DNA transcription, they are also heavily post-processed. Introns are cut (splicing) out of the RNA sequences before they are considered mRNA , and used to synthesize a protein. A gene can contain introns and exons, with very little indication on their segmentation, so an RNA read might be the result of the transcription of a genomic sequence that contains, from the RNA perspective, a gap, which makes alignment very hard, if not impossible. Also, alternative splicing means that the intron/exon structure can vary.
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
> Many, the number depends on the bin: 37.4% - 73.3% (avg: 52.0%)
> There are many reasons that could have lead to this significant fraction, one of which is the fact that probably none of the species in the samples are model organisms, so most of these proteins have not been characterized by someone. Also, probably not all of these hypothetical proteins are actually proteins, though that is hard to estimate.
> For our goal, we can ignore proteins that are not expressed. We can also ignore proteins with very low expression levels (though we might want to keep proteins that are expressed in multiple bins). Then, we can check if the most highly expressed proteins have existing annotations (which is likely). For those that are highly expressed but are missing annotations, we could automate homology modeling approaches: Proteins fold in a few distinct ways, of which there are far less than potential amino acid sequences. Proteins with a similar fold also usually have a similar function. Since homology modeling works with as little as 20% seqence identity between proteins, we could use that approach to approximate the function of some proteins.
- How can you evaluate the quality of the obtained functional annotation?
> Without reference, I do not think that there is a good solution. You could evaluate completeness or coverage of features, where the reason behind possible issues there might not even be one originating from the annotation process. You could, with a lot of determination, manually annotate the genome in wet-lab experiments. Also, more of an indirect annotation quality check would be to evaulate the annotation software itself, and assume that all results are similar to those produced during the evaluation period.
- How comparable are the results obtained from two different structural annotation
softwares?
> This can again not easily be answered for the general case. The results depend heavily on the algorithm that is used, so two different softwares may produce very dis-/similar results. For well characterized sequences, the softwares will probably create rather similar results, though there are many factors that can influence this dis-/similarity alone. For previously little or not at all characterized sequences, the results will probably differ more greatly.