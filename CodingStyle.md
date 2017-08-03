# Coding Style Summary

This page is written to summarize the coding style that the developers of the analysis framework have agreed on.
## Code structure
* Make use of up-to-date programming paradigms
* Small and reusable functions
* Avoid redundancy at all 
  * In general: when you start to use copy&paste you violate in most cases the last two rules!
* Keep code as simple as possible, so that everybody can quickly understand it
* Actively avoid traps and sources for possible errors of others

### Philosophy
* Avoid discussions about issues that are matter of opinion
* Stick to common style
* Commit everything. Everything could be useful for someone else.

### Means to an end
* Analysis quality is not judged based on the code
* Performance of the implementation will not make it into publications/theses 
* The Framework has to provide an optimal environment for a multitude of studies

### Characteristics of good code
* Flexibility: tasks, aims and studies do change by time
* Confirmability: everybody needs insight in every part of the analysis
* Effectivity: short turn arround times
* Awareness: Configuration and programming errors should identified by the analys to prevent unwanted results

### Parameters
* The standard parameters have to have a reasonable value, this means: 
  * In the C++ code, everything is disabled by default
  * A default value is only given, if it is not important that the user is aware of what he is doing. Otherwise, an error is thrown and the execution stops
   * Every helper macro brings its own routine to show the possible options to the user. This feature should be implemented in such a way that the list of possible options is generated automatically

### Code review process

The following steps are a summary from the [German Wikipedia page on reviews](http://de.wikipedia.org/wiki/Review_(Softwaretest)).

The aims of code reviews are the following:
* Improve the code quality in general
* Find deviations from the standard, e.g. of naming conventions
* Discover deviations from the initial requirements
* Check the interfaces, re-usability and maintainability of the code

### Style

* in C++ use only camel case (CC): Class names with capital letters in the beginning and otherwise with small letter
* in python use only underscores for everything except class names (CC)
* use tabs, not spaces
* use spaces between operators and operands
* align your code

If still confused use [google](https://google.github.io/styleguide/cppguide.html)

Interesting links on the topic:
* [Linus opinion](https://medium.com/@bartobri/applying-the-linus-tarvolds-good-taste-coding-requirement-99749f37684a)

## Additional tools

If you for somereason don't like to code in gedit you might want to set up sublime, eclipse or atom.

### Editing Setting Eclipse editor in Aachen
* open eclipse from terminal after soursing everything with some setki* shortcut
* new project -> name, C++ proj -> Next
* Makefile project -> Next
  * empty proj
  * linux GCC
  * Choose location
* Advance settings
  * C++ General
    * Paths and Symbols -> Add -> Variables
      * $CMSSW_BASE/src
      * ROOTSYS/include
      * CMSSW_RELEASE_BASE/src
      * CMSSW_FWLITE_INCLUDE_PATH
* that's it, just wait


[Link to Twiki](https://twiki.cern.ch/twiki/bin/view/Main/ParrachoEclipseCMSSW)