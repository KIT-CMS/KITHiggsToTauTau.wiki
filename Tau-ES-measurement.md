The measurement is performed calling the following script:

```bash
HiggsAnalysis/KITHiggsToTauTau/scripts/makePlots_datacardsTauEsStudies.py -i <Artus-folder>/merged
```

The script takes care of producing the datacards and calling the commands:

```bash
text2workspace.py ztt_13TeV.txt -o ztt_13TeV.root
```
```bash
combine -M MaxLikelihoodFit -m 1.0 ztt_13TeV.root
```
```bash
PostFitShapesFromWorkspace --postfit -w ztt_13TeV.root -d ztt_13TeV.txt -o ztt_13TeV_fit_s.root -f mlfit.root:fit_s
```