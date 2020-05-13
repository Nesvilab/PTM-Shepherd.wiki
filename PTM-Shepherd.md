### Running PTM-Shepherd:
java -jar ptm-shepherd.jar path/to/config.txt


### Template configuration file with default values:

dataset = 01 /home/geiszler/Documents/PTMShepherdTestCases/01/psm.tsv /home/geiszler/Documents/PTMShepherdTestCases/01

dataset = 02 /home/geiszler/Documents/PTMShepherdTestCases/02/psm.tsv /home/geiszler/Documents/PTMShepherdTestCases/02

threads = 8

histo_bindivs = 5000

histo_smoothbins = 2

peakpicking_promRatio = 0.3

peakpicking_width = 0.002

peakpicking_topN = 500

precursor_tol = 0.01

spectra_ppmtol = 20.0

spectra_condPeaks = 100

spectra_condRatio = 0.02

varmod_masses = Failed_Carbamidomethylation:-57.021464 //name:shift,name2:shift2

localization_background = 4

output_extended = false


### Required parameters:
Datasets are passed to PTM-Shepherd in the form of Philosopher psm.tsv files. If experiments (parameter: dataset) are given different names, they will be analyzed as separate experiments. If experiments share the same name, they will be pooled together during analysis. To pass datasets to PTM-Shepherd, format lines like this (one per psm.tsv file):


dataset = $DATASETNAME01[space]path/to/psm01.tsv[space]path/to/mzML/directory

dataset = $DATASETNAME02[space]path/to/psm02.tsv[space]path/to/mzML/directory

This is the only required parameter. 

### Optional parameters:
* threads → number of threads used for processing. Default is either 8 or the number of available threads, whichever is lower.
* histo_bindivs → takes integer values > 0. Number of bins per dalton to be used for mass shift binning. The default is 5000 bins, or 0.0002 Da bins.
* histo_smoothbins → takes integer values >= 0. Number of bins on each side of a bin that the weight of the bin is smoothed across. This smoothing traces a normal distribution. A value of 1, e.g., will smooth the weight of the bin across 1 bin to either side (3 bins total) using the weights 0.23 (bin to left), 0.49 (same bin), 0.23 (bin to right). Changing this parameter is not recommended for non-advanced users.
* peakpicking_promRatio → takes values between 0 and 1. Ratio of peak apex to peak height used to call peaks. Peak height is determined by checking the shorter of the two peak shoulders. Changing this parameter is not recommended for non-advanced users.
* peakpicking_width → takes values > 0. Width (in Daltons) of signal used in signal-to-noise calculation for peakpicking. This parameter is applied symmetrically, so the true width is 2*peakpicking_width. Changing this parameter is not recommended for non-advanced users.
* peakpicking_topN → takes values > 0. Number of peaks reported in output. Larger numbers have very small effects on processing time, so it is rarely beneficial to reduce the number of peaks reported.
* precursor_tol → takes values > 0. Width of annotated peaks (in Da). Will assign final peak widths to either precursor_tol or detected width, whichever is more precise. Default is 0.01. Also determines which spectra are “zero bin” when doing modified to unmodified comparisons.
* spectra_ppmtol → takes number > 0. This is the tolerance applied when matching peaks for localization and similarity scoring
* spectra_condPeaks → takes integer > 0. This is the number of peaks that will be used when performing localization and similarity scoring.
* spectra_condRatio → takes number between 0 and 1. Minimum intensity used for peaks in localization and similarity scoring, expressed as a ratio of a peak’s intensity to the most intense peak.
* varmod_masses → takes a series of mass shifts and names expressed like Oxidation:15.9949,Acetylation:42.0106. These mass shifts are used and prioritized during peak annotation. The default is a failed carbamidomethylation event, so that modifications occurring on cysteine can be expressed as a combination of those two modifications. This is useful when working with enriched datasets or datasets with PTMs not enumerated in Unimod.
localization_background → takes integer values 1-4. Background of peptides against which localization enrichment scores are calculated.
* * 1 = unique peptides with localizable mass shifts within the same bin are used as background
* * 2 = PSMs with localizable mass shifts within the same bin are used as background
* * 3 = unique peptides with localizable mass shifts within the entire dataset are used as background
* * 4 = PSMs with localizable mass shifts within the entire dataset are used as background
* Output_extended = takes true/false. Prints additional files related to the analysis. Useful if you are interested in spectrum-level analysis rather than aggregate analysis.

### Output
Global.profile.tsv. This table is a summary table produced from the most important features of the extended output. Its features are:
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
* Residue enrichment scores → The first number reported is the enrichment score, roughly equivalent to the odds of being localized to this residue vs other residues. The background for this calculation is discussed above. The second number reported is the weighted number of PSMs where the mass shift was localized to this residue. Shifts localizing to multiple residues are divided by the number of localized residues in the spectra.

Global.modsummary.tsv. This table is a summary table produced from the most important features of the extended output. Its features are:
* Modification → The name of the modifications as found in the global.profile.tsv
* Theoretical mass shift → The theoretical mass of the modification from Unimod.org if annotated, or the peak apex of unannotated modifications.
* PSMs → The number of PSMs with the identified modification. This includes any row from the global.profile.tsv where the modification appears. For example, a 'Methylation' entry in the global.modsummary.tsv will include PSMs corresponding to 'Methylation' and 'Methylation + First isotopic peak' from the global.profile.tsv.
* PSMs/million → The number of PSMs from the previous column scaled by the number of scans collected in the experiment.
