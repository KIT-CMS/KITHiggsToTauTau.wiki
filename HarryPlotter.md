This tutorial uses the outputs of the synchonisation analysis as described in [Running Artus](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Running-Artus). The ROOT output file is denoted by `output.root`. It can be the output of an individual run, the one of an individual job or the merged output file.

# Basics

The Artus run consisted of several pipelines. Each pipeline creates a separated TDirectory in the ROOT file and can be identified by looking into the file or the configuration.
```bash
artusPipelines.py output.root
```
This should produce an output similar to
```
em
et
mt
tt
```

Each pipeline writes several objects into this directory:
```bash
get_root_file_content.py output.root
```
gives something similar to
```
config (TObjString)
em/ntuple (TTree)
em/cutFlowUnweighted (TH1F)
em/cutFlowWeighted (TH1F)
et/ntuple (TTree)
et/cutFlowUnweighted (TH1F)
et/cutFlowWeighted (TH1F)
mt/ntuple (TTree)
mt/cutFlowUnweighted (TH1F)
mt/cutFlowWeighted (TH1F)
tt/ntuple (TTree)
tt/cutFlowUnweighted (TH1F)
tt/cutFlowWeighted (TH1F)
...
```

HarryPlotter provides the executable `[harry.py](https://github.com/artus-analysis/Artus/blob/master/HarryPlotter/scripts/harry.py) [-h]`. This script is extended with analysis-specific needs and then called `[higgsplot.py](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/scripts/higgsplot.py) [-h]`. Basic functionallity is possible with `harry.py`, but here it is always referred to `higgsplot.py`.

HarryPlotter can read in ROOT histograms, graphs and similar objects as well as create histograms or graphs from trees. Possible quantities to plot can be obtained with the following command:
```
higgsplot.py -i <input> -f <folder> --quantities
```
Based on the example, one could do
```
higgsplot.py -i output.root -f mt/ntuple --quantities
higgsplot.py -i output.root -f mt --quantities
```
which then gives
```
List of all tree quantities (in the first file):
	eta_1 (Float_t)
	eta_2 (Float_t)
	m_vis (Float_t)
	pt_1 (Float_t)
	pt_2 (Float_t)
	weight (Float_t)
...
```
and
```
List of all histogram/graph/function quantities (in the first file):
	cutFlowUnweighted (TH1F)
	cutFlowWeighted (TH1F)
```

This works for every ROOT file and is not limited to Artus outputs. HarryPlotter can plot contents of arbitrary ROOT files.

