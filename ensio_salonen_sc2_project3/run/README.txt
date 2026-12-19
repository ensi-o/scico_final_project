First set the input conditions. They must be in the form, where the first line is 
Number of objects Total sim. time Time-step Write-gap Print-gap Input format

Then, if Input format = 0, give the objects' initial conditions in cartesian coordinates
Object number Mass Initial position (x y z) Initial velocity (x y z)
for each object. 

If Input format =/= 0, give the objects' initial conditions in spherical coordinates
Object number Mass r latitude inclination v lat. inc.

Detailed instructions are given in the report in section 3.1 IO.


Second, run the simulation from the terminal from this directory (/run) with the command ./orbitsim


The results are written to the output.xyz -file in the xyz-format.
