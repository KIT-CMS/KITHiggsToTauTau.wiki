# Checkout Recipe

Checkout the recommended version of CMSSW and all packages that are needed for compiling and executing the analysis. The script also compiles everything properly.

```bash
wget https://raw.githubusercontent.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/master/scripts/checkout_packages.sh
source checkout_packages.sh
```

This recipe exits and logs out from the current shell if an error occurs. If this is not wanted, remove [this line](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/scripts/checkout_packages.sh#L2).


# Regular Analysis Setups

In every new shell, CMSSW needs to be setup up and also some settings for the analysis need to be declared.

```bash
export VO_CMS_SW_DIR=/cvmfs/cms.cern.ch
source $VO_CMS_SW_DIR/cmsset_default.sh

cd <path/to/CMSSW_X_Y_Z>/src/
cmsenv

source ${CMSSW_BASE}/src/HiggsAnalysis/KITHiggsToTauTau/scripts/ini_KITHiggsToTauTauAnalysis.sh
```

It is recommended to put this into a dedicated function/alias in the `~/.bashrc` or `~/.bash_profile` file.

# Running Artus
Have a look at the "Running Artus" tutorial [here](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Running-Artus).

# SVFit
Have a look at the "SVFit tools" tutorial [here](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/SVFit-tools).