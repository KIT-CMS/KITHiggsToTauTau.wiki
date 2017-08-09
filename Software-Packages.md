This analysis package relies on other frameworks and repositories which are listed below.
Note that these git operations are already done automatically if you are setting up everything from scratch using the checkout recipe, as documented [here](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Analysis#checkout-recipe). This section is therefore more like a general reference.

### Kappa
```bash
git clone https://github.com/KappaAnalysis/Kappa.git
```
### KappaTools
```bash
git clone https://github.com/KappaAnalysis/KappaTools.git
```
###Artus (and HarryPlotter)
```bash
git clone https://github.com/artus-analysis/Artus.git
```

### KITHiggsToTauTau

The C++ part of the Higgs analysis is based on [Artus](https://github.com/artus-analysis/Artus/tree/master/Core), more precisely on the specialisation in form of [KappaAnalysis](https://github.com/artus-analysis/Artus/tree/master/KappaAnalysis). This Higgs repository contains analysis-specific code, whereas more general code, that can in principle be share among different analyses, is put into the Artus repository.
