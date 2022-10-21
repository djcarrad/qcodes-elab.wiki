# Basics

Qcodes is a python-based package for collecting data. It covers the three core aspects generally required to run an experiment:

1)	Drivers for setting and reading parameters from instruments
2)	Providing a framework for the storage and organization of data
3)	Loops, i.e. step-wise increment an independent parameter (e.g. a voltage)

This means that one can vary an independent parameter, measure all dependent parameters, and store these data in a well-organised format. This is pretty much all one ever does in science. Live plotting of the data is included, although you may want to look to matplotlib or another dedicated plotting software for publication quality figures. Use of InspectraGadget for analysis of 2D datasets is also highly recommended.

In the following, we give a brief overview of the main features of qcodes. There is no separate, comprehensive documentation, however, all the code is quite well self-documented and everything is open source. If you need to know which arguments a function takes, or which capabilities an instrument driver has, just open up the source code on github or on your local installation! Or ask a friend

The below graphic gives a rough conceptualisation of qcodes structure. The <span style="color:green">Station</span> contains <span style="color:blue">Instruments</span>, which each contain various Parameters can be measured and/or set. Parameters can be scaled, combined in any way and defined without instruments (e.g. time). The Data Set defines the independent parameter’s setpoints as a Loop, and collects measurements of the desired dependent parameters. Live plotting is supported internally, while complicated analysis and publication-quality plotting are better done with other tools.

![qcodes diagram](https://user-images.githubusercontent.com/33693954/196423826-f4eea836-173e-410d-beb3-848058debf84.jpg)


# Using qcodes-elab
Each computer should have a ‘Measurements’ folder on the C or D drive. In here, create a folder with your name. Then create another folder with the date and the sample you are measuring. In that folder, copy the jupyter notebook file “qcodes-elab template”. Start jupyter notebook or jupyter lab in the qcodes environment. On all the e-lab computers, this is possible directly from the taskbar! Otherwise in Anaconda Prompt, cd to your folder and run:<br>
`conda activate qcodes`<br>
`jupyter notebook`

The following explains the functionality presented in the template.

## Setting up to do measurements
Usually, you will set and measure parameters already belonging to specific instruments e.g. voltages and currents in lock-in amplifiers and SMUs. These parameters are defined in the instrument drivers, e.g.<br>
```python
keithley_2600.smua.volt()
``` 
to get the parameter and <br>
```python
keithley_2600.smua.volt(1)
``` 
to set the voltage to 1V <br>

Hitting ‘tab’ acts as autocomplete/suggest; useful if you can’t remember/don’t know the exact parameter name you’re looking for.

However, sometimes you want to customize things. Qcodes therefore provides a couple of solutions. First, you may want to simply measure a scaled parameter, for example if you are using an external current preamplifier, or if you want to convert units. Here you can use ‘ScaledParameter’<br>
```python
current_scaled = qc.ScaledParameter(lockin.curr,gain=1e-6,name='current_scaled',label='current',unit='A')
```
Or if you wanted to plot the 2point conductance in units of 2e2/h, accounting for both an external current pre-amp and a voltage divider, you could use<br>
```python
voltagedivider=1e-5
currentamplifier=1e-6
excitation=lockin.osc0_out()
G0=1/7.74809173e-5
cond2pt=qc.ScaledParameter(lockin.demod0_X,gain=currentamplifier*G0/(voltagedivider*excitation),name='cond2pt',label='conductance',unit='2e2/h')
```

If you want to do more than this, e.g. combine multiple parameters, or be able to set multiple parameters simultaneously, you can use qc.Parameter. Here, you must define a get command for reading and, optionally, a set comment. The general format is
```python
def set_customparam(value):
    parameter1(value)
    parameter2(value*scalefactor)
def get_customparam():
    return(parameter1())
customparam=qc.Parameter(name='customparam',label='custom',unit='arbitary',get_cmd=get_customparam,set_cmd=set_customparam)
```
Since set and get can be pretty much anything, this method very flexible. One doesn't necessarily need to specify a set command, since not all parameters are inherently 'settable'. Here we measure resistance by dividing the SMU voltage by the SMU current
```python
def get_resistance():
    return(k1.volt()/k1.curr())
resistance=qc.Parameter(name='resistance',label='R',unit='Ohm',get_cmd=get_resistance)
```
As another example, we could define a vector in three-dimensional gate space.
```python
def set_threegate(voltage):
    gate1.volt(voltage)
    gate2.volt(voltage/3)
    gate3.volt(voltage*0.0125+0.5)
def get_threegate():
    gate1.volt(voltage)
threegate=qc.Parameter(name='threegate',label='Vg_vector',unit='V',get_cmd=get_threegate,set_cmd=set_threegate)
```
Perhaps you would rather define the get command as some kind of radius/length of the vector; that’s up to you!

Now you have connected to your instruments and defined your parameters, you should take one more step. Add them all to a station.
```python
station=qc.Station(k1,k2,lockin,resistance,timer,threegate)
```
The station is a kind of virtual representation of your physical measurement setup. A very nice feature is that it collect all the metadata related to the instruments and parameters. When we start a measurement, station will automatically dump all of this information into a metadata file. Forgot to write down which timeconstant you used on the lockin? Don’t worry, station saved it for you! Wrote down the wrong value for where gate voltage 5? No worries, station has you covered.

## Actually measuring something
Now we are ready to measure. First, declare to the station which dependent parameters you wish to measure. These should be all the parameters you expect to change over the course of a measurement. Static instrument properties, e.g. lockin time constant, frequency and range get dumped into the metadata file.
```python
station.set_measurement(timer,k1.curr,k2.curr,temperature)
```
Next, define a measurement loop, where an independent parameter is swept through a series of discrete values, and at each discrete value, all dependent parameters are measured.
```python
loop=qc.Loop(k1.volt.sweep(0,0.1,0.01),delay=0.1).each(*station.measure())
```
Within sweep, you define the start and end points for your sweep, as well as the step size. You can optionally define a number of points instead of the step size
```python
loop=qc.Loop(k1.volt.sweep(0,0.1,num=101),delay=0.1).each(*station.measure())
```
Delay defines how long the measurement should wait between datapoints. This number should be twice as long as any integration or averaging time in your instruments.

We then establish a dataset associated with the loop. Qcodes automatically detects the parameters, whether they are (in)dependent, their units, etc. You should provide a name for the dataset. Typically this will include the name of the device you are measuring, the sweeping parameter and range, and the values of anything else you might think is important.

```python
data=loop.get_data_set(name='dev1 Vsd(0 0.1)V with Vg=1V voltagedivider=1e-3’)
print(data)
```
Finally, we want to make a plot window, put various parameters in various subplots, and run the measurement.
```python
pp=qc.Plot()
data.publisher=pp
pp.add(data.keith_smua_curr,subplot=0)
pp.add(data.timer,title='time',name='time',subplot=1)
_=loop.run()
```
If you have two independent variables, you can embed the original loop within an outer loop.
```python
loop_outer=qc.Loop(k2.volt.sweep(0,1,0.1).delay=0.1).each(loop)
```
Then declare a dataset for this loop using get_data_set, plot it, and run it. The plotting will automatically realise you are running a two-dimensional sweep and plot a colourmap. 

You can (as far as I know) infinitely embed loops, but plotting won’t work on >2D data sets for reasons of we are mere humans spatially confined to a pitiful three dimensional existence.  If you want to go into the third dimension (e.g. vary source-drain bias and gate voltage at specific magnetic fields), this is best done by an outer python for loop. Eg.
```python
pp=qc.Plot()
magneticfields=[i*0.1 for i in range(11)]
j=0
for field in magneticfields:
    magnet.field(field)
    biasloop=(k1.volt.sweep(0.1,-0.1,num=201),delay=0.1).each(*station_measure)
    outergateloop=(k2.volt.sweep(0,1,num=101),delay=2).each(biasloop).
    data=outergateloop.get_data_set('name=dev2 bias(0.1 -0.1)V gate(0 1)V with field={}T'.format(field))
    data.publisher=pp
    pp.add(data.current,title='current',name='current',subplot=j)
    outergateloop.run()
    j=j+1
```

## Helpful features

### Tasks
Within loops, you can also perform qc.Tasks, which is a method for introducing arbitrary functions/scripts into the loop. For example, you could wait until your setup has reached a certain temperature before running the experiment using
```python
def waitfortemp(setpoint):
    while numpy.abs(temp-setpoint):
        print(temp)
        time.sleep(5)
loop=qc.Loop(k1.volt.sweep(0,1,0.1),delay=0.1).each(qc.Task(waitfortemp(213),*station.measure())
```

Then
BreakIf
You can automatically stop the loop if you are worried about something dangerous happening. For example, if you are using a Keithley on the gate, and want to ensure leakage doesn’t get out of hand.

### Different kinds of sweeps
In addition to the standard, linear sweep, there are three more sweep types. Firstly, returnsweep offers the possibility to return to the start value once the stop value is reached.
```python
loopdownup=qc.Loop(keithley.volt.returnloop(0,1,num=101),delay=0.1).each(*station.measure())
```
The above will return a loop with 201 steps, as the stop value is not repeated.

Secondly, there is a logarithmic loop (useful for things such as frequency and in some cases temperature).
```python
freqloop=qc.Loop(lockin.frequency.logsweep(0.01,1000,num=1001),delay=0.1).each(*station.measure())
```
For everything else, there is arbsweep, where you can pass an arbitrary list of values for the instrument to sweep. 
For example;
```python
keithley.volt.arbsweep([i**2 for i in range (101)])
```
or
```python 
keithley.volt.arbsweep([1,0.08,0.5,0.66,0.45,0.456,1.11])
```
Another usecase for arbsweep could be sweeps with regions of low and high data point densities. For example if you know the location of narrow peaks, you might want to create a list with a high density of data points around those points, while moving quickly between them

## Analysis
Python has a rich array of tools for plotting and analysis. Matplotlib generates publication quality figures, packages such as scipy, lmfit and iminuit provide fitting and analysis tools.
If you want to load some previously measured data, you can use 
```python
qc.load_data_num(number, datafolder="data")
```
Number is a string in the format used, i.e. if it’s three digits, you need to use three digits e.g.
```python
data=qc.load_data_num(‘123’) or data=qc.load_data_num(‘002’)
```

For loading multiple data files, use
```python
qc.load_data_nums(listofnumbers,datafolder=”data”)
```
e.g.
```python
datafiles=qc.load_data_nums([‘002’,’123’,’436’,’020’]) 
```

When imported into qcodes, you can use data.*param_name* to load the values of a specific parameter. These are actually all stored in a dictionary under data.arrays, which means you can easily pull the names, units, etc using the standard dictionary tools
data.metadata contains the metadata saved by station. Again it’s a dictionary, which you can dive into and pull out the parameters regarding the instruments, loop information, etc.

You can also convert the data to a format suitable for InspectraGadget (launchable from taskbar). InspectraGadget expects only three columns of data, so is not quite compatible with the dictionary format of the qcodes dataset.
```python
from qcodes.plots.analysis_tools import IGconvert
IGconvert(listofnumbers,z_param='camp1_conductance',x_param='default',y_param='default',datafolder='data',exportfolder="inspectragadget")
```
This function essentially calls qc.load_data_nums, and then dumps the chosen x,y and z columns into a .dat file with the same name as the dataset. The x and y parameters default to the two dependent parameters in the dataset. 
