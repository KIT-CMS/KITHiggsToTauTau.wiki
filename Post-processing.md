## Plotting

The postprocessing is done based on [HarryPlotter](https://github.com/artus-analysis/Artus/tree/master/HarryPlotter). You can find a nice tutorial on this wiki, [here](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/HarryPlotter).
A general HarryPlotter command looks like this:

	higgsplot.py [--plot-modules PlotRootHtt] [-h] ...

HarryPlotter does not only offer the possibility to create plots but also centralises the functions to read in (and scale/re-weight) histograms from Artus (or any other) outputs. It can also write out ROOT histograms for further processing.

All pipelines are listed by the script [artusPipelines.py](https://github.com/artus-analysis/Artus/blob/master/Configuration/scripts/artusPipelines.py):

	artusPipelines.py <ROOT file|JSON config>

They usually correspond to possible folders in [HarryPlotter](https://github.com/artus-analysis/Artus/tree/master/HarryPlotter). The possible quantities and modules are printed using [higgsplot.py](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/scripts/higgsplot.py):

	higgsplot.py -i <ROOT file> -f <pipeline>[/<ntuple name>] --quantities
	higgsplot.py --list-available-modules

The modules have to be registered centrally in case they are not located in the usual places ([python/plotting](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/python/plotting) or ([Artus/HarryPlotter/python](https://github.com/artus-analysis/Artus/tree/master/HarryPlotter/python)).

Sets of plots are created by the scripts

	makePlots_*.py [-h]

Example for control plots:

	makePlots_controlPlots.py -i <Artus project directory>/[merged|output]

It is recommended to produce sets of plots following the structure in these scripts.

## Statistical inference

The standard tool used for statistical inference everywhere in CMS is called "combine".

Inputs for combine are created by the plotting script [makePlots\_limitInputs.py](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/scripts/makePlots_limitInputs.py) using the `--plot-modules ExportRoot`:

	makePlots_limitInputs.py -i <Artus project directory>/[merged|output] [-o <limit inputs>.root]

Prefit plots are created by [makePlots\_limitInputsPrefitPlots.py](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/scripts/makePlots_limitInputsPrefitPlots.py):

	makePlots_limitInputsPrefitPlots.py -i <limit inputs>.root

Datacards are created by [SMLegacyDatacards.cc](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/bin/SMLegacyDatacards.cc) or [SMDatacards.cc](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/bin/SMDatacards.cc):

	SMLegacyDatacards [--help]
	SMDatacards [--help]

These tools are based on [CombineHarvester/CombineTools](https://github.com/cms-analysis/HiggsAnalysis-HiggsToTauTau/blob/master/CombineHarvester/docs/Main.md) and require `scram b` after changes. Migration to Python is possible but not done yet. These scripts provide the configuration for the datacards.

The statistics tools (e.g. combine) of the [HiggsToTauTau repository](https://github.com/cms-analysis/HiggsAnalysis-HiggsToTauTau/tree/master/scripts) are then applied on the datacards. Take [sm-protocol.txt](https://github.com/cms-analysis/HiggsAnalysis-HiggsToTauTau/blob/development/data/sm-protocol.txt) as a starting point.

Postfit (and prefit) plots are created by [makePlots\_datacardsPostfitPlots.py](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/scripts/makePlots_datacardsPostfitPlots.py) after the max-likelihood fit has been run:

	makePlots_datacardsPostfitPlots.py -d <datacards> [-f <ml fit results>] [-m 125]

JSON configurations for further plots can be found in [plots/configs/combine](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/data/plots/configs/combine).
