# SM Higgs to TauTau Analysis

This gives an overview about the tasks to be done for the Standard Model Higgs to tautau analysis to be ready for summer. If you want to contribute, please inform the mailing list or Alexander and Raphael about it and keep everyone up to date.

## Contacts
- Paper editors: Emmanuel Perez and Andrew Gilbert
- Responsible for Aachen/KIT: Alexander Nehrkorn and Raphael Friese
- Skype group: KIT Higgs Chat
- Mailing list: kit-higgs at lists.kit.edu

## Tasks and studies to be performed

### Selection
- study di-tau selection concerning
  - isolation
  - mt cut(s) (see also W+Jets)

### Background Estimation
- Z->tautau: See Lucia's presentation next week for a method to estimate Z->tautau background using Z->mumu events without embedding
- W+Jets: Check in makePlots already implemented sideband region W normalization method, especially with categorization
- ttbar: Check normalization with provided script
- QCD
  - Estimate a method that also works on categories with few events in it
  - derive OS/SS scale factors, probably category-dependent
- Dibosons, EWK W+Z samples: Estimate yield in appropriate sideband regions

- H->WW, find cuts that reduce contribution, especially in the emu channel

### Systematic uncertainties

- taus
  - measurement of energy scale and uncertainty separately for each decay mode in tau mass and visible mu-tau mass distributions using combine tool (currently worked on by Fabio and Alex)
- electrons
  - if available from Egamma POG, use smearing/corrections to electrons [link](https://twiki.cern.ch/twiki/bin/view/CMS/EGMSmearer)
  - use same tools as for taus in di-electron mass spectrum to assess energy scale (+ uncertainty)
- muons
  - same as electrons but probably less important (negligible?)
- jets
  - wait for JetMET POG to supply scale corrections and uncertainties [link](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookJetEnergyCorrections)?
- MET
  - use the official prescription: https://twiki.cern.ch/twiki/bin/view/CMS/MissingETUncertaintyPrescription
  - see also the [Working Twiki](https://twiki.cern.ch/twiki/bin/viewaut/CMS/HiggsToTauTauWorking2015#MVA_MET_systematic_uncertainties)

### Fake rates:
- jet to tau
- electron to tau

### IDs and lepton scale factors: 
- derive using Tag+Probe methods, use existing code (Rene+Alexei know)
  - validation like [here](https://indico.cern.ch/event/439327/contributions/1092660/attachments/1159799/1669604/HTT_20150924.pdf) on Z->mumu sample

### Trigger scale factors:
- use available code

### Theory uncertainties
- to be adjusted for 2016 knowledge

### Technicalities
- Do plotting of everything produced by CombineHarvester within CombineHarvester
- Replace nickname matching by corresponding extractor functions based on datasets.json
- Automatically do significance plots
- Do transition to CMSSW8 samples
