# Checkout Recipe

```
export VO_CMS_SW_DIR=/cvmfs/cms.cern.ch
source $VO_CMS_SW_DIR/cmsset_default.sh

# set up CMSSW release area
cmsrel CMSSW_7_1_5; cd CMSSW_7_1_5/src # slc6 # Combine requires this version
cmsenv

# JEC
git cms-addpkg CondFormats/JetMETObjects

# checkout needed Kappa, Kappatools and Artus package. Mind that for certain skims, you need exactly the Kappa git tag that has been used for the production

# From Kappa, only the DataFormats are needed
git clone https://github.com/KappaAnalysis/Kappa.git -b dictchanges
cd Kappa
echo docs/ >> .git/info/sparse-checkout
echo DataFormats/ >> .git/info/sparse-checkout
git config core.sparsecheckout true
git read-tree -mu HEAD
cd $CMSSW_BASE/src
make -C Kappa/DataFormats/test/ -j 8

git clone https://github.com/KappaAnalysis/KappaTools.git 
make -C KappaTools # -b Kappa_1_0_6

git clone https://github.com/artus-analysis/Artus.git # -b Kappa_1_0_6

# checkout KITHiggsToTauTau CMSSW analysis package
git clone https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau HiggsAnalysis/KITHiggsToTauTau # -b Kappa_1_0_6

# install TauSpinner
git clone https://github.com/rfriese/TauSpinnerSetup
python TauSpinnerSetup/checkoutPackagesForTauSpinner.py --tauolaversion=1.1.4

# set up the environment variables and activate the pre-commit hooks 
source HiggsAnalysis/KITHiggsToTauTau/scripts/ini_KITHiggsToTauTauAnalysis.sh

# this directory creates problems in the first compilation
rm -r HiggsAnalysis/KITHiggsToTauTau/data/ArtusOutputs

scram b python
python HiggsAnalysis/KITHiggsToTauTau/scripts/kitHiggsTauTauTauCheckoutPackages.py

scram b -j 4

cd HiggsAnalysis/KITHiggsToTauTau
git checkout -- data/ArtusOutputs
cd -
```
