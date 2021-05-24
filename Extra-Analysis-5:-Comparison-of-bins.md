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

The script containing all of these analysis can be found [here](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/expressions_stats.py). Unless otherwise stated, these anlysis ignore gene products labeled as 'hypothetical protein' or 'putative protein', though more specific products, such as 'Putative coenzyme F420-dependent oxidoreductase are kept.

## Copy numbers distribution of genes per bin

Each gene has a copy number of 1, or above, which represents the number of copies of homologous genes in the same genome. These genes can have (slightly) different names, so they are identified by their gene product. Gene and gene product annotations have been made in a previous step, see [Functional Annotation](https://github.com/slaide/genome_analysis/wiki/Basic-Analysis-7:-Functional-annotation).

The distribution of copy numbers can be seen in the graph below.
![](https://github.com/slaide/genome_analysis/blob/master/expression_analysis/gene%20copy%20number%20histogram.png).
According to the graph, most genes have a copy number of 1, so they are only present in the genome exactly once. Another big fraction of genes are present twice in the genome, with only a minor fraction of genes having a copy number above 2.

Some genes have a significantly higher copy number, which are referenced further down.

## Genes with highest copy numbers

According to the analysis above, some genes have a significantly higher copy number than others, with the 5 most highly expressed genes per bin being listed in the table below.

|Bin Number|Copy number|Gene Product name|
|---|----|---|
| 2 | 36 | Elongation factor Tu |
| 2 | 5 | V-type ATP synthase beta chain |
| 2 | 4 | Lactate utilization protein A |
| 2 | 3 | Proline dehydrogenase 1 |
| 2 | 3 | Membrane protein YdfJ |
| 3 | 94 | Isocitrate dehydrogenase [NADP] |
| 3 | 71 | NAD(P)H-quinone oxidoreductase subunit 2%2C chloroplastic |
| 3 | 50 | Putative peroxiredoxin bcp |
| 3 | 44 | Glutaredoxin 4 |
| 3 | 40 | Ubiquinone biosynthesis O-methyltransferase%2C mitochondrial |
| 4 | 85 | Elongation factor Tu |
| 4 | 35 | Elongation factor G |
| 4 | 33 | C-phycoerythrin class 1 subunit beta |
| 4 | 33 | Ribulose bisphosphate carboxylase large chain 2 |
| 4 | 24 | 30S ribosomal protein S10 |
| 5 | 57 | Elongation factor Tu |
| 5 | 23 | Elongation factor G |
| 5 | 21 | 60 kDa chaperonin 1 |
| 5 | 10 | Inositol-3-phosphate synthase |
| 5 | 9 | acetoacetate decarboxylase |
| 7 | 157 | DNA repair protein RadA |
| 7 | 58 | Chaperone protein DnaK |
| 7 | 44 | Lon protease 2 |
| 7 | 42 | Vitamin B12 transporter BtuB |
| 7 | 33 | Acetyl-coenzyme A synthetase |
| 9 | 242 | Small heat shock protein IbpA |
| 9 | 201 | cytosol aminopeptidase |
| 9 | 82 | Chaperone protein DnaK |
| 9 | 72 | 10 kDa chaperonin 1 |
| 9 | 58 | 60 kDa chaperonin |
| 10 | 22 | 60 kDa chaperonin 1 |
| 10 | 17 | Elongation factor Tu |
| 10 | 9 | DNA-directed RNA polymerase subunit beta |
| 10 | 8 | 60 kDa chaperonin 1 |
| 10 | 7 | Ferredoxin-dependent glutamate synthase 1 |
| 13 | 165 | Chaperone protein DnaK |
| 13 | 98 | 50S ribosomal protein L35 |
| 13 | 95 | Lon protease 2 |
| 13 | 77 | DNA-directed RNA polymerase subunit beta' |
| 13 | 63 | 60 kDa chaperonin |
| 14 | 40 | Elongation factor Tu |
| 14 | 33 | Elongation factor G |
| 14 | 22 | 3-methylmercaptopropionyl-CoA dehydrogenase |
| 14 | 21 | 60 kDa chaperonin 2 |
| 14 | 19 | Bifunctional (p)ppGpp synthase/hydrolase RelA |
| 15 | 25 | Glutamate-1-semialdehyde 2%2C1-aminomutase |
| 15 | 15 | Tol-Pal system protein TolB |
| 15 | 15 | Type II secretion system protein E |
| 15 | 11 | 50S ribosomal protein L5 |
| 15 | 10 | RNA polymerase sigma factor SigA |
| 16 | 202 | Polyribonucleotide nucleotidyltransferase |
| 16 | 36 | Multidrug resistance protein MdtA |
| 16 | 28 | Alanine--tRNA ligase |
| 16 | 13 | GDP-mannose 4%2C6-dehydratase |
| 16 | 12 | DNA-directed RNA polymerase subunit beta' |
| 17 | 630 | 1%2C5-anhydro-D-fructose reductase |
| 17 | 353 | Spore protein SP21 |
| 17 | 212 | Glutamine synthetase |
| 17 | 83 | Modulator of FtsH protease YccA |
| 17 | 76 | Elongation factor Tu |
| 18 | 105 | A-type flagellin |
| 18 | 85 | 60 kDa chaperonin |
| 18 | 61 | Alpha-keto acid-binding periplasmic protein TakP |
| 18 | 39 | 3-hydroxylaminophenol mutase |
| 18 | 21 | ATP synthase subunit alpha |
| 20 | 36 | Elongation factor Tu |
| 20 | 19 | 60 kDa chaperonin 1 |
| 20 | 11 | DNA-directed RNA polymerase subunit beta' |
| 20 | 11 | DNA-directed RNA polymerase subunit beta |
| 20 | 9 | Translation initiation factor IF-3 |
| 21 | 89 | Phenylalanine--tRNA ligase beta subunit |
| 21 | 46 | Endoribonuclease YbeY |
| 21 | 33 | ATP-dependent Clp protease ATP-binding subunit ClpC1 |
| 21 | 29 | DNA-directed RNA polymerase subunit beta' |
| 21 | 24 | Elongation factor Tu |
| 22 | 68 | 60 kDa chaperonin |
| 22 | 14 | Dipeptidyl-peptidase 5 |
| 22 | 10 | Adenosylhomocysteinase |
| 22 | 9 | Glycosyl hydrolase family 109 protein 1 |
| 22 | 8 | Putative K(+)-stimulated pyrophosphate-energized sodium pump |
| 24 | 138 | Chaperone protein DnaK |
| 24 | 121 | Elongation factor Tu |
| 24 | 55 | DNA-directed RNA polymerase subunit beta |
| 24 | 50 | DNA-directed RNA polymerase subunit beta' |
| 24 | 34 | 3-ketoacyl-CoA thiolase |
| 10 | 16 | Serine/threonine-protein kinase PknD |
| 10 | 14 | Inositol 2-dehydrogenase/D-chiro-inositol 3-dehydrogenase |
| 10 | 12 | Outer membrane protein assembly factor BamB |
| 10 | 8 | Vitamin B12 import ATP-binding protein BtuD |
| 10 | 8 | N-acetylgalactosamine-6-O-sulfatase |
| 10 | 6 | D-inositol-3-phosphate glycosyltransferase |
| 10 | 6 | Adaptive-response sensory-kinase SasA |
| 10 | 6 | Protein-glutamate methylesterase/protein-glutamine glutaminase |
| 13 | 7 | Cell division coordinator CpoB |
| 13 | 6 | Tol-Pal system protein TolB |
| 15 | 13 | Outer membrane protein assembly factor BamB |
| 15 | 7 | Inositol 2-dehydrogenase/D-chiro-inositol 3-dehydrogenase |
| 16 | 9 | Adaptive-response sensory-kinase SasA |
| 16 | 8 | Vitamin B12 transporter BtuB |
| 18 | 9 | Adaptive-response sensory-kinase SasA |
| 18 | 7 | D-inositol-3-phosphate glycosyltransferase |
| 18 | 6 | Sensor histidine kinase RcsC |
| 18 | 6 | Multidrug resistance protein MdtA |
| 20 | 10 | F420-dependent glucose-6-phosphate dehydrogenase |
| 20 | 7 | Formyl-CoA:oxalate CoA-transferase |
| 20 | 6 | 2-succinyl-6-hydroxy-2%2C4-cyclohexadiene-1-carboxylate synthase |
| 20 | 6 | Long-chain-fatty-acid--CoA ligase |
| 20 | 6 | Methylmalonyl-CoA carboxyltransferase 12S subunit |
| 20 | 6 | Alkanal monooxygenase alpha chain |
| 21 | 14 | F420-dependent glucose-6-phosphate dehydrogenase |
| 21 | 8 | putative oxidoreductase |
| 21 | 8 | 3-oxoacyl-[acyl-carrier-protein] reductase FabG |
| 21 | 8 | Putative acyl-CoA dehydrogenase FadE17 |
| 21 | 8 | Long-chain-fatty-acid--CoA ligase |
| 21 | 7 | Vitamin B12 import ATP-binding protein BtuD |
| 21 | 6 | Carnitine monooxygenase oxygenase subunit |
| 21 | 6 | Putative coenzyme F420-dependent oxidoreductase |
| 21 | 6 | Acetyl-CoA:oxalate CoA-transferase |
| 24 | 6 | Vitamin B12 import ATP-binding protein BtuD |

There is no known (annotated, but not as generic 'hypothetical' protein) protein expressed in all 17 bins. Here is a small overview of proteins expressed in at least 13 bins though, which might be an indicator of possibly shared metabolic roles (i have not done that analysis, so this is all i can say about that):

|Number of bins expressing this protein|Protein name|
|-----|------|
| 16 | 3-oxoacyl-[acyl-carrier-protein] reductase FabG |
| 16 | Vitamin B12 import ATP-binding protein BtuD |
| 15 | CTP synthase |
| 15 | D-inositol-3-phosphate glycosyltransferase |
| 14 | Uridylate kinase |
| 14 | 30S ribosomal protein S10 |
| 14 | Signal recognition particle receptor FtsY |
| 14 | Iron-sulfur cluster carrier protein |
| 14 | Arginine--tRNA ligase |
| 14 | S-adenosylmethionine synthase |
| 14 | Thiosulfate sulfurtransferase GlpE |