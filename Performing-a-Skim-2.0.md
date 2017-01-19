#Introduction

This section is an update to the previous one and will be eventually integrated into it after all comments and feedback from the readers of this tutorial are taken into account. This tutorial focuses on large-scale skims that involve the usage of grid submission tools.

The aim of the new workflow for the skimming is to reduce the amount of code and files that must be maintained on one hand and to improve and to extend the workflow itself on the other hand to obtain faster and reliable turn-around cycles of the skimming.

#Scripts and Code to use

Three python files and one .json database are the starting point for the skimming.

The main [**database**](https://github.com/KappaAnalysis/Kappa/blob/dictchanges/Skimming/data/datasets_conv.json) contains the information on datasets which we want to use in our analysis. For each dataset, we store the information that can be derived from [DAS](https://cmsweb.cern.ch/das/) queries and from the dataset name itself to distinguish each dataset. This information is used to create unique nicknames for each dataset, which are used later in the analysis to apply dataset-dependent analysis steps.

Additional information can also be added to each dataset, for example the cross-section of a process simulated in a MC dataset, the global tag which should be used to process the dataset with Kappa or additional skim-specific tags, e.g. a tag for the "Moriond17" skim.

In the [**dataset helper**](https://github.com/KappaAnalysis/Kappa/blob/dictchanges/Skimming/python/datasetsHelperTwopz.py) all functionalities are implemented to manipulate the database, to query specific properties of the datasets that must fulfil desired constraints or to obtain the values of the asked properties for one or more datasets. 

The [**dataset manager**](https://github.com/KappaAnalysis/Kappa/blob/dictchanges/Skimming/scripts/DatasetManager.py) is used to perform these database manipulations and to extend the database with new datasets. 

The [**skim manager**](https://github.com/KappaAnalysis/Kappa/blob/dictchanges/Skimming/higgsTauTau/SkimManager.py) is the main tool to perform a skim, starting with the definition of a skim database which is derived from the main database mentioned above, continuing with the submission of tasks to the grid and their maintenance (job status determination and resubmission requests) and finishing with creating the file lists for the successfully finished tasks which can by used in the further analysis steps.

In the following chapters, the usage of these tools is explained in more detail.

# Adding Datasets to the Database

Before starting the actual skim, you should be sure, that the information on all relevant datasets which are available at that time is stored in the database. If this is not the case, you can add the missing datasets to the database as follows:

```bash
python Kappa/Skimming/scripts/DatasetManager.py -i datasets.json --addDatasets "/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIISummer16MiniAODv2-PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6_ext1-v2/MINIAODSIM" --globaltag "80X_mcRun2_asymptotic_2016_TrancheIV_v7" --xsec 5765.4 --overwrite
```
In this example, the inclusive Drell-Yan MC dataset from the RunII Summer16 campaign is added to the database. Since this is only one sample with a known cross-section (--xsec) and the global tag (--globaltag) with which it should be processed is also known, both quantities are also added to the database in one go. With the option --overwrite you explicitly demand, that the database used as input (-i) is overwritten by the version updated with the added dataset. If you first only want to look at the information, which is added to the database by this command, you can omit this option.

# Starting a Skim using Crab3

# Resubmission Strategies

# Creation of Filelists

# Status Summary for the Skim Manager
