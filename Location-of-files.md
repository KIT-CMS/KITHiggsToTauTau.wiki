For the [Artus repository](https://github.com/artus-analysis/Artus) a similar understanding of the directories applies.

### C++
- [interface](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/interface) and [src](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/src): code that is compiled in libraries
  - No subdirectory: code that is derived from [Artus core](https://github.com/artus-analysis/Artus/tree/master/Core/interface) classes
  - Producers subdirectory: Artus producers
  - Filters subdirectory: Artus filters
  - Consumers subdirectory: Artus consumers
  - Utility subdirectory: Other code
- [bin](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/bin): code that is compiled into executables. Every executable needs an entry in the [BuildFile.xml](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/blob/master/bin/BuildFile.xml)

### Python
- [python](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/python): files that need to be included in other files/scripts
  - [plotting](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/python/plotting): Modules and Python configurations for HarryPlotter

### Scripts
- [scripts](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/scripts): no subdirectories, files should be marked as executable

### Configuration
- [data](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/data): small/text-based configuration files
  - [ArtusConfigs](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/data/ArtusConfigs): JSON files for C++ code
  - [ArtusWrapperConfigs](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/data/ArtusWrapperConfigs): Config files for the Python wrapper (HiggsToTauTauAnalysis.py)
  - [Samples](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/data/Samples): File lists for Artus
  - [plots/configs](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/data/plots/configs): JSON files for HarryPlotter
  - [gc](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau/tree/master/data/gc): Grid-Control configurations needed for the Python wrapper
- [auxiliaries](https://ekptrac.physik.uni-karlsruhe.de/svn/KITHiggsToTauTau-auxiliaries/trunk): larger configuration files (e.g. ROOT files) and additional small data to keep tracked. Dedicated SVN repository.