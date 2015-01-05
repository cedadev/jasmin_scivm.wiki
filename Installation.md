## Virtual Machine

This method is compatible with Windows, OS X and Linux.  You will download a Virtual Machine image and run it within the [VirtualBox](http://virtualbox.org) application.  The VM image is built to include all JASMIN Platform RPMs, general development tools and the Xorg desktop environment.

 1. Download and install [VirtualBox](http://virtualbox.org).  Some linux distributions enable you to install it via their package manager.
 1. Download the latest JASMIN Analysis Platform VM image from the [CEDA Distribution Site](http://dist.ceda.ac.uk/yumrepo/VMS)
 1. Start VirtualBox and select the `File->Import Appliance` menu item.
 1. Follow the instructions for importing the VM image
 1. Configure your virtual hardware using the VirtualBox GUI.  For instance you may want to increase the available RAM or configure shared directories.
 1. Start your VM from the VirtualBox GUI

The resulting virtual machine has a user `vagrant` with password `vagrant`.  The `root` user has the same password.  You can start Xorg with the command `startx`.


<hr/>


## RPMs

To install the JASMIN Analysis Platform RPMs you will need a 64-bit Red Hat Enterprise Linux 6.4 or compatible Red Hat Linux distribution.  The platform is tested regularly on RHEL 6.4 and sometimes on CentOS 6.4.  The RPMs build on those provided by the Fedora Extra Packages for Enterprise Linux (EPEL) project.

### 64-bit Red Hat Enterprise Linux 6.4

 1. Configure the EPEL 6 repository.  Use the RPM below or see the [http://fedoraproject.org/wiki/EPEL EPEL Home Page] for available mirrors.
    ```
    $ rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
    ```
 2. Configure the CEDA repository.  See the [CEDA Yum Repository](http://dist.ceda.ac.uk/yumrepo/RPMS) for the latest configuration RPM.
    ```
    $ rpm -Uvh http://dist.ceda.ac.uk/yumrepo/RPMS/ceda-yumrepo-0.1-1.ceda.el6.noarch.rpm
    ```
 3. Install all platform components
    ```
    $ yum install jasmin-sci-vm
    ```

### 64-bit Centos 6.5

 1. Configure repositories
    ```
    rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
    rpm -Uvh http://dist.ceda.ac.uk/yumrepo/RPMS/ceda-yumrepo-0.1-1.ceda.el6.noarch.rpm
    ```

2. Work around for grib_api issue
    ```
    Edit /etc/yum.repos.d/epel.repo
    Add line
    exclude=grib_api*
    to end of the epel section
    ```


3. Install blas
    ```
    yum install blas
    ```

4. Armadillo problem
    ```
    Download and install armadillo-3.800.2-1.el6.src.rpm
    http://proj.badc.rl.ac.uk/cedaservices/attachment/ticket/670/armadillo-3.800.2-1.el6.src.rpm
    http://proj.badc.rl.ac.uk/cedaservices/attachment/ticket/670/armadillo-3.800.2-1.el6.x86_64.rpm
    rpm --install the above
    or by using 
    yum localinstall armadillo-3.800.2-1.el6.x86_64.rpm
    ```


5. Remove nose and setuptools as these create a conflict with the 2.7 version
    ```
    yum remove python-nose
    yum remove python-setuptools
    ```


6. Install the JAP
    ```
    yum install jasmin-sci-vm
    ```

7. Further information with netcdf and libarmadillo issues on CentOS 6.5 is documented on this [Trac ticket 670](http://proj.badc.rl.ac.uk/cedaservices/ticket/670).

 
If you don't wish to install all JASMIN Analysis Platform components you install packages manually using yum.  To see what packages are available try:
```
$ yum  --disablerepo='*' --enablerepo='ceda' list available
Loaded plugins: fastestmirror
Determining fastest mirrors
ceda                                                     | 2.9 kB     00:00     
ceda/primary_db                                          |  87 kB     00:00     
Available Packages
R.x86_64                              2.10.0-2.el6                          ceda
R-core.x86_64                         2.10.0-2.el6                          ceda
R-devel.x86_64                        2.10.0-2.el6                          ceda
cdo.x86_64                            1.5.6.1-3.ceda.el6                    ceda
cmor-devel.x86_64                     2.8.2-2.ceda.el6                      ceda
emos.x86_64                           000382-1.ceda.el6                     ceda
gdal.x86_64                           1.9.2-1.ceda.el6                      ceda
gdal-devel.x86_64                     1.9.2-1.ceda.el6                      ceda
gdal-doc.noarch                       1.9.2-1.ceda.el6                      ceda
gdal-java.x86_64                      1.9.2-1.ceda.el6                      ceda
gdal-javadoc.noarch                   1.9.2-1.ceda.el6                      ceda
gdal-libs.x86_64                      1.9.2-1.ceda.el6                      ceda
gdal-perl.x86_64                      1.9.2-1.ceda.el6                      ceda
gdal-python27.x86_64                  1.9.2-1.ceda.el6                      ceda
gdal-ruby.x86_64                      1.9.2-1.ceda.el6                      ceda
geos.x86_64                           3.3.6-2.ceda.el6                      ceda
geos-devel.x86_64                     3.3.6-2.ceda.el6                      ceda
gpsbabel.x86_64                       1.4.4-1.ceda.el6                      ceda
grib_api.x86_64                       1.10.0-1.ceda.el6                     ceda
grib_api-devel.x86_64                 1.10.0-1.ceda.el6                     ceda
grib_api-fortran.x86_64               1.10.0-1.ceda.el6                     ceda
grib_api-python27.x86_64              1.10.0-1.ceda.el6                     ceda
hdf.x86_64                            4.2.9-1.ceda.el6                      ceda
hdf-devel.x86_64                      4.2.9-1.ceda.el6                      ceda
hdf5.x86_64                           1.8.9-2.ceda.el6                      ceda
hdf5-devel.x86_64                     1.8.9-2.ceda.el6                      ceda
jasmin-sci-vm.noarch                  1.0-6.ceda                            ceda
libRmath.x86_64                       2.10.0-2.el6                          ceda
libRmath-devel.x86_64                 2.10.0-2.el6                          ceda
libwebp.x86_64                        0.2.1-1.ceda.el6                      ceda
ncBrowse.noarch                       1.6.5-2.ceda.el6                      ceda
nco.x86_64                            4.2.1-2.ceda.el6                      ceda
nco-devel.x86_64                      4.2.1-2.ceda.el6                      ceda
ncview.x86_64                         2.1.2-1.ceda.el6                      ceda
netcdf.x86_64                         4.2.1-3.ceda.el6                      ceda
netcdf-c++.x86_64                     4.2-1.ceda.el6                        ceda
netcdf-c++-devel.x86_64               4.2-1.ceda.el6                        ceda
netcdf-devel.x86_64                   4.2.1-3.ceda.el6                      ceda
netcdf-fortran.x86_64                 4.2-1.ceda.el6                        ceda
netcdf-fortran-devel.x86_64           4.2-1.ceda.el6                        ceda
octave.x86_64                         6:3.6.4-1.ceda                        ceda
octave-devel.x86_64                   6:3.6.4-1.ceda                        ceda
octave-doc.noarch                     6:3.6.4-1.ceda                        ceda
octave-octcdf.x86_64                  1.1.5-1.ceda.el6                      ceda
python27.x86_64                       2.7.3-1.ceda.el6                      ceda
python27-Cython.x86_64                0.17.3-1.ceda.el6                     ceda
python27-Jug.noarch                   0.9.3-1.ceda.el6                      ceda
python27-Pydap.noarch                 3.1.RC1-2.ceda.el6                    ceda
python27-Pygments.noarch              1.5-2.ceda.el6                        ceda
python27-Shapely.x86_64               1.2.16-2.ceda.el6                     ceda
python27-basemap.x86_64               1.0.5-4.ceda.el6                      ceda
python27-cartopy.x86_64               0.7.0-2.ceda.el6                      ceda
python27-cdat_lite.x86_64             6.0rc2-2.ceda.el6                     ceda
python27-cf.noarch                    0.9.6-2.ceda.el6                      ceda
python27-cmor.x86_64                  2.8.2-2.ceda.el6                      ceda
python27-ipython.noarch               0.14_dev_ceda.1-3                     ceda
python27-iris.noarch                  1.3.0-2.ceda.el6                      ceda
python27-jasmin_cis.noarch            0.6-1.ceda.el6                        ceda
python27-matplotlib.x86_64            1.2.0-1.ceda.el6                      ceda
python27-netCDF4.x86_64               1.0-2.ceda.el6                        ceda
python27-nose.noarch                  1.2.0-3.ceda.el6                      ceda
python27-numpy.x86_64                 1.7.0-2.ceda.el6                      ceda
python27-pyhdf.x86_64                 0.8_1-2.ceda.el6                      ceda
python27-pyke.noarch                  1.1.1-1.ceda.el6                      ceda
python27-pyzmq.x86_64                 2.2.0.1-3.ceda.el6                    ceda
python27-rpy2.x86_64                  2.2.6-2.ceda.el6                      ceda
python27-scipy.x86_64                 0.12.0-2.ceda.el6                     ceda
python27-setuptools.noarch            0.6c12dev_r88846-1.ceda.el6           ceda
python27-shapefile.x86_64             1.1.4-1.ceda.el6                      ceda
python27-tornado.noarch               2.4-2.ceda.el6                        ceda
python27-virtualenv.noarch            1.8.2-2.ceda.el6                      ceda
tkdiff.noarch                         4.2-1.ceda.el6                        ceda
udunits.x86_64                        2.1.24-2.ceda.el6                     ceda
udunits-devel.x86_64                  2.1.24-2.ceda.el6                     ceda
umutil.x86_64                         20130102-1.ceda.el6                   ceda
xconv.x86_64                          1.91-3.ceda.el6                       ceda
```
