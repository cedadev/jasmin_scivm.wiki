# Release notes for versions of the JAP software stack with installation dates on JASMIN hosts

<!--
__start_of_automated_list__
Do not edit the above line. Also, any manual edits after this comment and before the "end" comment below will be overwritten.
-->

## Version 1.1-31 (install date 2016-12-15)

Python packages:

- psycopg2 library added (version 2.6.2). The postgresql client is also installed to support it, but can also be used separately (psql command).
- pandas (data structures) library updated to 0.19.1
- nc-time-axis (netcdftime support for matplotlib axis) added (version 1.0.0)
- EOF analysis package (https://ajdawson.github.com/eofs) added (version 1.2.0)
- PyYAML YAML parser added, (version 3.12)
- cf_units updated to 1.1.3 (and a dependency issue affecting standalone installation is fixed)
- IRIS sample data is added.  Example usage: `import iris; print iris.sample_data_path('GloSea4', 'ensemble_010.pp')`
- pytz (time zones) library added (vesion 2016.10)

Other:

- subversion is updated to 1.8.17 (including development libraries).

## Version 1.1-30 (install date 2016-10-27)

* Updated the Shapely library to 1.5.17 to fix an incompatibility with cartopy / Iris
* Updated CIS (Community Intercomarison Suite) to 1.4.0

## Version 1.1-29 (install date 2016-10-19)


* Python library updates:

 * Matplotlib is updated to 1.5.3 (and cycler to 0.10.0)
  
 * CF python is updated to 1.3.2
  
 * mo_unpack (Met Office packing/unpacking routines for PP files) is
   updated to 3.1.2 and the Python bindings (mo_pack) is added at version
   0.2.0
  
 * Iris is updated to 1.10.0, and related dependent packages updated
   (cartopy to 0.14.2, iris_grib to 0.9.0,
  
 * virtualenv is updated to 15.0.3
  
 * h5py (Python interface to HDF5) is added at version 2.6.0
  

* Other updates:

 * Climate Data Operators (CDO) are updated to 1.7.2.  (This includes a fix
   for a user-reported bug affecting GRIB files.)
  
 * GDAL is updated to 2.1.1
  
 * grib_api (interface to GRIB data files) is updated to 1.17.0 (and the
   pygrib library rebuilt against this version)
  
 * JAGS "a program for analysis of Bayesian hierarchical models" is added
   (http://mcmc-jags.sourceforge.net/) at version 4.2.0), and the R
   interface Rjags (version 4.6).
  
 * The projections library "proj" is updated to 4.9.0
  
 * GNU parallel is added for simple parallelisation. (JASMIN users: this is
   for light usage only; please use Lotus for any intensive parallel jobs.)
  
 * A user-supplied bug-fix for NCL (in shea_util.ncl) has been applied.
   NOTE REGARDING NCL: we are using a binary release from NCAR, which we
   have now discovered is compiled against a later version of the HDF5
   library than what is in the JAP.  This would primarily be an issue when
   using the static libraries provided with NCL in order to compile other
   code, rather than with use of the NCL executable itself.  We aim to
   rectify this by updating HDF5 in the next release and/or building NCL
   from source.  The current small update does not address this (existing)
   issue.

 * R is updated to 3.3.1

 * flex-devel (Libraries for flex scanner generator) is added



## Version 1.1-28 (install date 2016-05-26)

The only package updated is python27-biggus, to version 0.13.0.

Biggus version 0.11.0 was not compatible with the current version of Iris
(1.19.2), and this could lead to incorrect results from some array 
manipulations in Iris.  Apologies for providing incompatible versions.
This JAP release fixes that.

## Version 1.1-27 (install date 2016-04-13)



* SCIENTIFIC SOFTWARE

 * Python packages (for Python 2.7):

   * Add the cf_units package (interface to UDUNITS-2 from
     the Met Office)

   * Update the Climate Model Output Rewriter (CMOR) to
     2.9.2

   * Update the cf-python package from NCAS (for reading,
     writing and processing CF netCDF data) to 1.1.5.

   * Update the Community Intercomparison Suite (CIS,
     previously called jasmin_cis) to 1.3.4.

   * Update IRIS (data abstraction layer from the Met
     Office) to 1.9.2

   * Update numpy (base scientific computing package) to
     1.11.0

   * Update scipy (high level scientific computing tools) to
     0.17.0

   * Add ScientificPython (library of scientific tools)

   * Add pygeode (Python package for dealing with large
     gridded datasets)

   * Add pygrib (interface to GRIB files)


 * Development libraries:

   * Update the netCDF C library to 4.4.0, and the netCDF
     Fortran bindings to 4.4.3.

     * NOTE: this has a new library major version number, so
       users' code dynamically linked to the existing netCDF
       libraries will have to be recompiled.

   * Update the HDF5 (Hierarchical Data Format 5) libraries
     to 1.8.12

   * Add the HDF-EOS5 library for NASA Earth Observing
     System (EOS) data in HDF5 format

   * Add libcdms (the file I/O library from UV-CDAT)


 * Other scientific software

   * Update the Climate Data Operators (CDO) to 1.7.1.

   * Add Emacs Speaks Statistics (ESS) - (add-on for emacs
     editor for interaction with statistical analysis
     programs including R)

   * Add Earth System Modeling Framework (ESMF) - software
     infrastructure for building and coupling models -
     including python bindings

   * Add the nccmp NetCDF Comparison utility.

   * Update the NCAR Command Language (NCL) to 6.3.0.

   * Update ncview (visual browser for netCDF files) to
     2.1.7

   * Add cfview (visualisation tool for CF data from NCAS)

   * Update xconv (data visualisation and conversion tool
     from NCAS) to 1.93

   * Upgrade the Climate and Forecast conventions (CF)
     checker to (2.0.9)

   * Add the netCDF interface to Octave


* OTHER

 * Update the Cython (optimising static compiler for python)
   to 0.24

 * Add p7zip (zip file compression and decompression
   utility)

 * Add xorg-x11-util-macros for building X Windows packages

 * Add the wxGTK (wxWidgets) development libraries

 * Add GTK2 development libraries.


## Version 1.1-26 (install date 2015-09-10)


Python libraries (all with Python 2.7):

* cf-python (for reading, writing and processing CF data) is upgraded
  to version 1.0.3
   
* iris (Met Office analysis and visualisation library) is upgraded to
  1.8.1
   
* cartopy (Met Office library of cartographic tools) is upgraded to
  0.11.0 (although not the current version)
   
*  matplotlib plotting package is upgraded to 1.4.3
   
*  basemap (map plotting package using matplotlib) is upgraded to
   1.0.7
   
*  The jasmin_cis (Community Intercomparison Suite) is upgraded to
   1.0.0
   
*  biggus (virtual large arrays module) is upgraded to 0.11
   
*  setuptools (used for building other packages) is upgraded to 18.2
   

Other tools (which in some cases also include python components):

*  CDO (Climate Data Operators) upgraded to 1.6.9
   
*  the CF compliance checker is ugraded to 2.0.6
   
*  the HDF-EOS2 library is upgraded to 18.1.00 and Fortran support is
   added
   
*  netcdf support is added to the R programming language
   
*  GNU Octave (high level language for numerical computations) is
   upgraded to v4.0.0
      note: to use the netCDF plugin you now need to set the path, with:
           addpath("/usr/share/octave/packages/octcdf-1.1.8")
      we will remove this requirement in a later release if possible
   
*  the GEOS geometry engine is upgraded to 3.5.0
   
*  GRASS (Geographic Resources Analysis Support System) is installed
   
*  GDAL (Geospatial Data Abstraction Library) is upgraded to 2.0.0 (no
   GRASS plugin yet - to come in next update) note that Ruby bindings
   are obsoleted
   
*  diffuse is added - a graphical tool for merging and comparing text
   files
   
*  llvm (Low Level Virtual Machine optimisation tool) is added,
   including development libraries
   
*  tmux (terminal multiplexer) is added
   
*  valgrind (Tool for finding memory management bugs in programs) is
   added
   
*  pdftk (PDF toolkit) is added
   
*  the Image::ExifTool perl module (for manipulating image metadata)
   is added
   
*  JasPer development libraries added


Note to installers on external machines (not relevant to users on JASMIN):
'exclude' line in /etc/yum.repos.d/epel-tier1.repo is no longer required 
and should be removed


## Version 1.1-25 (install date 2015-02-04)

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


## Version 1.1-24 (install date 2015-02-04)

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


## Version 1.1-23 (install date 2014-09-23)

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

## Version 1.1-22 (install date 2014-07-11)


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
