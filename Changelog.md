Making qcodes-elab: qcodes forked from 0.1.11 for DTU energy

Requirements so far:

As of 10/12/2022, latest versions of all packages required by qcodes are working, except:

Ipykernel must be version 6.9 if plot windows should stay open when restarting the kernel. Documentation is non-existent so this would be very hard to fix as far as I can tell.

Changes since forking from qcodes 0.1.11: 

•	Added station.measure() to easily pass measurement parameters to the loop. If no parameters specified, defaults to station.default_measurement, with the parameters defined earlier in station.set_measurement(). Replaces measure_parameters

•	Added station.auto_add(variables=globals(),add_instruments=True,add_parameters=True) to automatically add all instruments and parameters already declared to the station. Also added ability to automatically add instruments and parameters when station is declared:
station=qc.Station(add_variables=globals())

•	Introduce station.communication_time(measurement_num) to estimate communication time. Returns the number of measurements specified so one can e.g. take the average, std dev, whatever.

•	Add loop.time_estimate(extra_delay=[0.1,0.02]) for 1D and 2D loops. Includes station.communication_time() in the estimate. Extra delays can be included if you expect it due to e.g. the magnet sweep rate.

•	Elapsed time measurement is now included by default. It is first defined in station, unless one uses station=qc.Station(inc_timer=False), and is included in default_measurement as the final parameter. The clock gets restarted when loop.run() gets executed, inside ActiveLoop._run_loop()

•	tqdm is now used to provide a progress bar under loop.run(). Set progress_bar=False to hide. 

•	Add logsweep, arbsweep and returnsweep to Parameter. Now you can sweep parameters in a logarithmic way, or pass an arbitrary list of values for the instrument to sweep. E.g. where you would have used keithley.volt.sweep(0,1,num=101) can now use keithley.volt.logsweep(0.01,1,num=101) or keithley.volt.arbsweep([i*2 for i in range (101)]) or keithley.volt.arbsweep([1,0.08,0.5,0.66,0.45,0.456,1.11])
You can also automatically do a return sweep; 
keithley.volt.returnsweep(0,10,num=101) sweeps from 0 to 10 and back again, with 201 steps

•	MultiParameterWrapper class to enable easily setting, getting and sweeping multiple parameters. Use:
multi=qc.MultiParameterWrapper((parameter1,parameter2,parameter3),name='multi')
loop=qc.Loop(multi.sweep(start_vals=[A,B,C],stop_vals=[X,Y,Z],num=101),delay=0.1).each(*station.measure())
In a loop, the setpoints will run from 0 to num-1. However, the parameters declared in MultiParameterWrapper will automatically be measured at every setpoint. 

•	Made load_data_num and load_data_nums so that a single or multiple data sets can be loaded by number alone, e.g:
data=qcodes.load_data_num(1)
datasets=qcodes.load_data_nums([1,2,5,101])

•	Qplot (Merlin plotting) is now included in qcodes: e.g. pp=qcodes.Plot()

•	Add ‘add_multiple(*z_params)’ to qplot. Plots each parameter in a separate subplot. The parameter’s full_name and name are assigned to subplot title and name, respectively
e.g. pp.add_multiple(data.qdac_ch34_i,data.qdac_ch35_i)

•	param_move(param_name,end_value,steps=100,step_time=0.03) now included in loops (previously called ‘device_move’). Can use qc.param_move

•	Even better: parameter.move(end_value,steps=101,step_time=0.05) now a function of Parameter.

•	Fixed qplot to work with newest versions of pyqtplot and PyQt5. Only issue is gridlines behaving strangely. 

•	Setting the data folder/format is now done easily with qc.set_data_folder(folder=’data’), or qc.set_data_format(str). Set_data_folder forces the counter_name_data_time format, because I actually think it might be illegal to not use this format

•	Made wrappers in qcodes.wrappers.damon.measure_without_loops to convert sets of either numpy arrays or qcodes arrays to a qcodes dataset. This allows you to take e.g. an oscilloscope measurement that is effectively already a measurement and convert it into a qcodes dataset.

•	For the specific case of the MFLI oscilloscope, there is a dedicated function in the MFLI driver.

•	Custom wrappers are now hosted in the wrappers folder inside qcodes. Import using qcodes.wrappers.*person*.*wrapper*

•	Put all the multiplexer features into qcodes.wrappers.dags.multiplexer. Small downside: one must now include qdac as an argument in all the functions.

•	Generalised the multiplexer functions to be a qcodes instrument, which can operate a multiplexer controlled by in principle ANY arbitrary set of voltage sources. Supports setting an output as a parameter, and addressing an element as a function. Located at qcodes.wrappers.dags.multiplexer_instrument. For parameter output() and function mpx_element, get_latest is used instead of get to speed up. Not rigorously tested!!!

•	Default naming of array items (parameters) in datasets generated from loops with multiple subloops is simplified. The subloop index only is appended to the parameter name, and the measurement order is neglected. Included as a 'try', with the 'except' being the previous behaviour, so should not introduce problems for more complicated/unforseen situations. 

•	ZI, Kepco and mercuryiPS_120 instrument drivers moved from wrappers to relevant sub-folders of instrument_drivers

•	Changed yokogawa.GS200 driver to use ‘volt’ and ‘curr’ instead of ‘voltage’ and ‘current’ to match the Keithley drivers.

•	Started a new file plots.analysis_tools.py that can contain useful functions. The first being a tool to convert from qcodes data to 3-column data for use in inspectra gadget. e.g. from qcodes.plots.analysis_tools import IGconvert

•	Changed setup.py to automatically install pyqtgraph, jupyter, matplotlib, PyQt5, tqdm, serial, ipykernel==6.9 and pyvisa

•	Ported over instrument.visa from the current qcodes such that it works with qcodes-elab, and qcodes-elab can talk properly to visa instruments

•	Made qcodes-loader package that facilitates loading and converting to IG without having to install all of qcodes.

•	Implement a backup_location in DataSet to prevent instances where another program tries to exclusively access files/folders stopping the measurement. Can specify backup_location when creating a new data set, otherwise the default path is used on Windows, C:/Users/*USER*/AppData/Local/qcodes-elab/data_backup. 



To do:
•	Driver for nanovoltmeter

•	Find out about api generation. Can it be automatic?

•	Make qcodes-elab installable via pip

•	Incorporate often used functions

o	Curve fitting, e.g. CB peaks and mobility possibly as its own package. But at least put it in analysis_tools

•	Make ‘BreakIf’ less verbose. Maybe. Tried but couldn’t make it work for some reason.

•	Better integration of InspectraGadget with qcodes. Such that one could use it as a browser and liveplotting. Needs to be able to read the DataSet properly and have drop down menus.

o	Possibly add functionalities such as arrow keys move linecuts.

•	Possibly find way to not have windows closing when restarting ipykernel but this is a long shot. 

•	Gridlines in qplot if we think it’s an issue. They are turned on by default even though that’s not that case in the right-click menu…

•	Live plotting of linecuts. This is extremely hard. The use of publisher links Qplot and the data set such that to make it work one would need to start editing properties of the dataset. Not sure if it’s worth it given one can just plot them after the measurement is done. Better to make InspectraGadget do the things we want.
