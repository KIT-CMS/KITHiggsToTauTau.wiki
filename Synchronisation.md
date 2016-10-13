# Documentation

- [HiggsTauTau Working TWiki for 2015](https://twiki.cern.ch/twiki/bin/viewauth/CMS/HiggsToTauTauWorking2015)
- [Higgs2Tau Working TWiki for 2016](https://twiki.cern.ch/twiki/bin/view/CMS/HiggsToTauTauWorking2016)

# Step 1: Skimming

# Step 2: Running Artus

- # 2015

	```bash
	HiggsToTauTauAnalysis.py \
	@HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Sync13TeV.cfg \
	-i HiggsAnalysis/KITHiggsToTauTau/data/Samples/DCAP_sample_SUSYGluGluToHToTauTauM160_RunIIFall15MiniAODv2_PU25nsData2015v1_13TeV_MINIAOD_pythia8_recent.txt
	```

- # 2016

	```bash
	HiggsToTauTauAnalysis.py \
	@HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Sync13TeV.cfg \
	-i HiggsAnalysis/KITHiggsToTauTau/data/Samples/DCAP_sample_SUSYGluGluToHToTauTauM160_RunIISpring16MiniAODv2reHLT_PUSpring16RAWAODSIM_13TeV_MINIAOD_pythia8_recent.txt
	```

# Step 3: Comparing the results

The synchronisation ntuples of all participating groups are collected in the following repositories:
- [CMS-HTT/2015-sync](https://github.com/CMS-HTT/2015-sync)
- [CMS-HTT/2016-sync](https://github.com/CMS-HTT/2016-sync)

Please do not upload the ROOT files itself there but only paths to publicly available files.

The performance of the synchronisation is monitored with plots produced by
```bash
makePlots_syncPlots.py [--event-matching] [-h]
```

## Examples

- ### MT channel only
	
	```bash
	makePlots_syncPlots.py \
	--input-1 /afs/cern.ch/user/f/fcolombo/public/Sync13TeV/20160330-fall15/SUSYGluGluToHToTauTauM160_mt_RunIIFall15MiniAODv2_13TeV_MINIAOD.root \
	--input-2 /afs/cern.ch/user/f/fcolombo/public/Sync13TeV/20160403-fall15/SUSYGluGluToHToTauTauM160_mt_RunIIFall15MiniAODv2_13TeV_MINIAOD.root \
	--folder-1 mt/ntuple \
	--folder-2 mt/ntuple \
	[--event-matching]
	```

- ### Loop over all channels and webplotting
	
	```bash
	for channel in mt et em tt; do \
		makePlots_syncPlots.py \
		--input-1 /afs/cern.ch/user/f/fcolombo/public/Sync13TeV/20160330-fall15/SUSYGluGluToHToTauTauM160_${channel}_RunIIFall15MiniAODv2_13TeV_MINIAOD.root \
		--input-2 /afs/cern.ch/user/f/fcolombo/public/Sync13TeV/20160403-fall15/SUSYGluGluToHToTauTauM160_${channel}_RunIIFall15MiniAODv2_13TeV_MINIAOD.root \
		--folder-1 ${channel}/ntuple \
		--folder-2 ${channel}/ntuple \
		-a " --www sync_plots/${channel}" \
		[--event-matching]; \
	done
	```
## Extraction of N-tuple for comparison with outher groups
e.g. using [[https://github.com/artus-analysis/Artus/blob/master/Utility/bin/shrink.C][shrink]], producing always an output called "slimmed.root"
```bash
shrink output.root "1" mt/ntuple
```
rename slimmed.root to the required name.