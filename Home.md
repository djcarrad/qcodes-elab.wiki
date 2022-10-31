Qcodes is a python-based package for collecting data. It covers the three core aspects generally required to run an experiment:

1)	Drivers for setting and reading parameters from instruments
2)	Providing a framework for the storage and organization of data
3)	Loops, i.e. step-wise increment an independent parameter (e.g. a voltage)

This means that one can vary an independent parameter, measure all dependent parameters, and store these data in a well-organised format. This is pretty much all one ever does in science. Live plotting of the data is included, although you may want to look to matplotlib or another dedicated plotting software for publication quality figures. Use of InspectraGadget for analysis of 2D datasets is also highly recommended.

qcodes-elab was forked from an older version of qcodes to maintain important capabilities. Namely, storing data in text-based files, in a way that is compatible with the excellent live plotting solution developed by MerlinSmiles. Since then, we have made several optimisations and additions, and as a user of qcodes-elab, you should feel absolutely free to contribute to new ideas and bug fixes. This code's entire reason for being is to enable you to do the measurement you need to do. If it currently can't, let's make it happen!

This wiki gives a brief overview of the main features of qcodes-elab, and the tutorials/templates should give you enough information to run almost any measurement. There is no separate, comprehensive documentation, however, all the code is quite well self-documented and everything is open source. If you need to know which arguments a function takes, or which capabilities an instrument driver has, just open up the source code on github or on your local installation! Or ask a friend.

The below graphic gives a rough conceptualisation of qcodes structure. The Station contains Instruments, which each contain various Parameters that can be measured and/or set. Parameters can be scaled, combined in any way and defined without instruments (e.g. time). The Data Set defines the independent parameter’s setpoints as a Loop, and collects measurements of the desired dependent parameters from Station. Station also sends important metadata to the DataSet. Live plotting is supported internally, while complicated analysis and publication-quality plotting are better done with other tools.

![qcodes diagram](https://user-images.githubusercontent.com/33693954/197179696-892d6083-114f-4371-8b3e-bc648193e82d.png)

In the wiki pages on the right, you can explore how to learn about using qcodes as a first time user, and then follow on with a more detailed explanation of how we use qcodes-lab for complex measurements.