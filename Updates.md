_**Page under maintenance 18/5/2015. Current version out of date. Please check again soon.**_

## Release notes for versions of the JAP software stack with installation dates on JASMIN hosts

<!--
__start_of_automated_list__
Do not edit the above line. Also, any manual edits after this comment and before the "end" comment below will be overwritten.
-->

== Version 1.1-25 (install date 2015-02-04) ==

Release notes for JAP 1.1-25.
As previously, all python packages are for use with python 2.7.

Iris, the Met Office's analysis and visualisation tool, is upgraded
to version 1.7.3.

Ferret, the visualisation and analysis environment from NOAA, is added.
(Note: !PyFerret not included.)

The MISR Toolkit (MTK) from NASA is added, allowing access to MISR 
(Multi-angle Imaging !SpectroRadiometer) data.  This includes the Python 
bindings (but not IDL).

In NCL (the NCAR Command Language), a bug is patched in the
shea_util.ncl module.

The Perl module XML::Parser is added.  (This allows users to run the FCM
source code manager from the Met Office, although FCM itself is not added.)

dvipng is added, to support plotting with matplotlib.

glibc-static is added, allowing linking of static executables.


== Version 1.1-24 (install date 2015-02-04) ==

Release notes for JAP 1.1-24. As previously, all python packages are
for use with python 2.7.

CF-Python is upgraded to version 0.9.8.3

Iris, the Met Office's analysis and visualisation tool, is upgraded
to version 1.7.2.

LXterminal is added: a terminal emulator with support for multiple tabs.

MPICH is upgraded from version 2 to version 3; the corresponding
package name has changed from "mpich2" to just "mpich".
To use it, you now need to type "module add mpich-x86_64".
The corresponding python bindings are also upgraded (package now called 
python27-mpi4py-mpich).  To run, type the "module" command as above, then 
for example "mpirun -np 2 python2.7 ./test.py". See programs in the tutorial: 
http://mpi4py.scipy.org/docs/usrman/tutorial.html


== Version 1.1-23 (install date 2014-09-23) ==

Release notes for JAP 1.1-23.  As previously, all python packages are
for use with python 2.7.

Iris, the Met Office's analysis and visualisation tool, is upgraded
to version 1.7.1.

The CF Conventions compliance checker is upgraded.  This was
previously broken following a change in the URL of the standard name
table.

gitk, the graphical Git revision tree visualiser, is provided.

The file transfer utility bbcp (http://www.slac.stanford.edu/~abh/bbcp/)
is provided at version 140414.00.1.  Although this is provided as part
of the analysis platform, please note that any large transfers on
JASMIN/CEMS should use the transfer machines.

The 'pyspharm' and 'windspharm' python libraries are provided for
calculations using spherical harmonics: pyspharm for coordinate 
transformations and windspharm for vector wind field operations. 

The netCDF library is upgraded to 4.3.2, and a bug is fixed affecting
the nc-config script that is used when building some packages that
link to these libraries.

The 'nose' package for performing unit tests in python 2.7 is upgraded
to version 1.3.4.

== Version 1.1-22 (install date 2014-07-11) ==


Release notes for JAP 1.1-22.  (These include changes introduced in 1.1-21,
which was not installed on the production servers.)  Note that all Python
packages are for use with Python 2.7.

IPython is upgraded to version 2.0.0.

The JASMIN Community Intercomparison Suite is upgraded to version 0.7.  
For the JASMIN-CIS and other uses, the Python Imaging Library has been rebuilt
with JPEG support.

The NCAR Command Language (NCL) has been added - see http://www.ncl.ucar.edu/

The PyGTK library is provided to allow users to create simple GUIs.

The "leafpad" editor is added as a lightweight Notepad-like text editor and
gedit is deprecated.  Available text editors are now documented in the FAQ at
http://proj.badc.rl.ac.uk/cedaservices/wiki/JASMIN/FAQ

The perl-core package has been added (as is required to build the JULES
environment model).

The grib-api libraries are upgraded to 1.12.1.

The gsl-devel and gsl-static packages have been added, to allow compiling code
with the GSL package.

<!--
__end_of_automated_list__
Do not edit the above line. Also, any manual edits before this comment and after the "start" comment above will be overwritten.
-->
