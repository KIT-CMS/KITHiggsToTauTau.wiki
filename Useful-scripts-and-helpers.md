The following code fragments are meant as examples. All scripts offer meaningfull help via -h/--help (or sometimes without arguments).

### Kappa file helpers

- Print electron MVAs in Kappa skim: [`availableKappaElectronMvaIds.py <Kappa file(s)>`](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/scripts/availableKappaElectronMvaIds.py)
- Print HLT triggers in Kappa skim: [`availableKappaHltTriggers.py <Kappa file(s)>`](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/scripts/availableKappaHltTriggers.py)
- Print jet taggers in Kappa skim: [`availableKappaJetTaggers.py <Kappa file(s)>`](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/scripts/availableKappaJetTaggers.py)
- Print tau discriminators in Kappa skim: [`availableKappaTauDiscriminators.py <Kappa file(s)>`](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/scripts/availableKappaTauDiscriminators.python)
- Print user info in Kappa skim: [`availableKappaUserInfo.py <Kappa file(s)>`](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/scripts/availableKappaUserInfo.py)
- Find Kappa skim containing certain events: [`findKappaFiles.py -h`](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/scripts/findKappaFiles.py)
- Remove empty fileslists: [deleteEmptyFilelists.sh](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/Kappa_2_1/scripts/deleteEmptyFilelists.sh)

### General ROOT file helpers

- Compare ROOT files recursively: [`compareRootFiles.py -h`](https://github.com/artus-analysis/Artus/blob/master/Utility/scripts/compareRootFiles.py)
- Print content of ROOT files recursively: [`get_root_file_content.py -h`](https://github.com/artus-analysis/Artus/blob/master/HarryPlotter/scripts/get_root_file_content.py)
- Get binning of ROOT histograms: [`get_binning.py -h`](https://github.com/artus-analysis/Artus/blob/master/HarryPlotter/scripts/get_binning.py)
- Create friend trees with additional branches containing constant values: [`annotate-trees.py -h`](https://github.com/artus-analysis/Artus/blob/master/Utility/scripts/annotate-trees.py)

### JSON tools

Manipulation of all sorts of JSON configurations can be done using the Artus wrapper:

	HiggsToTauTauAnalysis.py -P --no-run ...

- Print JSON configs: [`jsonTools.py <JSON configs>`](https://github.com/artus-analysis/Artus/blob/master/Utility/scripts/jsonTools.py)
- Compare JSON configs: [`artusConfigDiff.py -h`](https://github.com/artus-analysis/Artus/blob/master/Configuration/scripts/artusConfigDiff.py)
