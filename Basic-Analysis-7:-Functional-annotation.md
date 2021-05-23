Functional annotation page

# Questions

- What types of features are detected by the software? Which ones are more reliable
a priori?
> The software searches for multiple features, and has found the following in the dataset: genes using BLAST+, CDS (protein coding sequences) using Prodigal, tRNA/tmRNA using Aragorn, rRNA using Barrnap, and CRISPR arrays using minced. ('found' means proposed features, though with sufficient likelihood)
- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?
- Why is it more difficult to do the functional annotation in eukaryotic genomes?
> Because eukaryotic genomes have an intron/exon structure: a gene sequence is either coding (exon) or non-coding (intron). Functional annotation requires mapping of RNA transcripts to the genome, and while these transcripts themselves are the result of DNA transcription, they are also heavily post-processed. Introns are cut (splicing) out of the RNA sequences before they are considered mRNA , and used to synthesize a protein. A gene can contain introns and exons, with very little indication on their segmentation, so an RNA read might be the result of the transcription of a genomic sequence that contains, from the RNA perspective, a gap, which makes alignment very hard, if not impossible. Also, alternative splicing means that the intron/exon structure can vary.
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
> Many, the number depends on the bin: 37.4% - 73.1% (avg: 51.6%)
> There are many reasons that could have lead to this significant fraction, one of which is the fact that probably none of the species in the samples are model organisms, so most of these proteins have not been characterized by someone. Also, probably not all of these hypothetical proteins are actually proteins, though that is hard to estimate.
> For our goal, we can ignore proteins that are not expressed. We can also ignore proteins with very low expression levels (though we might want to keep proteins that are expressed in multiple bins). Then, we can check if the most highly expressed proteins have existing annotations (which is likely). For those that are highly expressed but are missing annotations, we could automate homology modeling approaches: Proteins fold in a few distinct ways, of which there are far less than potential amino acid sequences. Proteins with a similar fold also usually have a similar function. Since homology modeling works with as little as 20% seqence identity between proteins, we could use that approach to approximate the function of some proteins.
- How can you evaluate the quality of the obtained functional annotation?
- How comparable are the results obtained from two different structural annotation
softwares?
> This can again not easily be answered for the general case. The results depend heavily on the algorithm that is used, so two different softwares may produce very dis-/similar results. For well characterized sequences, the softwares will probably create rather similar results, though there are many factors that can influence this dis-/similarity alone. For previously little or not at all characterized sequences, the results will probably differ more greatly.