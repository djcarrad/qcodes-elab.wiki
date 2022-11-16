```python
import matplotlib.pyplot as plt
import numpy as np
from matplotlib import cm

plt.rcParams["font.family"] = "Arial"
plt.rcParams['axes.linewidth'] = 1.5
font_size=10
label_size=10
```
If you want to plot inline:
```python
%matplotlib inline
```
for the pop-out window with fancy controls
```python
%matplotlib qt
```
The below creates a colourplot with colourbar.
```python
fig, (ax1, cax)=plt.subplots(nrows=1,ncols=2,figsize=(8,4),dpi=300,gridspec_kw={'width_ratios':[1,0.02]}) #This allows us better control over the colourbar.
fig.tight_layout(h_pad=None, w_pad=-2)
x=data.qdac_ch01_v_set_1[0]
y=data.magnet_z_field_set
z=data.resistance_1_7
sdbs=ax1.pcolormesh(x,y,z, cmap='hot')#define lower and upper colours vmin=0,vmax=1000)
fig.colorbar(sdbs, cax=cax, orientation='vertical')

cax.yaxis.set_ticks_position('right')
cax.tick_params(which='major', length=4, width=1, labelsize=label_size)
cax.set_ylabel('$R_{xx}$ ($\Omega$)', fontsize=font_size, labelpad=20, rotation=270)

ax1.set_xlabel('$V_{g}$ (V)', fontsize=font_size, labelpad=10)
ax1.set_ylabel('$B$ (T)', fontsize=font_size, labelpad=10)
# ax1.xaxis.set_major_locator(matplotlib.ticker.MultipleLocator(0.05))
# ax1.xaxis.set_minor_locator(matplotlib.ticker.MultipleLocator(0.025))
ax1.yaxis.set_major_locator(matplotlib.ticker.MultipleLocator(1))
ax1.yaxis.set_minor_locator(matplotlib.ticker.MultipleLocator(0.5))
ax1.tick_params(axis='both', which='major', direction='out', length=10, width=1, labelsize=label_size)
ax1.tick_params(axis='both', which='minor', direction='out', length=5, width=1, labelsize=label_size)
#ax1.set_ylim([-7.5,-5])
#ax1.set_xlim([8,10])
ax1.set_title(data.location,fontsize=8)
plt.show()
```