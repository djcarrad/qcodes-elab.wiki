# Moving an instrument without taking data
Sometimes you want to sweep a parameter, e.g. a voltage to a setpoint without taking data. For this you can use
```python
parameter.move(end_value,steps=101,step_time=0.03)
```
for example
```python
k2400.volt.move(-1,steps=500,step_time=0.05)
```
or if you are happy with the default step number and time, simply
```python
k2400.volt.move(-0.25)
```
# Data loading and analysis
Python has a rich array of tools for plotting and analysis. Matplotlib generates publication quality figures, packages such as scipy, lmfit and iminuit provide fitting and analysis tools.

To load previously measured data, use 
```python
qc.load_data_num(number, datafolder="data",delimiter='_')
```
Number can be a string or an integer. e.g.
```python
data=qc.load_data_num(123) or data=qc.load_data_num(‘2’)
```
If the folder your data is in isn't just 'data', you can use the datafolder argument. Likewise, if underscore ('_') doesn't appear after the number in your data file names, you need to specify what does.
```python
data=qc.load_data_num(123,datafolder='magneticfielddata',delimiter=' ')
```
But for most cases, you can simply exclude datafolder and delimiter to use the default values.

For loading multiple data files, use
```python
qc.load_data_nums(listofnumbers,datafolder=”data”,delimiter='_')
```
e.g.
```python
datafiles=qc.load_data_nums([2,123,436,020]) 
```
or even
```python
datafiles=qc.load_data_nums(x*2+12 for x in range(4)) 
```

When imported into the notebook, you can use data.*param_name* to load the values of a specific parameter. These are actually all stored in a dictionary under data.arrays, which means you can easily pull the names, units, etc using the standard [python dictionary](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) tools.

data.metadata contains the metadata saved by station. **This is extremely useful, and basically the entire point of defining a station in the first place**. It contains, among other things, *the value of every single parameter of every single instrument declared in station when the measurement started*. Did you forget which lock-in frequency you were using? Did you make a mistake in the filename and write the wrong sweep range? Don't worry! data.metadata contains ALL this information and more. Go have a look! Again it’s a dictionary, which you can dive into and pull out the parameters regarding the instruments, loop information, etc.

# Checking which instruments are connected
Sometimes it's not obvious which instruments are where, what their addresses are, etc. For this you can use
```python
qc.listVISAinstruments():
```
This will list the VISA instruments connected to the computer. If any instruments communicate with a baudrate other than 9600, they won't be listed by default, but you can include the baudrates you expect when calling the function. 
```python
qc.listVISAinstruments(baudrates=[4800,14400]):
```
If you don't know what baudrate to expect, try baudrates='standard' or baudrates='all', which automatically checks the baudrates supported by NI.
https://www.ni.com/en/support/documentation/supplemental/18/serial-baud-rates-supported-by-ni-visa.html

# Different kinds of sweeps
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
Another usecase for arbsweep could be sweeps with regions of low and high data point densities. For example if you know the location of narrow peaks, you might want to create a list with a high density of data points around those points, while moving quickly between them.


# Sweeping multiple parameters
MultiParameterWrapper enables easily setting, getting and sweeping multiple parameters. To define a multiparameter: 
```python
multi=qc.MultiParameterWrapper((parameter1,parameter2,parameter3),name='multi') 
```
you can get as usual with multi(), which will return the values for all of the parameters. To set, you can either provide the same number of values as the number of parameters, e.g. multi((0.1,490)), or a single value to set all contained parameters to the same value, e.g. multi(0)

To use it in a loop is just like for the standard Parameter except with multiple start and stop values corresponding to each parameter:
```python
loop=qc.Loop(multi.sweep(start_vals=(A,B,C),stop_vals=(X,Y,Z),num=101),delay=0.1).each(*station.measure()) 
```
or if you want to sweep all contained parameters across the same values just provide a single value to each of start and stop.
```python
loop=qc.Loop(multi.sweep(start_vals=X,stop_vals=Y,num=101),delay=0.1).each(*station.measure()) 
```
In the case that each parameter is sweeping different values, the resulting data.multi array will contain values from 0 to num-1, not the specified setpoints!! However, the parameters declared in MultiParameterWrapper will automatically be measured, meaning you will always know what the parameters were really doing, and can of course plot them.

One can also move the parameters directly

```python
multi.move((0,0.1,4.5),steps=101,step_time=0.03)
multi.move((0,0.1,4.5))
multi.move(0)
```
If you provide a single value, all parameters will be moved to that single value. The parameters move sequentially, not simultaneously (in contrast to sweep where they move 'simultaneously')

# Other features in Loop
## Tasks
Within loops, you can also perform qc.Tasks, which is a method for introducing arbitrary functions/scripts into the loop. For example, you could wait until your setup has reached a certain temperature before running the experiment using
```python
def waitfortemp(setpoint):
    while numpy.abs(temp-setpoint)>0.01:
        print(temp)
        time.sleep(5)
loop=qc.Loop(k1.volt.sweep(0,1,0.1),delay=0.1).each(qc.Task(waitfortemp,0.02),*station.measure())
```
The measurement will start after the cryostat reaches 20 mK. Note how arguments to the functions within Task are passed: qc.Task(waitfortemp,0.02), not qc.Task(waitfortemp(0.02)). If the function accepts no arguments, i.e. def func_with_no_args():, simply write qc.Task(func_with_no_args)

## BreakIf
You can automatically stop the loop if you are worried about something dangerous happening. For example, if you are using a Keithley on the gate, and want to ensure leakage doesn’t get out of hand. On a lot of the Keithleys the lowest compliance limit is 10nA, but in a lot of situations even 1 or 2nA is too much.
```python
loop=qc.Loop(sweep_parameter.sweep(start,stop,num=num),delay=delay).each(*station.measure(),qc.BreakIf(lambda: k1.curr()>2e-9))
```
lambda is used to turn the statement `k1.curr()>2e-9` into a function with a Boolean output. You can also include BreakIf directly in the station.set_measurement(). You can also use 'or', 'and', etc
```python
station.set_measurement(keith1.curr,keith2.curr,qc.BreakIf(lambda: np.abs(k1.curr())>2e-9 or np.abs(k2.curr())>1e-9))
```
If the loop gets broken during loop.run(), loop.was_broken turns True. You can use this fact to automatically do something smart in the case of the loop breaking.
```python
loop.run()
if loop.was_broken:
    keith.volt.move(0)
```
## time_estimate
After making a loop and activating it using .get_data_set, you can ask for a time estimate. Currently only works for loops with up to two layers, i.e. 1D loops or 2D loops with any number of inner loops.
```python
loop.time_estimate()
```
If you are expecting extra delays due to e.g. a magnet sweeping, you can specify it
```python
loop.time_estimate(extra_delay=[x,y])
```
extra_delay should be an array with the same dimension as the loop, i.e. either [x] or [x,y]

Communication time is automatically accounted for through station.communication_time()

# Data Types
In principle, parameters support any data type. However, for saving into the dataset, the datatypes can only be float (default) or string. Further, setpoints in loops can only be floats. The basic reason is that numpy arrays are strict about datatypes; each array can only contain one type.

## Measuring strings
Measurement of strings into datasets is supported, but requires a bit of a work around.

First, you must define a qc.Parameter that has the property data_type=str

```python
def get_string():
    *do something*
    return *the result of something*

def set_string(val)
    *set something to val*

string_param=qc.Parameter(name='string_param',label='String Param',unit='',set_cmd=set_string,get_cmd=get_string,data_type=str)
```
string_param can then be included in station.set_measurement.

In most instrument drivers, the data_type is not explicitly written. This may change in the future. However, one can always do the following to pre-existing parameters as a temporary fix
```python
instrument.parameter.data_type=str
``` 

# Backup location for data saving
During a loop, data is generated and stored in memory at each point. The data in memory is saved to file only periodically (default every 5 seconds). If another program takes control of the data file at that time, and makes it read only, data saving will fail until the file is no longer read only. However, by default qcodes uses a backup location for storing data if the primary location becomes unwritable. By default it is C:/Users/*your_user_name*/AppData/Local/qcodes-elab/data_backup. If you wish to use another location, you can specify it for each dataset by feeding backup_location='your preferred location' to loop.get_data_set() or new_data(). Alternatively, you can set the location globally for the current session (i.e. need to redefine if kernel restarts) by qcodes.config['core']['backup_location']='your preferred location'.

All of this is *usually* not a problem if the file is only momentarily un-writable; the entire dataset will be written over it next time the file is touched. However, this system should doubly ensure that no data is lost, and hopefully avoids data loss in the case where the data file is un-writable at the conclusion of the measurement.