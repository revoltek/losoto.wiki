A parset in losoto is a list of parameters divided into steps. At the beginning of the parset there are parameters not included into any step and they are global values, usually these are selections criteria and the number of CPUs for the multi-thread operations.

Example:
```
Ncpu = 10
ant = RS*

[step1]
operation = PLOT
option1 = xxx
option2 = 3
option3 = a,b,c

[step2]
operation = FLAG
option1 = False
```
## Parameters
Parameters in LoSoTo parsets are of different types:

* Integer: simple integers as `3`.
* Float: simple floats as `4.6`, one can use also an integer.
* Boolean: `1`, `yes`, `true`, and `on` return "True"; `0`, `no`, `false`, and `off` return "False".
* String: may or may not be included within `'` or `"`.
* Arrays: is a list of comma-separated values. May or may not be included within `[]`. Arrays can be of integers, floats, booleans, or strings.

Everything before the "=" is **not** case sensitive.