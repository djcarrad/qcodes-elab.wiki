Qcodes is a python-based package for collecting data. It covers the three core aspects generally required to run an experiment:
1)	Drivers for setting and reading parameters from instruments
2)	Providing a framework for the storage and organization of data
3)	Loops, i.e. step-wise increment an independent parameter (e.g. a voltage)
All up, one can vary an independent parameter, measure all dependent parameters, and store these data in a well-organised format. This is pretty much all one ever does in science. Live plotting of the data is included, although you may want to look to matplotlib or another dedicated plotting software for publication quality figures. Use of InspectraGadget for analysis of 2D datasets is also highly recommended.
In the following, we give a brief overview of the main features of qcodes. There is no separate, comprehensive documentation, however, all the code is quite well self-documented and everything is open source. If you need to know which arguments a function takes, or which capabilities an instrument driver has, just open up the file! Or ask a friend 
