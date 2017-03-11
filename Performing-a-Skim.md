# Introduction
The following code fragments are meant as examples. All scripts offer meaningfull help via `-h/--help` (or sometimes without arguments). Checkout recipe for skimming can be found under [Skimming](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Skimming) section.

First, examples are given how to test the skimming configuration on single files of data and MC samples. These examples can be run locally in your working directory. This is useful, since you can figure out this way, whether the skim will run properly. After this, you will learn how to manage existing and new datasets needed for your analysis. The relevant information on these datasets is stored in a database. Finally, instructions are given for a large-scale skim, since an analysis might need about 100 different datasets as input. These skims must be performed with grid-submission tools to be able to run the same task on several files in parallel.

# New Datasets

If you want to skim a new dataset, use [registerDataset.py](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/scripts/registerDataset.py) from the Kappa repository. This script requires a valid VOMS proxy. It autmatically retrieves meta information of each sample, e.g. the number of generated events.

```bash
registerDataset.py -s /DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIISpring16MiniAODv1-PUSpring16_80X_mcRun2_asymptotic_2016_v3-v1/MINIAODSIM
```
This way a new dict instance will be added to [Kappa/Skimming/data/datasets.json](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/data/datasets.json). This instance will be printed on the screen followed by the nickname.

Because this can not be fetched automatically from a database, in case of adding the MC dataset run addXSec.py manually under Kappa/Skimming/scripts:
```bash
./addXSec.py -s /DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/RunIISpring16MiniAODv1-PUSpring16_80X_mcRun2_asymptotic_2016_v3-v1/MINIAODSIM -x 1234.5
```

*Please check datasets.json carefully afterwards and commit it.*

Sample lists are automatically produced by [Kappa/Skimming/scripts/createHiggsFilelists.py](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/scripts/createHiggsFilelists.py). This macro is set up using a set of queries defined in the datasets files like [Skimming/python/datasets2016_Spring16.py](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/python/datasets2016_Spring16.py) that serve as queries with regex-funcionality. Each dictionary entry is a query that results in a file lists.

*Please check carefully afterwards that modified are only the .conf files you've had intend to modify.*

in [crabConfig.py](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/crabConfig.py#L77) collections of sample lists are read in. You do not have to use the read_grid_control_includes function but can also specify any nick name by hand.
```python
nicknames = read_grid_control_includes(["samples/13TeV/..."])
```


The resulting changes in all files should be committed.

Official datasets are found in [DAS](https://cmsweb.cern.ch/das/), e.g. [dataset=/*HToTauTau_M*_13TeV_powheg_pythia8/RunIIFall15MiniAODv2*/MINIAODSIM](https://cmsweb.cern.ch/das/request?view=list&limit=50&instance=prod%2Fglobal&input=dataset%3D%2F*HToTauTau_M*_13TeV_powheg_pythia8%2FRunIIFall15MiniAODv2*%2FMINIAODSIM).

# Interative Running of a Kappa Skim

Before submitting large numbers of grid jobs and during development phases, you can/should check your skim interactively. The python configuration for `cmsRun` is found in [Kappa/Skimming/higgsTauTau/kSkimming_run2_cfg.py](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/kSkimming_run2_cfg.py). It is steared by [program arguments](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/kSkimming_run2_cfg.py#L32-L42) such that it called via
```bash
cd $CMSSW_BASE/src/Kappa/Skimming/higgsTauTau/
cmsRun kSkimming_run2_cfg.py [<argument1>=<value1> <argument2>=<value2> ...]
```
> ## Example: skimming of one file of a di-muon data sample
> ```bash
> cd $CMSSW_BASE/src/Kappa/Skimming/higgsTauTau/
> cmsRun kSkimming_run2_cfg.py \
> testfile=root://xrootd.unl.edu//store/data/Run2015C_25ns/DoubleMuon/MINIAOD/16Dec2015-v1/20000/081A3AE2-ABB5-E511-9A0D-7845C4FC368C.root \
> nickname=DoubleMuon_Run2015C25ns_16Dec2015v1_13TeV_MINIAOD \
> globalTag=76X_dataRun2_16Dec2015_v0
> ```
> A (xrootd) path to a testfile for a given sample you find by [searching the sample in DAS](https://cmsweb.cern.ch/das/request?view=list&limit=50&instance=prod%2Fglobal&input=dataset%3D%2FDoubleMuon%2FRun2015C_25ns-16Dec2015-v1%2FMINIAOD), [clicking on *Files*](https://cmsweb.cern.ch/das/request?input=file%20dataset%3D/DoubleMuon/Run2015C_25ns-16Dec2015-v1/MINIAOD&instance=prod/global&idx=0&limit=10) and then [clicking on *Download*](https://cmsweb.cern.ch/das/download?lfn=/store/data/Run2015C_25ns/DoubleMuon/MINIAOD/16Dec2015-v1/20000/081A3AE2-ABB5-E511-9A0D-7845C4FC368C.root).
> 
> The nickname can be looked up in [Kappa/Skimming/higgsTauTau/samples/13TeV](https://github.com/KappaAnalysis/Kappa/tree/master/Skimming/higgsTauTau/samples/13TeV) and is essential for the steering of the skim (see also the section [New Datasets](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Performing-a-Skim#new-datasets)).
> 
> The global tag is different for simulation and data. The most recently used versions can be looked up in [Kappa/Skimming/higgsTauTau/crabConfig.py](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/crabConfig.py#L95). A complete list of global tags is found in the [SWGuideFrontierConditions TWiki](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideFrontierConditions).

> ## Example: skimming of one file of a DY MC sample
> ### miniAOD, Fall15:
> ```bash
> cd $CMSSW_BASE/src/Kappa/Skimming/higgsTauTau/
> cmsRun kSkimming_run2_cfg.py \
> testfile=root://cms-xrd-global.cern.ch//store/mc/RunIIFall15MiniAODv2/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/MINIAODSIM/PU25nsData2015v1_76X_mcRun2_asymptotic_v12_ext1-v1/10000/004544CB-6DD8-E511-97E4-0026189438F6.root \
> nickname=DYJetsToLLM50_RunIIFall15MiniAODv2_PU25nsData2015v1_13TeV_MINIAOD_madgraph-pythia8 \
> globalTag=76X_mcRun2_asymptotic_RunIIFall15DR76_v1
> ```
> 
> ### miniAOD, Spring16:
> ```bash
> cd $CMSSW_BASE/src/Kappa/Skimming/higgsTauTau/
> cmsRun kSkimming_run2_cfg.py \
> testfile=root://cms-xrd-global.cern.ch//store/mc/RunIISpring16MiniAODv2/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-madgraphMLM-pythia8/MINIAODSIM/PUSpring16_80X_mcRun2_asymptotic_2016_miniAODv2_v0_ext1-v1/00000/00F0B3DC-211B-E611-A6A0-001E67248A39.root \
> nickname=DYJetsToLLM50_RunIISpring16MiniAODv2_PUSpring16_13TeV_MINIAOD_madgraph-pythia8_ext1 \
> globalTag=80X_mcRun2_asymptotic_2016_miniAODv2_v1
> ```
> 
> ### AOD, Fall15 (currently does not work):
> ```bash
> cd $CMSSW_BASE/src/Kappa/Skimming/higgsTauTau/
> cmsRun kSkimming_run2_cfg.py \
> testfile=root://cms-xrd-global.cern.ch//store/mc/RunIIFall15DR76/DYJetsToLL_M-50_TuneCUETP8M1_13TeV-> madgraphMLM-pythia8/AODSIM/PU25nsData2015v1_76X_mcRun2_asymptotic_v12_ext1-v1/00000/0028065C-C4CE-E511-A94B-0025905A48F2.root \
> nickname=DYJetsToLLM50_RunIIFall15DR76_PU25nsData2015v1_13TeV_AOD_madgraph-pythia8 \
> globalTag=76X_mcRun2_asymptotic_RunIIFall15DR76_v1

In most cases, the output of this step is a file named `kappaTuple.root` in the current directory. It can be used as an input for the Artus step, e.g.
```bash
HiggsToTauTauAnalysis.py -i <path/to/kappaTuple.root> --nick <nickname> ...
```
It is essential to specify `--nick` here, as the nickname will not be found, because it is by default parsed from the filename, and a wrong Artus configuration might be picked up. Also note, that the executable `HiggsToTauTauAnalysis.py` is not available in the [skimming setup](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Skimming). Make sure, that you use the same Kappa version in the [analysis setup](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Analysis), that you used for producing the skim `kappaTuple.root` and that it is correctly compiled (using `make -BC $CMSSW_BASE/src/Kappa/Dataformats/test`).

## Trouble-shooting

TODO

# Skimming with CRAB3

The samples to be skimmed are defined in the following line in [Kappa/Skimming/higgsTauTau/crabConfig.py](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/higgsTauTau/crabConfig.py#L75)
```python
nicknames = read_grid_control_includes(["samples/13TeV/..."])
```

To submit your jobs, do the commands listed in the block below. Be aware that sourcing should be done only when you want to run crab, because after this, some other commands (like some git commands) do not work in the same terminal. The script is prepared for being run on the NAF.
```bash
source /cvmfs/cms.cern.ch/crab3/crab.sh
cd $CMSSW_BASE/src/Kappa/Skimming/higgsTauTau/
python crabConfig.py submit
```
 If you want to run it elsewhere, you should adjust the paths in crabConfig.py starting with `/nfs/dust/cms/user/` as prepared in [this commit](https://github.com/KappaAnalysis/Kappa/commit/7a2c1a1b06c5fc5cbdeeffe8e63fd49b0648cfa6) for running in Aachen.

The outputs should be written in your personal DESY dCache directory
```bash
srm://dcache-se-cms.desy.de:8443/srm/managerv2?SFN=/pnfs/desy.de/cms/tier2/store/user/$USER/higgs-kit/skimming/<date>...
```
Normally, there is no reason to change this location. This location has the advantage, that you can access it easily from the NAF, where `/pnfs` is mounted. Additionally, most Artus jobs to process these outputs here are run on the NAF, which ensures the fastes way to read these files.

After your jobs are created, you can monitor them using `crab status` or use the [Task Monitoring website](http://dashb-cms-job.cern.ch/dashboard/templates/task-analysis), where you need to search for your name.

There is also a script [checkOnCrabJobs.py](https://github.com/KappaAnalysis/Kappa/blob/master/Skimming/scripts/checkOnCrabJobs.py) available for ease-of-use when performing a skim of many samples. This script outputs the number of submitted, failed and completed jobs as well as jobs with status codes that the script can currently not understand (other). It can also automatically resubmit failed jobs using specific options (e.g., `--maxmemory 6000`) if desired.

## Useful information
- [CRAB3 Tutorial](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookCRAB3Tutorial)
- [JobExitCodes](https://twiki.cern.ch/twiki/bin/view/CMSPublic/JobExitCodes)

## Trouble-shooting

CRAB writes log output to the same place as the ROOT output files (which is different compared to Grid-Control). You should log in to the NAF (see [Getting Started - Accounts](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Getting-Started#accounts) and [Bash and SSH](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Bash-and-SSH)) and digest the log files there. The most convenient way might be to use the midnight commander.
```bash
cd /pnfs/desy.de/cms/tier2/store/user/$USER/higgs-kit/skimming/<date>...
mc
```

Note: Since for submitting the crab jobs you may have set the CERN username, here `$USER` should be again your CERN username. If your NAF username and CERN username are different, you have to manually substitute $USER (= NAF username) with your CERN username in the line above.

The directories containing the ROOT outputs also contain a sub-directory called `failed` in case jobs of the given sample are failed. Inside the corresponding `log` directory you find three log files, that might give you a hint to possible problems.

In cases just few of many similar jobs fail or the log files indicate a reason, that is most probably due to a problem at the site, where the job has been processed, e.g. input file could not be read, problems with finding the CMSSW software or problems with writing out the results, the failed jobs can simply be resubmitted.
```bash
crab resubmit </nfs/dust/cms/user/$USER/kappa/crab_kappa_skim-<date>/<subdir>> [--siteblacklist=...]
```
In many cases, CRAB does a limited number of automatic attempts do resubmit jobs. Blacklisting sites is useful in case jobs are constantly sent to sites that are known to have problems.

### Jobs keep failing after resubmission

One of the reasons can be due to Error 50660: 'Not retrying job due to excessive memory use (job automatically killed on the worker node)'.

If this is the case, try to resubmit your jobs with the option `--maxmemory 4500` if you use crab command, or
```bash
checkOnCrabJob.py --dir <path-to-dir> --resubmit --resubmit-args "--maxmemory 4500"
```

If after N resubmissions, your jobs continue anyway to fail, try to check one of the following cases (see sections belows), before restart the task completely from scratch (i.e. submit all the jobs, failed and finished).


### Jobs keep failing: number of jobs greater than number of files on DAS

Sometimes it happens that one or more files of a given dataset are somehow _missing_ from DAS (not clear why this happens) and you will notice something like:

> number of files on DAS for a specific dataset = N

> number of jobs in the corresponding crab task = M

> with M > N (assuming 1 job/file, otherwise it's just algebra...)

Then, in such a case, if the number of jobs that keep failing is M-N, then those jobs don't find the file that they are supposed to open (in this case, indeed, no cmsRun_X.log is created).


### Long tasks

For very long tasks (high number of jobs), the probability that some Grid nodes have problems in the time all the jobs complete is very high (unscheduled downtime, for example). If you are very unlucky, the Grid scheduler can mess up with the status of your jobs. One symptom is given by running `crab status -d path-to/crab_taskX --long` and you get `Error in retrieving task status`. This can sometimes happen and, if there are no serious problems, this command should work after few minutes. If it doesn't, a good option is to create a Recovery task (see next section).



### Recovery task

Let's say you have a task, e.g. `taskA`, in which out of 478 total number of jobs, 436 finished and 42 keep failing (or are stuck in idle state). If `crab resubmit` (or `crab kill` and then `crab resubmit`, in case of idle state) does not work anymore, the best solution is creating a recovery task ([Twiki:Recovery_task](https://twiki.cern.ch/twiki/bin/view/CMSPublic/CRAB3FAQ#Recovery_task)). In this way, you create a new task, in which you run only the unfinished jobs of `taskA`.

In order to create the recovery task, do the following:

* First of all, you need to get the list of lumi sections of the dataset (`inputDatasetLumis.json`) and the list of lumi sections already processed (`processedLumis.json`). These two files are created by `crab report`:

```bash
crab report -d path-to/crab_taskA
```

and they are saved in the folder `path-to/crab_taskA/results/`.

* Then, you need to create the list of missing lumi sections (`missingLumis.json`), that is basically the diff between `inputDatasetLumis.json` and `processedLumis.json`. In principle, `crab report` should provide you a `lumiToProcess.json` (or `notFinished.json` if you use the option `--recovery notFinished`), but sometimes this doesn't work. In this case, you can just use the script `findMissingLumis.py` (in `Kappa/Skimming/scripts`):

```bash
findMissingLumis.json -d path-to/crab_taskA
```

The script creates the `missingLumis.json` and saves it in `path-to/crab_taskA/results`.

* Next step is to modify `crabConfig.py` in order to run over the missing lumi sections of `taskA`: you need to set the nickname of `taskA` (in order to run only over this dataset):

```bash
nicknames = ['nickname_of_taskA']
```

and uncomment (and set the correct path) the following line:

```bash
config.Data.lumiMask = 'path-to/crab_taskA/results/missingLumis.json'
```

in order to run only over the missing lumi sections.

* The last step is run `python crabConfig.py submit`.

When you will check the status of `taskA`, you will see that the number of jobs created is the number of unfinished jobs from `taskA` (42, in the beginning example).

When later you will create the dataset lists for Artus (using `createInputFilelists.py`), you need to remember to run it with the option `--no-strict-checking`, since your `taskA` is now split in two folders.

**Note**: it's better to have the `taskA` and its corresponding recovery task in two different crab folders, to avoid any unwanted overwriting (the job id is reset in the recovery task: this means that `jobid=1` in the recovery task could not correspond to `jobid=1` in the original `taskA`). If you create the recovery task in a different day from the first crab submission, you don't have to worry about (the crab folder is in the form `80X_crab_YYYY_MM_DD`, and therefore the recovery task will automatically be in a new crab folder). Otherwise, you can either rename the crab folder (in order to have `80X_crab_YYYY_MM_DD_old` and `80X_crab_YYYY_MM_DD`), or modify `config.General.requestName` in `crabConfig.py` (in order to have `nickname_taskA` and `nickname_taskA_recovery`, but this could create problems in running `createInputFilelists.py`).









# Preparations for Running Artus on new Skims

## Creating Filelists

File lists for Artus need to be created by [createInputFilelists.py](https://github.com/artus-analysis/Artus/blob/master/Configuration/scripts/createInputFilelists.py)
```bash
createInputFilelists.py -s /pnfs/desy.de/cms/tier2/store/user/tmuller/higgs-kit/skimming/<date>_<campaign> -d <date> [-r]
```
These filelists simply running over multiple files with Artus as it is not possible to use paths containing wildcards for dCache filesystems. We keep lists for various skimming compaigns indicated by the date (see option `-d`) in order to be able to compare them. Normally, we use the symlinks ending with `*_recent.txt`, that are created with the `-r` option. These (`*_sample_*.txt`) files we usually put in collections `*_collection_*_recent.txt`, that collect different samples (and collections) that we often process together. In case you are sure that your outputs are the most recent ones to be used by the group, create also these symlinks with the `-r` option. The resulting filelists need to be committed. As soon as they are committed, the skim is accessible to everybody.

## Numbers of Generated Events

In case not all skims of a MC sample have been skimmed succesfully, you can manually check how many have been processed with [getNumberOfGeneratedEvents.py](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/scripts/getNumberOfGeneratedEvents.py). Example usage:

```bash
getNumberOfGeneratedEvents.py /pnfs/desy.de/cms/tier2/store/user/<USERNAME>/higgs-kit/skimming/<CAMPAIGN>/<SAMPLE-YOU-ARE-INTERESTED-IN>/*/*/*/*.root
```

Depending on the amount of files this may take a while.

## NLO Generator Weights

When using NLO samples, the proper normalization has to be applied. This can be done with [getGeneratorWeight.py](https://github.com/artus-analysis/Artus/blob/Kappa_2_1/KappaAnalysis/scripts/getGeneratorWeight.py). Do e.g.

```bash
for folder in /pnfs/desy.de/cms/tier2/store/user/$USER/higgs-kit/skimming/<date>/*; \
do \
	getGeneratorWeight.py $folder/*/*/*/*.root; \
done
```
to update all entries in the Kappa database. Remember to commit your changes afterwards.

## Jet Energy Correction Paramters

JEC parameters can be downloaded using [getJecParameters.py](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/scripts/getJecParameters.py):

```bash
getJecParameters.py
```

The retrieved files have to be configured in Artus.

## Pile-up Weights

Pile-up weights are determined using [puWeightCalc.py](https://github.com/artus-analysis/Artus/blob/master/KappaAnalysis/scripts/puWeightCalc.py):

```bash
puWeightCalc.py -h
```

## Cross Sections

TODO