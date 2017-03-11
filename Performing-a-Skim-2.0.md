#Introduction

This section is an update to the previous one and will be eventually integrated into it after all comments and feedback from the readers of this tutorial are taken into account. This tutorial focuses on large-scale skims that involve the usage of grid submission tools.

The aim of the new workflow for the skimming is to reduce the amount of code and files that must be maintained on one hand and to improve and to extend the workflow itself on the other hand to obtain faster and reliable turn-around cycles of the skimming.

#Scripts and Code to Use

Three python files and one .json database are the starting point for the skimming.

The main [**database**](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/data/datasets.json) contains the information on datasets which we want to use in our analysis. For each dataset, we store the information that can be derived from [DAS](https://cmsweb.cern.ch/das/) queries and from the dataset name itself to distinguish each dataset. This information is used to create unique nicknames for each dataset, which are used later in the analysis to apply dataset-dependent analysis steps.

Additional information can also be added to each dataset, for example the cross-section of a process simulated in a MC dataset, the global tag which should be used to process the dataset with Kappa or additional skim-specific tags, e.g. a tag for the "Moriond17" skim.

In the [**dataset helper**](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/python/datasetsHelperTwopz.py) all functionalities are implemented to manipulate the database, to query specific properties of the datasets that must fulfil desired constraints or to obtain the values of the asked properties for one or more datasets. 

The [**dataset manager**](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/scripts/DatasetManager.py) is used to perform these database manipulations and to extend the database with new datasets. 

The [**skim manager**](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/SkimManager.py) is the main tool to perform a skim, starting with the definition of a skim database which is derived from the main database mentioned above, continuing with the submission of tasks to the grid and their maintenance (job status determination and resubmission requests) and finishing with creating the file lists for the successfully finished tasks which can by used in the further analysis steps.

In the following chapters, the usage of these tools is explained in more detail.

# Adding Datasets to the Database

Before starting the actual skim, you should be sure, that the information on all relevant datasets which are available at that time is stored in the database. If this is not the case, you can add the missing datasets to the database as follows:

```bash
python Kappa/Skimming/scripts/DatasetManager.py -i datasets.json --addDatasets "/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIISummer16MiniAODv2-PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6_ext1-v2/MINIAODSIM" --globaltag "80X_mcRun2_asymptotic_2016_TrancheIV_v7" --xsec 5765.4 --overwrite
```
Make sure, that your VOMS proxy is valid to run the command properly. In this example, the inclusive Drell-Yan MC dataset from the RunII Summer16 campaign is added to the database. The syntax of the dataset string follows the conventions used at [DAS](https://cmsweb.cern.ch/das/). Since this is only one sample with a known cross-section (`--xsec`) and the global tag (`--globaltag`) with which it should be processed is also known, both quantities are also added to the database in one go. With the option `--overwrite` you explicitly demand, that the database used as input (`-i`) is overwritten by the version updated with the added dataset. If you first only want to look at the information, which is about to be added to the database by this command, you can omit this option.

In case the dataset is new, the corresponding output (without `--overwrite`) reads then similarly to:
```bash
Using input database at /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/datasets.json
/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIISummer16MiniAODv2-PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6_ext1-v2/MINIAODSIM
https://cmsweb.cern.ch/dbs/prod/global/DBSReader/datasets?dataset=%2FDYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8%2FRunIISummer16MiniAODv2-PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6_ext1-v2%2FMINIAODSIM
Adding missing datasets queried from the pattern: 
/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIISummer16MiniAODv2-PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6_ext1-v2/MINIAODSIM
---------------------------------------------
https://cmsweb.cern.ch/dbs/prod/global/DBSReader/blocksummaries?dataset=%2FDYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8%2FRunIISummer16MiniAODv2-PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6_ext1-v2%2FMINIAODSIM
only NEW:
{
  "null": {
    "DYJetsToLLM50_RunIISummer16MiniAODv2_PUMoriond17_13TeV_MINIAOD_madgraph-pythia8_ext1": {
      "campaign": "RunIISummer16MiniAODv2", 
      "data": false, 
      "dbs": "/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIISummer16MiniAODv2-PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6_ext1-v2/MINIAODSIM", 
      "energy": "13", 
      "extension": "ext1", 
      "format": "MINIAOD", 
      "generator": "madgraph-pythia8", 
      "globalTag": "80X_mcRun2_asymptotic_2016_TrancheIV_v7", 
      "inputDBS": "global", 
      "n_events_generated": "49144274", 
      "n_files": "477", 
      "process": "DYJetsToLL_M50", 
      "scenario": "PUMoriond17", 
      "xsec": 5765.4
    }
  }
}
------------------
only OLD:
{}
I do not overwrite  /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/Kappa/Skimming/data/datasets.json
```
Otherwise, a warning is given, that the dataset is already in the database and nothing is added to the database in any case.

Information like `"n_events_generated"` and `"n_files"` are directly queried from [DAS](https://cmsweb.cern.ch/das/). In some rare cases, the information delivered by the underlying DAS tool is different from the one shown on the web page. So you are strongly advised to check, whether the information in the output matches to the DAS query on the web page before you add the dataset to the database.

You can also add multiple datasets matching a DAS pattern:
```bash
python Kappa/Skimming/scripts/DatasetManager.py -i datasets.json --addDatasets "/SUSYGluGluToHToTauTau_M-*_TuneCUETP8M1_13TeV-pythia8/RunIISummer16MiniAODv2-PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6-v1/MINIAODSIM" --globaltag "80X_mcRun2_asymptotic_2016_TrancheIV_v7" --xsec 1.0 --overwrite
```
In this example, several SUSY Higgs datasets with different masses are added to the database. The cross-section is set to the default value 1.0.

# Query and Extend Database Information 
You may also want to extend already existing information in the database or to query datasets with specific properties before you start a skim. The information is stored in form of a .json dictionary for each dataset. So the database is nothing else than one big dictionary containing dataset dictionaries, allowing the usual dictionary manipulations used very often in python.

**There are the following functionalities to extend or to change the existing information on one or more datasets:**

`--addentry`: With this option you can add a new entry like `"xsec"` or `"globalTag"` with the corresponding value to existing datasets or change the value of an already existing entry of one or more datasets.

`--addtag`: This option can be used to add additional information on the datasets that is analysis dependent, e.g. a `"Moriond17"` tag. It's up to the user to define a meaningful tag.

`--addtagvalues`: If a tag is already there, e.g. `"Moriond17"`, then a list of tag values can be added to it to add even more specific information: A skim for which analysis is this (e.g. `"Skim_MSSM"` or `"Skim_Base"`)? What kind of dataset is this (e.g. `"MC_Summer16"` or `"MC_Spring16"`)? And so on. The definition of the tag and the corresponding tagvalues is free, so it can also be used to specify who from the analysis group skims the sample, if more than one person should do this. One side-remark: this option should be used together with `"--addtag"`.

These user defined tags and tagvalues can help later to query the right datasets for a skim. If you intend to make changes only for one specific dataset, it is equally fine just to make the changes directly in the database file. The options above should help in case changes to several datasets should be made.

**There are three possibilities to query the information on datasets:**

`--nicks`: This option can be used to query the dataset nicknames in the database that match the regular expression given to this option, e.g.`"DY.*JetsToLL.*RunIISummer16"` would deliver all Drell-Yan + jets samples from the RunIISummer16 campaign.

`--query`: This option can be used to query the several properties of datasets, e.g. a query with `'{"scenario" : "PUMoriond17", "process" : "W.*JetsToLNu"}'` as argument would deliver all W + jets datasets with the Moriond17 pile-up scenario.

`--tag` and `--tagvalues`: These two options can be used to search for user defined tags and tagvalues. For now, if you define a list of tagvalues, e.g. `"MC_Summer16,Skim_Base"`, only one of the list elements must be fulfilled. So a list is actually interpreted with logical OR's. This can be upgraded to combinations of OR's and AND's if desired. 

Up to now you know how to query the desired datasets. In order to print the desired information on the queried datasets, you can use the following options:

`--print`: A boolean, whether a print-out is desired or not. If `--printkeys` is not specified, then the nick and the corresponding DAS name are printed out.

`--printkeys`: With this option you can specify the properties of a dataset which should be printed out besides the nick, e.g. `"xsec,globalTag,campaign"`

In the following, some examples are provided which combine the usage of the presented options of the dataset manager.

##Example 1##
```bash
python Kappa/Skimming/scripts/DatasetManager.py -i datasets.json --nicks "WJetsToLNu.*RunIISummer16" --addentry '{"globalTag" : "80X_mcRun2_asymptotic_2016_TrancheIV_v6"}' --addtag "testTag" --addtagvalues "testTagVal_1,testTagVal_2"
```
In this example the Summer16 W + Jets datasets are queried by their nicknames, their global tag value is changed and additional tags and tagvalues are added. The output reads similarly to:

```bash
Using input database at /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/Kappa/Skimming/data/datasets.json
--------------WARNING--------------
globalTag is already in Dataset.
{globalTag : 80X_mcRun2_asymptotic_2016_TrancheIV_v7} will be overwritten by new entry {globalTag : 80X_mcRun2_asymptotic_2016_TrancheIV_v6}
-----------------------------------
--------------WARNING--------------
globalTag is already in Dataset.
{globalTag : 80X_mcRun2_asymptotic_2016_TrancheIV_v7} will be overwritten by new entry {globalTag : 80X_mcRun2_asymptotic_2016_TrancheIV_v6}
-----------------------------------
--------------WARNING--------------
globalTag is already in Dataset.
{globalTag : 80X_mcRun2_asymptotic_2016_TrancheIV_v7} will be overwritten by new entry {globalTag : 80X_mcRun2_asymptotic_2016_TrancheIV_v6}
-----------------------------------
only NEW:
{
  "WJetsToLNu_RunIISummer16MiniAODv2_PUMoriond17_13TeV_MINIAOD_amcatnlo-pythia8": {
    "globalTag": "80X_mcRun2_asymptotic_2016_TrancheIV_v6", 
    "testTag": [
      "testTagVal_1", 
      "testTagVal_2"
    ]
  }, 
  "WJetsToLNu_RunIISummer16MiniAODv2_PUMoriond17_13TeV_MINIAOD_madgraph-pythia8": {
    "globalTag": "80X_mcRun2_asymptotic_2016_TrancheIV_v6", 
    "testTag": [
      "testTagVal_1", 
      "testTagVal_2"
    ]
  }, 
  "WJetsToLNu_RunIISummer16MiniAODv2_PUMoriond17_13TeV_MINIAOD_madgraph-pythia8_ext2": {
    "globalTag": "80X_mcRun2_asymptotic_2016_TrancheIV_v6", 
    "testTag": [
      "testTagVal_1", 
      "testTagVal_2"
    ]
  }
}
------------------
only OLD:
{
   "WJetsToLNu_RunIISummer16MiniAODv2_PUMoriond17_13TeV_MINIAOD_amcatnlo-pythia8": {
      "globalTag": "80X_mcRun2_asymptotic_2016_TrancheIV_v7"
   }, 
   "WJetsToLNu_RunIISummer16MiniAODv2_PUMoriond17_13TeV_MINIAOD_madgraph-pythia8": {
      "globalTag": "80X_mcRun2_asymptotic_2016_TrancheIV_v7"
   }, 
   "WJetsToLNu_RunIISummer16MiniAODv2_PUMoriond17_13TeV_MINIAOD_madgraph-pythia8_ext2": {
      "globalTag": "80X_mcRun2_asymptotic_2016_TrancheIV_v7"
   }
}
I do not overwrite  /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/Kappa/Skimming/data/datasets.json
```
You are warned, that the globalTag already exists and will be overwritten and the difference between the old and the new datasets are shown at the end. If you intend to keep the changes and add them to the input dataset, don't forget to use `--overwrite`.

##Example 2##
```bash
python Kappa/Skimming/scripts/DatasetManager.py -i datasets.json --query '{"scenario" : "PUMoriond17", "process" : "WJetsToLNu"}' --print --printkeys "dbs,globalTag,xsec"
```
In this example the inclusive W + Jets datasets with the Moriond17 pile-up scenario are queried and for these datasets, the DAS name, the global Tag and the cross-section are printed out. The output reads similarly to:

```bash
Using input database at /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/Kappa/Skimming/data/datasets.json
only NEW:
{}
------------------
only OLD:
{}
WJetsToLNu_RunIISummer16MiniAODv2_PUMoriond17_13TeV_MINIAOD_madgraph-pythia8_ext2
dbs     :       /WJetsToLNu_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIISummer16MiniAODv2-PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6_ext2-v1/MINIAODSIM
---------------------------------------------------------
globalTag       :       80X_mcRun2_asymptotic_2016_TrancheIV_v7
---------------------------------------------------------
xsec    :       61526.7
---------------------------------------------------------
WJetsToLNu_RunIISummer16MiniAODv2_PUMoriond17_13TeV_MINIAOD_amcatnlo-pythia8
dbs     :       /WJetsToLNu_TuneCUETP8M1_13TeV-amcatnloFXFX-pythia8/RunIISummer16MiniAODv2-PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6-v1/MINIAODSIM
---------------------------------------------------------
globalTag       :       80X_mcRun2_asymptotic_2016_TrancheIV_v7
---------------------------------------------------------
xsec    :       61526.7
---------------------------------------------------------
WJetsToLNu_RunIISummer16MiniAODv2_PUMoriond17_13TeV_MINIAOD_madgraph-pythia8
dbs     :       /WJetsToLNu_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIISummer16MiniAODv2-PUMoriond17_80X_mcRun2_asymptotic_2016_TrancheIV_v6-v1/MINIAODSIM
---------------------------------------------------------
globalTag       :       80X_mcRun2_asymptotic_2016_TrancheIV_v7
---------------------------------------------------------
xsec    :       61526.7
---------------------------------------------------------
I do not overwrite  /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/Kappa/Skimming/data/datasets.json
```

# Starting a Skim
Now you are familiar enough with the dataset management, so you are finally able to start a skim. Following preparations should be done:

At first, the tools needed for grid submissions must be prepared. For crab3, source the following working version:

```bash
source /cvmfs/cms.cern.ch/crab3/slc6_amd64_gcc493/cms/crabclient/3.3.1611-comp3/etc/init-light.sh
```
Make sure, that you use a grid-control version, that works for your set-up of the allowed batch-systems. The following grid-control version was tested at KIT and was found to have all needed features:

```bash
git clone https://github.com/janekbechtel/grid-control.git
```
Be sure also to set up the grid-control paths accordingly. The following command assumes, that grid-control is installed in `$CMSSW_BASE/src/`

```bash
export PATH=$PATH:$CMSSW_BASE/src/grid-control:$CMSSW_BASE/src/grid-control/scripts
```
Make sure, that your VOMS proxy is valid (check with `voms-proxy-info`) and initialize it with `voms-proxy-init` if needed. The variable `$X509_USER_PROXY` should be set to the right path.

The path to the basic working directory for all your different skims can be stored in the environment variable `SKIM_WORK_BASE`. If it is not set, the path is chosen depending on the machine you are using. For the ekpbms1 machine at KIT, it's for example `/portal/ekpbms1/home/<your-user-name>/kappa_skim_workdir/`. If you wish to have a different basic working directory, specify `SKIM_WORK_BASE` in your .bashrc. 

In this basic directory, you should create a skimming working directory for the certain skim you want to perform with `mkdir <path-to-your-skimming-workdir>` before starting the Skim Manager. Please choose a meaningful name for this directory to be able to find it later easily, e.g. "MC_Summer16_version_10-01-2017". This directory name is used to save all information relevant for the skim (crab3 task folders, grid-control configs, grid-control workdirs, skim database, ...) and should be passed to the skim manager via the option `-w`. You can pass the name of the directory (`MC_Summer16_version_10-01-2017`) or its full path (`/portal/ekpbms1/home/<your-user-name>/kappa_skim_workdir/MC_Summer16_version_10-01-2017`).

Since you want to skim only a subset of the datasets stored in the main database (used as input database via `-i`), you are strongly advised to choose the appropriate subset with a corresponding query, e.g. a certain tag and a certain tagvalue. As soon as you are sure about your query (test it with the dataset manager first), you can initialize a skim with a command similar to the following:

```bash
 python Kappa/Skimming/higgsTauTau/SkimManager.py -i /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/Kappa/Skimming/data/datasets.json --tag "Moriond17" --tagvalues "MC_Summer16" -w /portal/ekpbms1/home/akhmet/kappa_skim_workdir/MC_Summer16_version_10-01-2017 --init
```
During the skim initialization, crab tasks are created for each dataset with the folder syntax `crab_<dataset_nickname>` in the skimming directory. Additionally, grid-control configs are created in case you want to resubmit some of the tasks in parallel with grid-control (see next chapter). They are put into the `gc_cfg` folder in your skimming directory. After the initialization, the skim status for both crab3 and grid-control is set to `"INIT"`.

The templates for the crab3 and grid-control configs are created by functions defined directly in the skim manager. This decision was made to have everything relevant for skimming in one place. Feel free to adapt the following functions in order to have grid submission configs suitable for your system:

https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/SkimManager.py#L75

https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/SkimManager.py#L233

https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/SkimManager.py#L277

https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/SkimManager.py#L296

As a guideline for crab3 configs, you can read the following twiki:

https://twiki.cern.ch/twiki/bin/view/CMSPublic/CRAB3ConfigurationFile

For grid-control, it is helpful to look into its documentation file:

https://github.com/janekbechtel/grid-control/blob/master/docs/documentation.conf

After the initialization step started with the command above the skim manager checks the status of crab tasks to update it for the individual datasets from `"INIT"` to `"SUBMITTED"`, `"QUEUED"`, `"FAILED"`, `"COMPLETED"` and so on. To check and update the status of the still running crab tasks, just execute the command above with `--init` omitted. As soon as the `"COMPLETED"` status is reached by a dataset task, its status won't be checked any more to speed up the check for the remaining tasks.

If you want to start a skim for a newly added dataset in the main database within the same skim campaign, make first sure, that the dataset fulfils your skim query (in the example above: `--tag "Moriond17" --tagvalues "MC_Summer16"`) and simply rerun the full command above. The grid-control configs of grid-control tasks in status `"INIT"` will be recreated again. If a grid-control working directory is still found for these tasks, you will be asked, whether you want to remove this directory.

##Skim Database

All information relevant during the skim is stored in a database derived from the main database, called `skim_dataset.json`.

Additionally to the information stored in the main database the current skim status is stored for each dataset corresponding to two dictionary keys `"SKIM_STATUS"` for the crab task and `"GCSKIM_STATUS"` for the grid-control task.

Further supplementary information is the dictionary output given by the `crab status` command. From this information the tasks that must be resubmitted are determined, the status delivered by crab is read out and the percentage of jobs done within a crab task is calculated.

You are encouraged to get familiar with the skim database, since you have to make changes in this database by hand in some cases.

#Resubmission Strategies
During a skimming campaign you will find out pretty fast, that almost nothing runs ideally and is finished by the first attempt. But don't give up! There are several strategies to restart the failing jobs and tasks depending on the type of the problems.

##Requested Memory Exceeded
Most frequent and perhaps most annoying error is the famous error 50660 for the crab tasks - that's when your job exceeds the memory that is requested for it on the working node. Such errors mostly point to memory leaks in the code of the running software. The long term solution would be to solve such bugs - but you still want to get your skim done with the current set-up, whatever it costs. Therefore, you keep on resubmitting the failing jobs with a higher memory threshold. Within the skim manager, this can be done as follows:

First, get the latest crab status for running tasks: 

```bash
 python Kappa/Skimming/higgsTauTau/SkimManager.py -i /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/Kappa/Skimming/data/datasets.json --tag "Moriond17" --tagvalues "MC_Summer16" -w /portal/ekpbms1/home/akhmet/kappa_skim_workdir/MC_Summer16_version_10-01-2017/
```
After this, you resubmit the crab tasks which have failed jobs, increasing thereby the maximum memory given in MB:

```bash
 python Kappa/Skimming/higgsTauTau/SkimManager.py -i /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/Kappa/Skimming/data/datasets.json --tag "Moriond17" --tagvalues "MC_Summer16" -w /portal/ekpbms1/home/akhmet/kappa_skim_workdir/MC_Summer16_version_10-01-2017/ --resubmit-with-options '{"maxmemory" : "6000"}'
```

Jobs with up to 10000 MB maximum memory still got slots where they can run with crab, so feel free to push the threshold further via trial and error and document the bigger threshold here in case of a success. As you can see, this is far above the guaranteed threshold of 2500 MB, which is taken as default in the skim [configuration](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/SkimManager.py#L287).

##Requested Walltime Exceeded
The next possible standard error is that the processing of a jobs takes too long and the job is then aborted. This can happen if you have big input files and slow worker nodes for such a job. Just proceed a before - first status update, then crab resubmission - with changed options `--resubmit-with-options '{"maxjobruntime" : "1440"}'`. This corresponds to 24 hours, a reasonable walltime which is bigger than the default value.

##Bad Sites
Sometimes, also the sites you send your jobs to can have a bad day, for example because they're overloaded. You can blacklist these sites for this period of time with a corresponding option for the resubmission, e.g. `--resubmit-with-options '{"siteblacklist" : "T3_FR_IPNL,T3_US_UCR,T2_BR_SPRACE,T1_RU_*,T2_RU_*,T3_US_UMiss"}'`. If you find out, that a site is **permanently** bad, feel free to add it to the default [blacklist](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/SkimManager.py#L289) in order to profit from this in future skimming campaigns. To have an overview over the failing jobs on such sites, search for your crab tasks on the [task monitoring](http://dashb-cms-job.cern.ch/dashboard/templates/task-analysis/#user=default&refresh=0&table=Mains&p=1&records=25&activemenu=2&pattern=&task=&from=&till=&timerange=lastWeek) website.

All crab resubmit options discussed so far are processed as a dictionary and therefore you can combine them. For example you want to increase both the memory and the walltime thresholds for the next resubmission. Then use: `--resubmit-with-options '{"maxmemory" : "6000", "maxjobruntime" : "1440"}'`.

##Resubmission with grid-control
Sometimes you have to resubmit a crab task very often. Then you can think about a resubmit of the still running tasks with grid-control, that will run in parallel. To prepare the grid-control resubmission, execute the following command:

```bash
 python Kappa/Skimming/higgsTauTau/SkimManager.py -i /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/Kappa/Skimming/data/datasets.json --tag "Moriond17" --tagvalues "MC_Summer16" -w /portal/ekpbms1/home/akhmet/kappa_skim_workdir/MC_Summer16_version_10-01-2017/ --resubmit-with-gc
```
A shell script named `while.sh` will be created in your current directory, which runs grid-control for all tasks to be submitted in a while loop. This loop can be interrupted by removing `.lock` file from the directory, where `while.sh` is executed. Using this shell script allows you to monitor several grid-control tasks in one bash shell.

If you open the `while.sh` script you can see which configs are currently running. It's intended, that the individual grid-control configs are modified and maintained manually to improve the submission to the batch system you use. You are advised to changed the low default value of the `in flight` option from 50 to a desired value in case your batch system and the storage site you use allow this. The management of the individual grid-control tasks is left to the user, so please get familiar with useful grid-control commands and configurations. Similarly to the crab tasks, you can change the memory and the wall time in the config and then resubmit the failing jobs for example via the `--reset FAILED` option of the grid-control executable. To be on the safe side, stop right before this the `while.sh` shell script. 

To update the status of the grid-control tasks in the skim database you can perform the following command:

```bash
 python Kappa/Skimming/higgsTauTau/SkimManager.py -i /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/Kappa/Skimming/data/datasets.json --tag "Moriond17" --tagvalues "MC_Summer16" -w /portal/ekpbms1/home/akhmet/kappa_skim_workdir/MC_Summer16_version_10-01-2017/ --status-gc
```
After a status update you may have some grid-control tasks, which are completed. Then you can stop the `while.sh` script, rerun the grid-control resubmission command and update in that way the `while.sh` script, which then will have a reduced amount of grid-control tasks left. Then restart the script and you will notice, that the successfully finished tasks aren't monitored anymore.

# Creation of File-lists
If a complete task on a dataset is completed, you may start with the creation of a file-list for this dataset, which contains the paths to the outputs of the jobs which are written to a storage element which you have configured for your tasks. The default storage element is the dCache of `T2_DE_DESY` and the output files are accessed for this site via the dcap protocol. The way a storage element of a certain site should be accessed can be configured [here](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/SkimManager.py#L30-L33).

For crab tasks, the paths are obtained from the output of the `crab getoutput` tool. The main advantage is that the retrieval of the file-list is independent of the storage element site and you are not limited to have a working directory on the NAF and to a certain folder structure to create file-lists. The main disadvantage: it lasts quite long for one task to retrieve the information depending how overloaded the crab server is. But since you usually create a file-list for a task only once, this is not a major problem. 

For grid-control tasks, the information on the output files is retrieved from the `job.info` files. First it is checked, whether all jobs are successfully completed by counting the number of jobs with a zero exit code. If this matches the number of started jobs, then a file-list creation is initiated. To create the file-lists you should be on the machine, where you started the skim. Again no limitations on the folder structure are needed.

For now, you receive always at first the crab file-list and only for the case, that the corresponding grid-control task was completed before the crab task, a grid-control file-list is created. To perform the list creation, execute the following command:

```bash
 python Kappa/Skimming/higgsTauTau/SkimManager.py -i /portal/ekpbms1/home/akhmet/workdir/CMSSW_8_0_25/src/Kappa/Skimming/data/datasets.json --tag "Moriond17" --tagvalues "MC_Summer16" -w /portal/ekpbms1/home/akhmet/kappa_skim_workdir/MC_Summer16_version_10-01-2017/ --create-filelist
```

After a file-list is created for a certain dataset, the status of the task (grid-control or crab) is set to `"LISTED"`. This dataset is then excluded from a repeated file-list creation. In case you want to create a file-list from scratch, just use the option `--reset-filelist` just before executing the command above.

All file-lists are copied to the following folder:

`$CMSSW_BASE/src/Kappa/Skimming/data/<name-of-your-skim-directory>` 

After the skim is completely finished, you can copy the folder with the file-lists into the KITHiggsToTauTau repository with a changed folder name and structure if you wish. Choose there meaningful names! The main folder for the file-lists in this repository reads:

`$CMSSW_BASE/src/HiggsAnalysis/KITHiggsToTauTau/data/Samples/`

Then you can update or add new "recent" symlinks to you file-lists by importing them with the following command:

```bash
cd $CMSSW_BASE/src/HiggsAnalysis/KITHiggsToTauTau/data/Samples/
createInputFilelists.py --if 2017/ -s . -d "19.01.2017"
cd -
```
In this example, for all file-lists contained in the folder 2017 symlinks are created or updated in case they already exist. The options `-s` and `-d` are used here only as dummy options, the import option is `--if`.

If you wish, you can also create a collection file, where the various file-lists needed for a certain analysis, e.g. SM HTT, are listed.

Now everything is ready for an Artus run. 

# Summary for the Skim Manager
At the end of this tutorial a summary diagram is presented for the skim manager. Enjoy it ;)

![Skim Manager Workflow](plots/SkimManagerWorkflow.png)
