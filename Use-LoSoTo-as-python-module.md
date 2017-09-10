This is an example on how to use the operation "clip". Note that the parameters for the clip operation are the same one can select in the parset.

```
from losoto.h5parm import h5parm
from losoto.operations import clip
H = h5parm('file.h5', readonly=False)
soltab = H.getSolset('sol000').getSoltab('amplitude000')
clip(soltab, axesToClip='amp')
```