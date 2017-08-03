# Artus

# HP
* make the creation of [these](https://indico.cern.ch/event/651842/contributions/2680702/attachments/1502368/2340212/mssm_unblinding_step3_010817.pdf) plots possible
    * the default root plot module only supports one subplot canvas and Thomas is not sure, whether we should add more canvases here (because this duplicates many settings). He would propose to start with a new plotting modules to be run after the current one

# Htt
* Remove duplicated quantities from Artus output ntuples
    * Prefer LV quantities over float components

# Kappa

* can we remove remove datasetHelper? Only datasetHelperTwopz is used. I also don’t see it in Artus and Htt where in the later datasetsHelper2015 is used (only isData). datasetsHelper2015 can be probably removed too. 
  * fix the oppended [issue](https://github.com/KappaAnalysis/Kappa/issues/46) on dublicating functionality
* properly use getValidVertexIndex in KVertexSummary producer

# KappaTools

# Tests
* Add the Artus test to travis. Requires discussion on how we want it. Seems like Raphael already is doing some steps towards this

# Additional tools
* compareRootFiles.py in Htt with option -a creates error message if the number of leafs is different. It should be possible to compare the branches that match
