# Basics

Qcodes is a python-based package for collecting data. It covers the three core aspects generally required to run an experiment:

1)	Drivers for setting and reading parameters from instruments
2)	Providing a framework for the storage and organization of data
3)	Loops, i.e. step-wise increment an independent parameter (e.g. a voltage)

This means that one can vary an independent parameter, measure all dependent parameters, and store these data in a well-organised format. This is pretty much all one ever does in science. Live plotting of the data is included, although you may want to look to matplotlib or another dedicated plotting software for publication quality figures. Use of InspectraGadget for analysis of 2D datasets is also highly recommended.

In the following, we give a brief overview of the main features of qcodes. There is no separate, comprehensive documentation, however, all the code is quite well self-documented and everything is open source. If you need to know which arguments a function takes, or which capabilities an instrument driver has, just open up the source code on github or on your local installation! Or ask a friend

The below graphic gives a rough conceptualisation of qcodes structure. The <span style="color:green">Station</span> contains <span style="color:blue">Instruments</span>, which each contain various Parameters can be measured and/or set. Parameters can be scaled, combined in any way and defined without instruments (e.g. time). The Data Set defines the independent parameter’s setpoints as a Loop, and collects measurements of the desired dependent parameters. Live plotting is supported internally, while complicated analysis and publication-quality plotting are better done with other tools.

![qcodes diagram](https://user-images.githubusercontent.com/33693954/196423826-f4eea836-173e-410d-beb3-848058debf84.jpg)

In the wiki pages on the right, you can explore how to learn about using qcodes as a first time user, and then follow on with a more detailed explanation of how we use qcodes-lab for complex measurements.