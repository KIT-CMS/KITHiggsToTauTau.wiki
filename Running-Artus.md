# C++ Executable

The Higgs analysis code provides a [single C++ executable](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/bin/HiggsToTauTauAnalysis.cc), which takes as options only a JSON configuration and a log level setting.

```bash
HiggsToTauTauAnalysis -h
```

The call of this executable is wrapped by a Python script which provides more functionallity for convenience reasons. The most important use case for direct calls of this C++ executable is debugging, e.g.

```bash
gdb --args HiggsToTauTauAnalysis <config.json>
```

See [C++ tutorial](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Cpp) for more information.

Only in very rare cases it is needed to implement changes directly for this executable. Developments rather consist of changes to Artus processors, see [Software Packages](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Software-Packages).


# Python wrapper

A [python wrapper](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/scripts/HiggsToTauTauAnalysis.py) building on top of a more general [Artus version](https://github.com/artus-analysis/Artus/blob/master/Configuration/python/artusWrapper.py) is provided. Again here, this script only needs changes/developments in very rare cases.

```bash
HiggsToTauTauAnalysis.py -h
```

The c++ call `HiggsToTauTauAnalysis <config.json>` is equivalent to

```bash
HiggsToTauTauAnalysis.py -c <config.json> -i <input>
```

Here, `<input>` denotes input ROOT files, file lists to ROOT files or paths to a directory of ROOT files (or a mixture of them).

However, in practice, an analysis configuration is constructed from multiple JSON configuration files. The complete settings for `-c` and `-p` is usually collected in [data/ArtusWrapperConfigs](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/data/ArtusWrapperConfigs). Filelists for the inputs are collected in [data/Samples](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/data/Samples). Thus, a more realistic call could look like the following one:

```bash
HiggsToTauTauAnalysis.py @HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/<config.cfg> -i HiggsAnalysis/KITHiggsToTauTau/tree/master/data/Samples/<list.txt>
```

> As an example, the 2015 synchonisation analysis is performed using the following command:
> ```bash
>
> HiggsToTauTauAnalysis.py @HiggsAnalysis/KITHiggsToTauTau/data/ArtusWrapperConfigs/Sync13TeV.cfg -i HiggsAnalysis/KITHiggsToTauTau/data/Samples/DCAP_sample_SUSYGluGluToHToTauTauM160_RunIISpring15MiniAODv2_74X_13TeV_MINIAOD_pythia8_recent.txt [-f 1]
> ```
>
> When you specify `-f 1`, Artus processes only one file from the file list.
