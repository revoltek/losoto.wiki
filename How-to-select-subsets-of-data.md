In LoSoTo a selection can be _global_ or _local_ and there are different ways to perform a selection. All selections are made with an option called as the axis name one wants to restrict, e.g. `ant = RS310LBA` or `freq = '123456'`. 

Typical axis names are: time, freq, ant, pol, dir...

### Types of selection

There are 4 different types of selections:

* A single string/number (`ant = RS310LBA`): this restrict the axis to the single value specified.
* A list of values (`ant = RS310LBA,RS410LBA,RS508LBA`): this restrict the axis to those values.
* A regular expression (`ant.regexp = RS*`): this can be used only on strings and follow the rules of the "re" package in python
* A min,max,step selection (`freq.minmaxstep = 0,1e9,100`): this can be a list of 2 or 3 numbers. In the case of 2 numbers, only values within that min/max range (including edges) are considered. If the range exceeded the actual axis values on one side, LoSoTo would consider all available values for that side. If a third number is added, that is the step.

### Global Vs Local selection
One can add selection criteria on the top of the LoSoTo parset, before any step. These are _global_ selections and affect all steps. In each step one can add a _local_ selection, if present it overrides the global value.

An example:
```
Ncpu = 0
ant.regexp = 'RS*'
freq.minmaxstep = [0,120e6,10]

[plot1]
operation = PLOT
soltab = sol000/clock000
axesInPlot = [time]
axisInCol = ant
prefix = plots/clock

[plot2]
operation = PLOT
ant = ''
pol = 'XX','XY'
soltab = sol000/phasek000
axesInPlot = [time]
axisInCol = ant
prefix = plots/clock
```

In this case there is a global selection that restrict the scope of the parset to only remote stations ond only to a subset of frequencies. The first step will therefore follow these restrictions. However, in the second step the restriction of antennas is removed and a new restriction on polarization is added.