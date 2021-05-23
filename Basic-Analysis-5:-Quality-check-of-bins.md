Binning is very difficult for many reasons, and can therefore be the victim of many issues in the workflow. The results can vary drastically between programs, so performing a quality check to ensure no obvious mistakes is also very important.

For the binning quality check, I have used CheckM 1.0.12. The relevant script can be found [here](https://github.com/slaide/genome_analysis/blob/master/binning_and_qc/binning_qc.sh).

The software has, as specified in the script, calculated genome completeness, contamination and strain heterogeneity for each bin, based on a specific set of marker genes. To determine a fit set of marker genes, each bin was assigned an estimated taxonomic ID.

For all subsequent steps, we have continued to use only those bins with completeness of at least 10%, and contamination of max. 10%, which are the following 17 bins: 18 10 21  3  7 16  5  9 24 13 20 14 22 17  4 15  2. The bin numbers are preserved for all subsequent steps.

# Questions

- How does CheckM estimate completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and
contamination of your genomes?
> CheckM estimates the genome completeness and contamination by checking for certain marker genes. Presence/Absence and colocalization are used to determine the completeness, and multi-copy marker genes in combination with colocalization are used to estimate contamination. This of course does not reflect these values perfectly, though as an estimate it seems good enough.
- What is the difference between the estimates of “contamination” and
“heterogeneity”?
> Heterogeneity is estimated based on multi-copy marker pairs with a an amino acid (AA) identity above a certain threshold. Therefore contamination only takes the number of copies of marker genes into account, and heterogeneity is also influenced by AA identity, which can be used as a metric to estimate the source of the contamination (closely related/same or different species).
- How precise are the taxonomic ID’s you initially got?
> Most ID's just relate to the kingdom of each species (Bacteria or Archaea), though more specific ID's are also estimated, more precisely: Kingdom (16: Bacteria, 2: Archaea). Phylum(1: Actinobacteria, 2: Euryarchaeota, 1: Cyanobacteria), Class(1: Gammaproteobacteria), Order(1: Actinomycetales) and Family(1: Rhodobacteraceae).
- Is it useful to have a rough ID of your assembled genome? Why?
> Yes, that is very useful. Genomes of species that are very closely related might require some steps to be re-run with more sensitive parameters for clearer differentiation. Also, the question that you want to answer with this approach might not require more than a rough estimate, which saves resources. A rough estimate can also be used to find a reference genome more easily (screening a smaller database takes less time), which might be helpful for some projects.