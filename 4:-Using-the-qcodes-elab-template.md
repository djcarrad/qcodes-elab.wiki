The following assumes you have been through the 'Getting started with qcodes-elab' tutorial, and understand the basics of connecting instruments, setting up a measurement, defining custom parameters and plotting. This document provides more of a best practice guide for doing experiments in a way that limits common pitfalls.

# Import typical packages, set format for data saving
```python
import time
import qcodes as qc
from qcodes import Plot
import numpy as np
from qcodes.plots.analysis_tools import IGconvert, IGexport

from qcodes.instrument_drivers.QDev.QDac import QDac
from qcodes.instrument_drivers.tektronix.Keithley_2600_channels import Keithley_2600
from qcodes.instrument_drivers.ZI.ZIHF2LI import ZIHF2LI
from qcodes.instrument_drivers.ZI.ZIMFLI import ZIMFLI
from qcodes.instrument_drivers.ZI.ZIMFLI_sync import syncLockins
from qcodes.instrument_drivers.yokogawa.GS200 import GS200

qc.set_data_format('data/#{counter}_{name}_{date}_{time}')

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

station=qc.Station(add_variables=globals())
```
Note in the above we use the special 'add_variables' property of Station. This checks all defined variables in the current session, and if they are an Instrument or Parameter, they get added to the station. If you later connect to an instrument and do not want to redefine the station you can use
```python
station.add_component()
```
or
```python
station.auto_add(globals())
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
This is the same as the single loop from the beginner tutorial, but we lay things out nicely and automate things like naming the loop at the start point for the sweep, which will help avoid mistakes.
```python
station.set_measurement(li_a.demod0_X,li_a.demod0_Y)

device_name='test'
instrument_info='test'

sweep_parameter=li_a.out0_amp
start=sweep_parameter()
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
# 2D loop
Same as for the 1D loop, essentially
```python
device_name='test'
instrument_info='test'

sweep_parameter=li_a.out0_amp
start=0
stop=0.1
num=11
delay=0.05

step_parameter=stepper
step_start=0
step_stop=1
step_num=10
step_delay=0.1

loop=qc.Loop(sweep_parameter.sweep(start,stop,num=num),delay=delay).each(*station.measure())
loop_2d=qc.Loop(step_parameter.sweep(step_start,step_stop,num=step_num),delay=step_delay).each(loop)

data=loop_2d.get_data_set(name='{} {}({} {}){} {}({} {}){} with {}'.format(device_name,step_parameter.full_name,step_stop,step_start,step_parameter.unit,sweep_parameter.full_name,stop,start,sweep_parameter.unit,instrument_info))
data
```
After plotting, we can do two things; one, plot the linecuts from the 2D data, and two, export the data for InspectraGadget. Doing the latter for all of your 2D traces is highly recommended!!
```python
pp=qc.Plot()
data.publisher=pp
pp.add(data.li_a_demod0_X,subplot=0)
pp.add(data.timer,title='time',name='time',subplot=1,linecuts=True)
loop_2d.run()

for i in range(len(data.li_a_out0_amp_set)):
    pp.add(data.li_a_out0_amp_set[i],data.timer[i],xlabel='amplitude',xunit='V',ylabel='time',yunit='s',subplot=2)
IGexport(data,z_param='li_a_demod0_X')
```