To make longer term assumptions about the metabolic role of organisms, we need to determine its taxonomic ID for future reference. While CheckM, used in the [Binning QC step](https://github.com/slaide/genome_analysis/wiki/Basic-Analysis-5:-Quality-check-of-bins), made some very rough estimations, we require more precise placements. The phylophlan software offers exactly this functionality.

The relevant code can be found [here](https://github.com/slaide/genome_analysis/blob/master/phylogeny/phylophlan.sh).

The software has made some estimations that are indeed a lot more precise, though they are made with different levels of confidence for each bin.

There are 4 placements made with [high confidence](https://github.com/slaide/genome_analysis/blob/master/phylogeny/output/prokka_bins_faa/imputed_conf_high-conf.txt), 1 with [medium confidence](https://github.com/slaide/genome_analysis/blob/master/phylogeny/output/prokka_bins_faa/imputed_conf_medium-conf.txt), and 5 with [low confidence](https://github.com/slaide/genome_analysis/blob/master/phylogeny/output/prokka_bins_faa/imputed_conf_low_conf.txt). Also, 7 out of the 17 bins remaining at this step have not been assigned any taxonomic ID by phylophlan, see [this file](https://github.com/slaide/genome_analysis/blob/master/phylogeny/output/prokka_bins_faa/incomplete_conf_high-conf.txt).

This might be another indication that the binning did not work great as well.

# Questions

- How precise are the taxonomic ID’s you got?
> This varies between bins. All bins have been assigned a class, with a family assigned to 3/4 bins with high confidence, and an order assigned to 1 bin with low confidence.
- How could you improve them?
> I cannot think of a way that only includes changes to this step alone. More metagenomic data is one way, and changes in the assembly or binning step would be another (e.g. change parameters to more 'sensitive' values).
- What are the implications of erroneous IDs to the analyses?
> Future reference will be misleading, and can lead to false assumptions. For the purpose of the paper that is referenced by our work here, the taxonomic placement is arguably less important than the metabolic role of the organisms, so the goal will not be completely missed, but making assumptions about closely related organisms will be wrong, and can lead to many issues down the line.