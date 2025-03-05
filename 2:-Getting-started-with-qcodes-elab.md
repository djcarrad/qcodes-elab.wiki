If it's your first time using qcodes, you can quickly get an idea of the main features in this tutorial. As a reminder, the below graphic gives a rough conceptualisation of qcodes structure. The Station contains Instruments, which each contain various Parameters that can be measured and/or set. Parameters can be scaled, combined in any way and defined without instruments (e.g. time). The Data Set defines the independent parameter’s setpoints as a Loop, and collects measurements of the desired dependent parameters from Station. Station also sends important metadata to the DataSet. Live plotting is supported internally, while complicated analysis and publication-quality plotting are better done with other tools.
![qcodes diagram](https://user-images.githubusercontent.com/33693954/197501666-e8e6e684-58b1-46de-9de4-a51eb859fc67.png)

# Setting up
On your computer, create a folder for your measurements. If you're on a lab computer, this should be a folder in the pre-established Measurements folder, with your name. You might like to make a sub-folder with something like 'qcodes testing'. On the lab computers, you can open Jupyter Notebook from the taskbar.<br>
(Otherwise, assuming you have installed qcodes-elab as per the github instructions, you can open Anaconda prompt and type<br>
`activate qcodes`<br>
`jupyter notebook`)<br>

Navigate to the desired folder, and start a new python notebook.

# Initialising
First, import qcodes and the DummyMeasurementInstrument driver for generating tutorial data
```python
import qcodes as qc
from qcodes.tests.instrument_mocks import DummyMeasurementInstrument
```
Then, initialise the dummy instrument
```python
instrument=DummyMeasurementInstrument(name='instrument')
```
Initiate a 'station' with the instrument
```python
station=qc.Station(instrument)
```
In general, station should contain all the instruments connected to your setup. If you have any custom parameters (which we discuss later), they should also be included.
Finally, tell qcodes the folder where data will be saved, relative to the location of the jupyter notbook. 
```python
qc.set_data_folder('data')
```
The dummy instrument has two outputs for providing voltages, and two inputs for measuring voltages from the imaginary device. You can set the output with, e.g.
```python
instrument.output1(0.1)
```
or
```python
instrument.output2(1.56)
```
and read the value it is set to with
```python
instrument.output1()
```
or
```python
instrument.output2()
```
To measure the inputs, use
```python
instrument.input1()
```
or
```python
instrument.input2()
```
# Running an experiment
Let's do a measurement to find out how the imaginary device is behaving. First, tell station we want to measure the two inputs.
```python
station.set_measurement(instrument.input1,instrument.input2)
```
Next, define a measurement loop, where an independent parameter is swept through a series of discrete values. At each setpoint, we want to measure the parameters defined in station.set_measurement
```python
loop=qc.Loop(instrument.output1.sweep(0,1,num=101),delay=0.1).each(*station.measure())
```
In short, a loop does:
1) Set the next value in the sweep
2) Wait for the length of the delay time
3) Perform the actions defined in each -- in this case measure the two parameters defined in station.set_measurement()

In more detail:
Sweep takes start and end points for your sweep, as well as either the step size or the number of steps. That is, you can either use `parameter.sweep(start,stop,step)` or `parameter.sweep(start,stop,num=num)`. Delay defines how long the measurement should wait between setting the next value in the sweep and performing the action(s) in each -- in this case performing a measurement. The delay should be at least twice as long as any integration or averaging time in your instruments. This is relevant if you are using e.g. a lock-in amplifier or a multimeter that uses averaging.

We then establish a dataset associated with the loop. Qcodes automatically detects the parameters you wish to measure from station.set_measurement, and the set parameters from the loop. You only need to provide a name for the dataset. Typically this will include the name of the device you are measuring, the sweeping parameter and range, and the values of anything else you might think is important.
```python
data=loop.get_data_set(name='ImaginaryDevice Vout(0 0.1)V T=23.4K')
print(data)
```
The dataset contains the independent parameter, output1, listed as type 'setpoint', and the two inputs listed as 'measured'. In addition, a 'timer' parameter has been included by default. The timer records the time elapsed since the measurement started. Note that the date and time are automatically included in the name, and each dataset will receive a unique number: these are all important requirements for responsible data collection.

To run live plotting, we want to make a plot window
```python
pp=qc.Plot()
```
tell the data it should be plotted in that plot window
```python
data.publisher=pp
```
define specifically what we want to plot, and plot different parameters in different plot windows. If you only include one parameter, plotting will assume this is the independent parameter to plot on the y-axis.
```python
pp.add(data.instrument_input1,subplot=0)
pp.add(data.instrument_input2,subplot=1)
pp.add(data.timer,subplot=2)
```
Here you could also use the faster, but less flexible
```python
pp.add_multiple(data.instrument_input1,data.instrument_input2,data.timer)
```
Finally, you can run the loop.
```python
_=loop.run()
```
This should open a plotting window (check the taskbar or use alt+tab to find it if it doesn't automatically pop up on top) and show the ongoing experiment. After the loop is finished running, there will be a data and metadata data file in the data/*loopname* folder. Open them up and have a look! For information about how to load these files, refer to the 'Useful features' page on this wiki.

# 2D Loops and plotting
If you have two independent variables, you can embed the original loop within an outer loop.
```python
loop=qc.Loop(instrument.output1.sweep(-1,1,num=21),delay=0.01).each(*station.measure())
outerloop=qc.Loop(instrument.output2.sweep(-0.5,0.5,num=21),delay=0.1).each(loop)
```

Then declare a dataset for this loop using get_data_set, plot it, and run it.
```python
data=outerloop.get_data_set(name='ImaginaryDevice Vout1(-1 1)V Vout2(-0.5 0.5) T=23.2K')
print(data)
```
```python
pp=qc.Plot()
data.publisher=pp
pp.add(data.instrument_input1,subplot=0)
pp.add(data.instrument_input2,subplot=1)
_=outerloop.run()
```
The plotting will automatically realise you are running a two-dimensional sweep and plot a colourmap. 


Notice how you can grab the grey title bar of each subplot to rearrange them as you like. You can zoom in and out with the mousewheel, and reset to view by clicking the small 'A' in the bottom left corner. You can choose a different colour colourscale by right-clicking, and you can adjust the max/min colours, and the value for particular colours.

You can (as far as I know) infinitely embed loops, but plotting won’t work on >2D data sets for reasons of we are mere humans spatially confined to a pitiful three dimensional existence.

# Custom parameters
Imagine that in your experiment, you had used an external current pre-amplifier to convert a current into a voltage, and amplify it by 1e6 before feeding the signal to the instrument. This is a very common thing to do. However, so far all the data you have recorded on input1 has been in units of volts, and a factor of a million too large! Instead of correcting for this later, you can initialise a ScaledParameter to account for this
```python
current=qc.ScaledParameter(instrument.input1,gain=1e-6,name='current',label='Current',unit='A')
```
This new parameter can be added to station and measured just like the parameters belonging to instruments. The reason for formalising something as seemingly simple as multiplication is that, as we see here, you may need to also change the name and units of the parameter from e.g. a voltage to a current.

If you want to do more than this, e.g. combine multiple parameters, or be able to set multiple parameters simultaneously, you can use qc.Parameter. Here, you must define a get command for reading and, optionally, a set comment. The general format is
```python
def set_customparam(value):
    parameter1(value)
    parameter2(value*scalefactor)
def get_customparam():
    return(parameter1())
customparam=qc.Parameter(name='customparam',label='custom',unit='arbitary',get_cmd=get_customparam,set_cmd=set_customparam)
```
Since set and get can be pretty much anything, this method very flexible. One doesn't necessarily need to specify a set command, since not all parameters are inherently 'settable'. For example, imagine that input2 represented the voltage drop over a device; we could measure the resistance using:
```python
def get_resistance():
    return(instrument.input2()/current())
resistance=qc.Parameter(name='resistance',label='R',unit='Ohm',get_cmd=get_resistance)
```
As an example with both set and get, we could move along a vector in the space of output1 and output2 by doing the following:
```python
def set_vector(value):
    instrument.output1(value+0.1)
    instrument.output2(value*2.5+0.8)
def get_vector():
    return(instrument.output1())
OutputVector=qc.Parameter(name='OutputVector',label='Vector',unit='V',get_cmd=get_vector,set_cmd=set_vector)
```
Here, I've defined the get command simply as the output1 value. Perhaps you would rather define the get command as some kind of radius/length of the vector; that’s up to you!

It's also often nice to have a parameter that simply 'steps' without setting any instrument.
```python
def set_stepper(val):
    0
stepper=qc.Parameter(name='stepper',label='step',unit='number',set_cmd=set_stepper)
```
You can use this e.g. to monitor parameters as a function of time
```
timeloop=qc.Loop(stepper.sweep(0,1,num=101),delay=0.1).each(*station.measure())
```
When plotting, you can specify the x-axis as time using, e.g.
```python
pp.add(data.timer,data.instrument_input1,subplot=0)
```
# More complicated experiments
Above, we saw that qcodes can automatically detect 1D and 2D datasets and plot them. If you want to go into the third dimensions, this is best done by using a python outer loop. Say we want to take a 2D map of (output1, output2), run the loop multiple times, and plot the conductance in units of 2e2/h (i.e. the conductance quantum).

```python
def get_conductance():
    return(current()/(12906*instrument.input2()))
conductance=qc.Parameter(name='conductance',label='G',unit='2e2/h',get_cmd=get_resistance)

station.set_measurement(instrument.input1,instrument.input2,current,conductance)
pp=qc.Plot()

for j in range(5):
    loop=qc.Loop(instrument.output1.sweep(-1,-0.5,num=21),delay=0.01).each(*station.measure())
    outerloop=qc.Loop(instrument.output2.sweep(-0.5,-0.3,num=21),delay=0.1).each(loop)
    data=outerloop.get_data_set(name='ImaginaryDevice Vout1(-1 -0.5)V Vout2(-0.5 -0.3) T=23.2K repeat={}'.format(j))
    data.publisher=pp
    pp.add(data.conductance,subplot=j)
    outerloop.run()
```

# Less complicated experiments: ArrayParameter and Measure
Sometimes, you want to measure _without_ a loop. For example, if you have an instrument with a buffer that needs to be read out, e.g., an oscilloscope. The instrument gives you all the data you need in one shot. If the instrument has a parameter for reading out the buffer, it likely uses ArrayParameter, which, as the name suggests, is a parameter that stores arrays of values.

In which case we can use:

```python
station.set_measurement(Oscilloscope.read_buffer)
measurement=qc.Measure(*station.measure())
data=measurement.get_data_set(name='ReadOscBuffer')
measurement.run()
```
That's it! You get a qcodes dataset of the correct shape.

You may need to define your own parameter. qc.ArrayParameterWrapper might be useful if there is a very well defined get_cmd (c.f. Parameter examples above). 

```python
def get_buffer()
    return instrument.buffer_reading()

buffer=qc.ArrayParameterWrapper(name='buffer',label='Voltage',unit='V',get_cmd=get_buffer)
```
This can then be included in station.set_measurement.

Of course, the array parameter _can_ be embedded in loops if you like (now it's getting complicated again). Say we want to step a gate voltage offset and see how the oscilloscope signal changes, we would do:

```python
station.set_measurement(Oscilloscope.read_buffer)
loop=qc.Loop(VoltageSource.volt.sweep(0,1,num=101),delay=0.1).each(*station.measure())
data=loop.get_data_set(name='Vg (0 1)V and read_osc_buffer')
loop.run()
```
The included qc.Plot() doesn't work so well with such a situation, however loading the data with qc.load_data_num and plotting with matplotlib works just fine.