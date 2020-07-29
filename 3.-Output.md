Under default parameters, PTM-Shepherd creates a "global.profile.tsv" file, an additional "${DATASET}.profile.tsv" for each dataset analyzed, and "global.modsummary.tsv".

**Global.profile.tsv**. This table is a summary table produced from the most important features of the extended output. Values in this table, unless specified otherwise, are combined features from all datasets analyzed. Each row corresponds to a different detected mass shift. Its features are:
* Peak Apex → apex of the detected peak (Da)
* Peak Lower → lower bound of the detected peak (Da), determined by precursor tolerance or the detection of an adjacent peak
* Peak Upper → upper bound of the detected peak (Da), determined by precursor tolerance or the detection of an adjacent peak
* PSMs → the number of PSMs contained within the peak boundary. This is reported for each dataset if multiple datasets are used as input
* PSMs/million → the number of PSMs over the number of scans collected in the experiment. This is reported for each dataset if multiple datasets are used as input.
* Peptides → the number of unique peptides containing the mass shift
* % in unmodified → the percentage of PSMs in this mass bin with a corresponding PSM in the unmodified bin
* Potential Modification 1 / 2 → modification annotations derived from Unimod. Isobaric modifications are denoted with a “/” between them. The combination of the two modifications adds up to the total mass shift
* Similarity (mean) → modified peptides are compared to their unmodified counterparts. When multiple modified-unmodified comparisons are done for a single peptide, the cosine similarity similarity scores are averaged for the peptide. The peptide scores are then averaged across all peptides in the mass shift bin. These comparisons are only done for peptides in the same charge state.
* Similarity (variance) → variance in peptide similarity scores discusses above
* DeltaRT (mean) → modified peptides are compared to their unmodified counterparts. When multiple modified-unmodified comparisons are done for a single peptide, the changes in retention times are averaged for the peptide. The peptide scores are then averaged across all peptides in the mass shift bin. These are only done for peptides in the same run.
* DeltaRT (variance) → variance in peptide changes in retention time scores discussed above
* Localized PSMs → number of PSMs in the mass bin that showed at least one additional matched ion when the mass shift is placed on a residue
* N-term rate → percentage of PSMs with an uninterrupted string of localized residues from the N-terminus. This is calculated differently from other enrichment scores due to the difference in assumptions underlying N-terminal and residue-specific localization.
* Residue enrichment scores → The first number reported is the enrichment score, roughly equivalent to the odds of being localized to this residue vs other residues. The second number reported is the weighted number of PSMs where the mass shift was localized to this residue. Shifts localizing to multiple residues are divided by the number of localized residues in the spectra.

**${DATASET}.profile.tsv**. This table is nearly identical to the "global.profile.tsv" output. However, the secondary characteristics are calculated only from the dataset listed.

**Global.modsummary.tsv**. This table is a modification-centric summary table. After annotating mass shifts, rows are collapsed if they contain one of the same modifications. For example, a row annotated "oxidation" would incldue the summed abundance of any row where "oxidation" was one of the annotated mass shifts, including its co-ocurrence with isotopes. Its features are:
* Modification → The name of the modifications as found in the global.profile.tsv
* Theoretical mass shift → The theoretical mass of the modification from Unimod.org if annotated, or the peak apex of unannotated modifications.
* PSMs → The number of PSMs with the identified modification. This includes any row from the global.profile.tsv where the modification appears. For example, a 'Methylation' entry in the global.modsummary.tsv will include PSMs corresponding to 'Methylation' and 'Methylation + First isotopic peak' from the global.profile.tsv.
* PSMs/million → The number of PSMs from the previous column scaled by the number of scans collected in the experiment.