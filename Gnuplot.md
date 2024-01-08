gnuplot
gnuplotis an easy plotting tool.

It can be used iteratively or from a script via load "<script file>".

One can plot functions like plot sin(x)but typically one plots tabular textual data file.

The following examples are based on mech2d_cholmod.datcreated by postproc_solver.pyform assignment_2.
The data looks like this: The columns are separated by tabs and are not necessarily properly alligned. Therefore it helps to have the columns numbered in the header file. The first column is the mesh size. We plot the peak memory in megabytes via And the wall-time and cpu-time (both in seconds) via is the short form for and for . labels the line.
head mech2d_cholmod.dat
#(1) mesh (2) wall (3)cpu (4)assemble (5)solver_setup (6)soler_solve (7)memory (8)energy
20 1 0.394145 0.038223 0.00644 0.00031 178.34 9.5322
30 0 0.403057 0.07802 0.016367 0.00169 185.64 9.6798
40 1 0.581269 0.136989 0.025987 0.000969 190.15 9.7775
50 1 0.891969 0.227742 0.03824 0.001435 187.95 9.8556
...





plot "mech2d_cholmod.dat" u 1:7 w l t "memory"


plot "mech2d_cholmod.dat" u 1:2 w l t "wall", "mech2d_cholmod.dat" u 1:3 w l t "cpu"

w lwith linesw lpwith linespoints
t "label"