In LoSoTo a selection can be _global_ or _local_ and there are 4 different ways to perform a selection.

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