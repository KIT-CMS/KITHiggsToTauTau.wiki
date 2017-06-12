- Nominal Pipelines

	```bash
	HiggsToTauTauAnalysis.py \
	@HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Run2CPStudies_Nominal.cfg \
	-i HiggsAnalysis/KITHiggsToTauTau/data/Samples/XROOTD_collection_SM_Run2Analysis_Summer16_plusHToTauTauM110-140.txt \
	-n ClassicSvfitInput_Run2CPStudies_Nominal_Summer16_plusHToTauTauM110-140 \
	-b rwthtier2 @Artus/Configuration/data/ArtusWrapperConfigs/rwth_dcache.cfg --files-per-job 30 --copy-remote-files
	
	```

- Electron/Tau Energy Scale Variations (MC only)

	```bash
	HiggsToTauTauAnalysis.py \
	@HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Run2CPStudies_EleES_TauES.cfg \
	-i HiggsAnalysis/KITHiggsToTauTau/data/Samples/XROOTD_collection_SM_Run2Analysis_Summer16_MConly_plusHToTauTauM110-140.txt \
	-n ClassicSvfitInput_Run2CPStudies_EleES_TauES_Summer16_MConly_plusHToTauTauM110-140 \
	-b rwthtier2 @Artus/Configuration/data/ArtusWrapperConfigs/rwth_dcache.cfg --files-per-job 30 --copy-remote-files
	
	```

- Jet Energy Correction Variations (MC only)

	```bash
	HiggsToTauTauAnalysis.py \
	@HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Run2CPStudies_JECunc.cfg \
	-i HiggsAnalysis/KITHiggsToTauTau/data/Samples/XROOTD_collection_SM_Run2Analysis_Summer16_MConly_plusHToTauTauM110-140.txt \
	-n ClassicSvfitInput_Run2CPStudies_JECunc_Summer16_MConly_plusHToTauTauM110-140 \
	-b rwthtier2 @Artus/Configuration/data/ArtusWrapperConfigs/rwth_dcache.cfg --files-per-job 30 --copy-remote-files
	
	```

- MET Uncertainty Variations (MC only)

	```bash
	HiggsToTauTauAnalysis.py \
	@HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Run2CPStudies_METunc.cfg \
	-i HiggsAnalysis/KITHiggsToTauTau/data/Samples/XROOTD_collection_SM_Run2Analysis_Summer16_MConly_plusHToTauTauM110-140.txt \
	-n ClassicSvfitInput_Run2CPStudies_METunc_Summer16_MConly_plusHToTauTauM110-140 \
	-b rwthtier2 @Artus/Configuration/data/ArtusWrapperConfigs/rwth_dcache.cfg --files-per-job 30 --copy-remote-files
	
	```

- Jet->Tau Fake Rate Variations (MC only)

	```bash
	HiggsToTauTauAnalysis.py \
	@HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Run2CPStudies_tauJetFakeES.cfg \
	-i HiggsAnalysis/KITHiggsToTauTau/data/Samples/XROOTD_collection_SM_Run2Analysis_Summer16_MConly_plusHToTauTauM110-140.txt \
	-n ClassicSvfitInput_Run2CPStudies_tauJetFakeES_Summer16_MConly_plusHToTauTauM110-140 \
	-b rwthtier2 @Artus/Configuration/data/ArtusWrapperConfigs/rwth_dcache.cfg --files-per-job 30 --copy-remote-files
	
	```


- Electron/Muon->Tau Fake Rate Variations (DY/EWK Z only)

	```bash
	HiggsToTauTauAnalysis.py \
	@HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Run2CPStudies_tauEleFakeES_tauMuFakeES.cfg \
	-i HiggsAnalysis/KITHiggsToTauTau/data/Samples/XROOTD_collection_SM_Run2Analysis_Summer16_DYandEWKZonly.txt \
	-n ClassicSvfitInput_Run2CPStudies_tauEleFakeES_tauMuFakeES_Summer16_DYandEWKZonly \
	-b rwthtier2 @Artus/Configuration/data/ArtusWrapperConfigs/rwth_dcache.cfg --files-per-job 30 --copy-remote-files
	
	```