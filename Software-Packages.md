Software dependencies. Note that these git operations are already done automatically if you are using the checkout script, therefore this section has to be seen more as a general reference.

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
