Differences between bins are useful for future reference, and inference of additional hypothesis that are not in scope of the current work.

For this purpose, I present different comparisons between the bins below.

The script containing all of these analysis can be found [here](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/expressions_stats.py).

## Copy numbers distribution of genes per bin

Each gene has a copy number of 1, or above, which represents the number of copies of homologous genes in the same genome. These genes can have (slightly) different names, so they are identified by their gene product. Gene and gene product annotations have been made in a previous step, see [Functional Annotation](https://github.com/slaide/genome_analysis/wiki/Basic-Analysis-7:-Functional-annotation).

The distribution of copy numbers can be seen in the graph below.
![](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/gene%20copy%20number%20histogram.png).
According to the graph, most genes have a copy number of 1, so they are only present in the genome exactly once. Another big fraction of genes are present twice in the genome, with only a minor fraction of genes having a copy number above 2.

Some genes have a significantly higher copy number, which are referenced further down.

## Genes with highest copy numbers

According to the analysis above, some genes have a significantly higher copy number than others, with all genes with a copy number of at least 5 being listed below:

Differences between bins are useful for future reference, and inference of additional hypothesis that are not in scope of the current work.

For this purpose, I present different comparisons between the bins below.

The script containing all of these analysis can be found [here](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/expressions_stats.py).

## Copy numbers distribution of genes per bin

Each gene has a copy number of 1, or above, which represents the number of copies of homologous genes in the same genome. These genes can have (slightly) different names, so they are identified by their gene product. Gene and gene product annotations have been made in a previous step, see [Functional Annotation](https://github.com/slaide/genome_analysis/wiki/Basic-Analysis-7:-Functional-annotation).

The distribution of copy numbers can be seen in the graph below.
![](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/gene%20copy%20number%20histogram.png).
According to the graph, most genes have a copy number of 1, so they are only present in the genome exactly once. Another big fraction of genes are present twice in the genome, with only a minor fraction of genes having a copy number above 2.

Some genes have a significantly higher copy number, which are referenced further down.

## Genes with highest copy numbers

According to the analysis above, some genes have a significantly higher copy number than others, with all genes with a copy number of at least 5 being listed in a table below. Some bins are absent in the list because they do not contain genes with a copy number above 5.

|Bin Number|Copy number|Gene Product name|
|---|----|---|
| 3 | 28 | Sensor histidine kinase RcsC |
| 3 | 12 | Beta-barrel assembly-enhancing protease |
| 3 | 10 | putative protein |
| 3 | 10 | Hercynine oxygenase |
| 3 | 9 | Adaptive-response sensory-kinase SasA |
| 3 | 9 | Photosystem I assembly protein Ycf3 |
| 3 | 8 | GTP 3'%2C8-cyclase |
| 3 | 7 | Regulator of RpoS |
| 3 | 7 | D-inositol-3-phosphate glycosyltransferase |
| 3 | 7 | Chaperone protein DnaJ |
| 3 | 7 | 2-methoxy-6-polyprenyl-1%2C4-benzoquinol methylase%2C mitochondrial |
| 3 | 6 | Chaperone SurA |
| 3 | 6 | Polyamine aminopropyltransferase |
| 3 | 6 | Ubiquinone biosynthesis O-methyltransferase%2C mitochondrial |
| 3 | 6 | Cell division coordinator CpoB |
| 3 | 6 | Anaerobic nitric oxide reductase transcription regulator NorR |
| 7 | 10 | Vitamin B12 transporter BtuB |
| 7 | 6 | Thiol-disulfide oxidoreductase ResA |
| 7 | 6 | Cell division coordinator CpoB |
| 10 | 16 | Serine/threonine-protein kinase PknD |
| 10 | 14 | Inositol 2-dehydrogenase/D-chiro-inositol 3-dehydrogenase |
| 10 | 12 | Outer membrane protein assembly factor BamB |
| 10 | 8 | Vitamin B12 import ATP-binding protein BtuD |
| 10 | 8 | putative protein |
| 10 | 8 | N-acetylgalactosamine-6-O-sulfatase |
| 10 | 6 | D-inositol-3-phosphate glycosyltransferase |
| 10 | 6 | Adaptive-response sensory-kinase SasA |
| 10 | 6 | Protein-glutamate methylesterase/protein-glutamine glutaminase |
| 13 | 7 | Cell division coordinator CpoB |
| 13 | 6 | Tol-Pal system protein TolB |
| 14 | 24 | putative protein |
| 15 | 13 | Outer membrane protein assembly factor BamB |
| 15 | 7 | Inositol 2-dehydrogenase/D-chiro-inositol 3-dehydrogenase |
| 15 | 6 | putative protein |
| 16 | 9 | Adaptive-response sensory-kinase SasA |
| 16 | 8 | Vitamin B12 transporter BtuB |
| 18 | 9 | Adaptive-response sensory-kinase SasA |
| 18 | 8 | putative protein |
| 18 | 7 | D-inositol-3-phosphate glycosyltransferase |
| 18 | 6 | Sensor histidine kinase RcsC |
| 18 | 6 | Multidrug resistance protein MdtA |
| 20 | 21 | putative protein |
| 20 | 10 | F420-dependent glucose-6-phosphate dehydrogenase |
| 20 | 7 | Formyl-CoA:oxalate CoA-transferase |
| 20 | 6 | 2-succinyl-6-hydroxy-2%2C4-cyclohexadiene-1-carboxylate synthase |
| 20 | 6 | Long-chain-fatty-acid--CoA ligase |
| 20 | 6 | Methylmalonyl-CoA carboxyltransferase 12S subunit |
| 20 | 6 | Alkanal monooxygenase alpha chain |
| 21 | 24 | putative protein |
| 21 | 14 | F420-dependent glucose-6-phosphate dehydrogenase |
| 21 | 8 | putative oxidoreductase |
| 21 | 8 | 3-oxoacyl-[acyl-carrier-protein] reductase FabG |
| 21 | 8 | Putative acyl-CoA dehydrogenase FadE17 |
| 21 | 8 | Long-chain-fatty-acid--CoA ligase |
| 21 | 7 | Vitamin B12 import ATP-binding protein BtuD |
| 21 | 6 | Carnitine monooxygenase oxygenase subunit |
| 21 | 6 | Putative coenzyme F420-dependent oxidoreductase |
| 21 | 6 | Acetyl-CoA:oxalate CoA-transferase |
| 22 | 6 | putative protein |
| 24 | 6 | Vitamin B12 import ATP-binding protein BtuD |