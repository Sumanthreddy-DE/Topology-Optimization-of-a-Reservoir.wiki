
Command Line Options
Go to the available options via cfs --help. You are encouraged to experiment with the options.

An example for calling cfs is cfs -m cantilever2d_20.mesh mech2d_cholmod. The name of the simulation is mech2d_cholmod and the generated output files will start with mech2d_cholmod. As no input xml problem file is given, cfs looks for mech2d_cholmod.xml.

If you want to keep the result files, (eg the .info.xmlfiles) to compare them, use the following schema:
cfs -m cantilever2d_20.mesh -p mech2d_cholmod.xml problem. Now all generated output files start with problem.

An easy way to visualize a mesh file, eg what are the names of named nodes and where are they, ... is by the following option:
cfs -g -m cantilever2d_20.mesh mech2d_cholmod
A .cfs output file is generated but the simulation is omitted, the file content is the mesh. This way the settings in the <pde>section of the problem xml file are not read. 
Save disk space
CFS++ may generate large output files, especially when performing optimization and doing parameter studies. The following steps save a lot of output.
in the simulation part in <storeResults>have in <nodeResult>and <elemResult>no region output
remove the hdf5 output writer
in the optimization part use for <commit>a large stride, eg 9999