Feature detection is the process of defining and finding the traces of individual analyte molecules in MS1 time-M/Z space; this is often useful for quantitation, or for determining the effectiveness of chromatographic separation.  Feature detection is performed automatically by the Multiplierz [SILAC analysis algorithm](https://github.com/MaxAlex/multiplierz/wiki/silacAnalysis), but it can also be performed separately.

##### `detect_features(datafile, tolerance = 10, force = False)` 
This generates a feature data file for the specified MS data; the output file will be name of the input file plus the extension '.features'.  By default, this function terminates if a pre-existing file is found with this name; the `force` argument, set to True, will cause it to instead overwrite the pre-existing file.  `tolerance` is the M/Z deviation from expected values that will be accepted as the algorithm groups individual peaks into features, in units of parts-per-million; set this according to the mass accuracy of your instrument.

##### `feature_analysis(datafile, resultfiles, tolerance = 10, mzRegex = None, scanRegex = None)`
Generates a feature data file, or uses an existing file if one is found, and uses this to annotate a set of PSM report files with the corresponding feature data.  Added columns are:
* `Feature` : The index of the feature object in the feature file, for indexing with [FeatureInterface](https://github.com/MaxAlex/multiplierz/wiki/featureUtilities).
* `feature error` : "Near-miss" PSMs, spectra that did not correctly correspond to a given feature but could be explained through a non-standard acquisition from the same precursor, are recorded here.
* `feature start scan` : The first MS1 scan in which the feature is evident.
* `feature end scan` : The last MS1 scan in which the feature is evident.
* `feature start time` : Retention time index of the first MS1 scan.
* `feature end time`: Retention time index of the last MS1 scan.