Python
The python tools for CFS++ are cfs_utils.py and optimization_tools.py. There is no seperate documentationa available. It helps to work with the eclipse plugin pydev and use ipython as interactive shell.

Many python functions shown here as examples have additional attributes, it helps to check at least these functions in the source code!
Thresholding
This conveverts a continous design to a binary design with a desired volume fractions. Note that it is not possible to threshold to an arbitrary volume fraction if there is not enough intermediate density in the input density.

# use the functions from optimization_tools
from optimization_tools import *

# load the continuous density file as Python array
d = read_density("mech2d.density.xml")

# t is the binary design, v the threshold value. If you skip v, t becomes a tuple
# d is the input design
# 1e-3 the value the the rho_min is set to
# .5 is the target value
# 3 is the penalty parameter
t, v = auto_threshold_filter(d, 1e-3, .5, 3)
 
# see optional attributes
write_density_file("th_mech2d.density.xml", t)

Take care that the physical lower design is correct!