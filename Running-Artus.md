# C++ Executable

The Higgs analysis code provides a single C++ executable, which takes as options only a JSON configuration and a log level setting.

```bash
HiggsToTauTauAnalysis -h
```

The call of this executable is wrapped by a Python script which provides more functionallity for convenience reasons. The most important use case for direct calls of this C++ executable is debugging, e.g.

```bash
gdb --args HiggsToTauTauAnalysis <config.json>
```

See [C++ tutorial](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/wiki/Cpp) for more information.
