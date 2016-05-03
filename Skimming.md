# Checkout Recipe

## CMSSW_7_6_3

```bash
wget https://raw.githubusercontent.com/KappaAnalysis/Kappa/CMSSW_7_6_X/Skimming/scripts/checkoutCmssw76xPackagesForSkimming.py
chmod u+x checkoutCmssw76xPackagesForSkimming.py

export SCRAM_ARCH=slc6_amd64_gcc493
export VO_CMS_SW_DIR=/cvmfs/cms.cern.ch
source $VO_CMS_SW_DIR/cmsset_default.sh

scramv1 project CMSSW CMSSW_7_6_3
cd CMSSW_7_6_3/src
eval `scramv1 runtime -sh`

./checkoutCmssw76xPackagesForSkimming.py # maybe you need to call this twice if you get error in the first apporach

scram b [-j 8]
```