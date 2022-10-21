The following assumes you have been through the 'Getting started with qcodes-elab' tutorial, and understand the basics of connecting instruments, setting up a measurement, defining custom parameters and plotting. This document provides more of a best practice guide for doing experiments in a way that limits common pitfalls.

# Import typical packages, set format for data saving
```python
import time
import qcodes as qc
from qcodes import Plot
import numpy as np
from qcodes.plots.analysis_tools import IGconvert

from qcodes.instrument_drivers.QDev.QDac import QDac
from qcodes.instrument_drivers.tektronix.Keithley_2600_channels import Keithley_2600
from qcodes.instrument_drivers.ZI.ZIHF2LI import ZIHF2LI
from qcodes.instrument_drivers.ZI.ZIMFLI import ZIMFLI
from qcodes.instrument_drivers.ZI.ZIMFLI_sync import syncLockins
from qcodes.instrument_drivers.yokogawa.GS200 import GS200

qc.data.data_set.DataSet.location_provider=qc.FormatLocation(fmt='data/#{counter}_{name}_{date}_{time}')
```
# Connect to instruments
```python
keith = Keithley_2600('keith','GPIB0::26::INSTR')
k1=keith.smua
k2=keith.smub

yoko=GS200('yoko','GPIB0::1::INSTR')

li_hf = ZIHF2LI(name ='li_hf', serial='dev1832')
li_a = ZIMFLI(name ='li_a', serial='dev5185', server="internal")
```
# Define custom parameters and initiate station
```python
voltagedivider=1e5
currentamplifier=1e-6
excitation=li_a.out0_amp()
G0=1/7.74809173e-5
cond2pt=qc.ScaledParameter(li_a.demod0_X,gain=currentamplifier*G0/(voltagedivider*excitation),name='cond2pt',label='G',unit='2e2/h')
current=qc.ScaledParameter(li_a.demod0_X,gain=currentamplifier,name='current',label='Current',unit='A')

def set_stepper(val):
    0
stepper=qc.Parameter(name='stepper',label='step',unit='',set_cmd=set_stepper)

def get_time():
    return(time.time())
timer=qc.Parameter(name='timer',label='time',unit='s',get_cmd=get_time)

station=qc.Station(li_a,li_hf,keith,yoko,timer,stepper,cond2pt)
```
Define custom functions
```python
def device_move(devicename,end_gate,steps=100):
    start_gate = devicename()
    for i in range(0,steps+1):
        devicename(start_gate + (end_gate - start_gate)/steps * i)
        #print(start_gate + (end_gate - start_gate)/gate_points * i)
        time.sleep(0.01)
```
## Single loop
```python
station.set_measurement(timer,li_a.demod0_X,li_a.demod0_Y)

device_name='test'
instrument_info='test'

sweep_parameter=li_a.out0_amp
start=0
stop=0.1
num=101
delay=0.1

loop=qc.Loop(sweep_parameter.returnsweep(start,stop,num=num),delay=delay).each(*station.measure())

data=loop.get_data_set(name='{} {}({} {}){} with {}'.format(device_name,sweep_parameter.full_name,start,stop,sweep_parameter.unit,instrument_info))
data
```
```python
pp=qc.Plot()
data.publisher=pp
pp.add(data.li_a_demod0_X,subplot=0)
pp.add(data.timer,title='time',name='time',subplot=1)

loop.run()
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
