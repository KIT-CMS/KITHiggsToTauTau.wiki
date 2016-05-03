# Checkout Recipe

## CMSSW_7_6_3

Checkout the recommended version of CMSSW and all packages that are needed for compiling and executing the skim.
```bash
wget https://raw.githubusercontent.com/KappaAnalysis/Kappa/CMSSW_7_6_X/Skimming/scripts/checkoutCmssw76xPackagesForSkimming.py
chmod u+x checkoutCmssw76xPackagesForSkimming.py

export SCRAM_ARCH=slc6_amd64_gcc493
export VO_CMS_SW_DIR=/cvmfs/cms.cern.ch
source $VO_CMS_SW_DIR/cmsset_default.sh

scramv1 project CMSSW CMSSW_7_6_3
cd CMSSW_7_6_3/src
eval `scramv1 runtime -sh`

./checkoutCmssw76xPackagesForSkimming.py

scram b [-j 8]
```

In some cases thet script `./checkoutCmssw76xPackagesForSkimming.py` fails, when it is called for the first time. Then just call it once again. Choose the defauls provided when you are asked for input.