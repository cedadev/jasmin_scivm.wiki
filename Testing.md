## Capability Testing


To verify that each build maintains compatibility with the needs of our users we maintain a test suite which is run on a clean build before it is deployed.  The test suite is available using the git version control system and over the web:

<img alt="JAP Integration framework" src="https://github.com/cedadev/jasmin_scivm/blob/master/doc/images/jasmin-scivm-doodle.png" width="600px"/>

### Basic infrastructure for creating the jasmin-scivm analysis environment

 - Browse Source
 - Checkout read-only: ``$ git clone https://github.com/cedadev/jasmin_scivm.git``
 - Checkout writable (requires ssh key registration): {{{$ git clone git@proj.badc.rl.ac.uk/git/jasmin_scivm.git}}}
 - [Jenkins build environment](http://jasmin-sci1-dev.ceda.ac.uk:8080) (only available within RAL)

For users external to CEDA who want to contribute tests to the system we suggest you clone the test suite to a public git host (e.g. [GitHub](http://github.com) and ask us to pull the changes.


## Upgrade Procedure 

We maintain a development and a test server for managing the process of upgrading the base science build.  Before a package is installed in production it will be packaged as an RPM on the development server and the result of installing that RPM, along with all RPMs in the next release, will be tested on the test server.  At this point automated acceptance tests can be run to ensure upgrades do not break existing functionality.

We build our own RPMs where a suitable RPM is not available for our target platform (RedHat Enterprise Linux).  Therefore we are not restricted to installing software already available as an RPM.
