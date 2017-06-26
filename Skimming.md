# Checkout Recipe

Checkout the recommended version of CMSSW and all packages that are needed for compiling and executing the skim.

It is recommended to first create a suitable directory and change to this directory before you checkout CMSSW in this directory. This should be a place where you can collect more versions for furture skims.

In some cases the checkout scripts fail, when it is called for the first time. Then just call it once again. Choose the defauls provided when you are asked for input.

## CMSSW_7_6_3

```bash
wget https://raw.githubusercontent.com/KappaAnalysis/Kappa/master/Skimming/scripts/checkoutCmssw76xPackagesForSkimming.sh
source checkoutCmssw76xPackagesForSkimming.sh
```


## CMSSW_8_0_26_patch1

```bash
wget https://raw.githubusercontent.com/KappaAnalysis/Kappa/master/Skimming/scripts/checkoutCmssw80xPackagesForSkimming.sh
source checkoutCmssw80xPackagesForSkimming.sh
```