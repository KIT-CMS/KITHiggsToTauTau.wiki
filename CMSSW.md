# Move CMSSW directory

```bash
mv <path/to/CMSSW_...> <path/to/new/directory>/
cd <path/to/new/directory>/<CMSSW_...>/src
cmsenv
scramv1 b ProjectRename
```

**CMS Configuration Files**

An introduction to the configuration files, which are used to configure cmsRun jobs, can be found in [WorkBookConfigFileIntro](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookConfigFileIntro). For the description of the cmsRun Python Configuration Syntax, see [SWGuideAboutPythonConfigFile](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideAboutPythonConfigFile).
