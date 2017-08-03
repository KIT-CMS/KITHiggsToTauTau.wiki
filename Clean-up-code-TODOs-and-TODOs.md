# Artus

# Htt

# Kappa

* can we remove remove datasetHelper? Only datasetHelperTwopz is used. I also don’t see it in Artus and Htt where in the later datasetsHelper2015 is used (only isData). datasetsHelper2015 can be probably removed too. 
  * fix the oppended [issue](https://github.com/KappaAnalysis/Kappa/issues/46) on dublicating functionality
* properly use getValidVertexIndex in KVertexSummary producer

# KappaTools

# Tests
* Add the Artus test to travis. Requires discussion on how we want it. Seems like Raphael already is doing some steps towards this

# Additional tools
* compareRootFiles.py in Htt with option -a creates error message if the number of leafs is different. It should be possible to compare the branches that match
