**DRAFT**

## JAP Release process

### Components

* http://proj.badc.rl.ac.uk/cedaservices/wiki/JASMIN/AnalysisPlatform: The wiki
page managing requests for enhancements, upgrades and bug fixes to JAP
[TODO: replace]
* jasmin_scivm.git (http://github.com/cedadev/jasmin_scivm.git): A git
repository which contains:
  * All spec files used to build CEDA RPMs
  * Tools for deploying the RPMs and building support wiki pages.
  * A test suite which verifies certain tools are installed correctly
  * builder.jc.rl.ac.uk: where RPMs are built from the jasmin_scivm.git
repository.  A cron job runs on this host to update the JAP wiki with a list
of all RPMs and their versions.
  * jasmin-*-vm.rpm: The meta-rpms which trigger the installation of all JAP
  RPMs
  * yumit.jc.rl.ac.uk: The internal RPM repository from which JASMIN VMs install
RPMs
  * dist.ceda.ac.uk: The external RPM repository from which external systems can
use JAP RPMs.  A cron job runs on this host to sync any RPMs that are
dependencies of a jasmin-*-vm.rpm meta-rpm from yumit to this repository.
  * jasmin-sci1-dev.ceda.ac.uk: Where RPMs are evaluated prior to installing
across JASMIN.  This host runs the Jenkins service below.
  * http://jasmin-sci1-dev.ceda.ac.uk:8080: an instance of jenkins which
  executes the test suite packaged in the jasmin_scivm repository.
  * jasmin-sci1-test.ceda.ac.uk: A publicly accessible scivm where the upcoming
release of JAP is installed prior to roll-out across JASMIN.  Users can login
to jasmin-sci1-test to use new JAP features or test whether the next release is
compatible with their software.

### Roles
* The JAP Release Engineer is responsible for building the JAP RPMs and
maintaining the public RPM repository.  They prepare the release notes for each
release and ensure users are notified of new releases.  They work with the JAP
Deployment Engineer to ensure JAP is deployed on the JASMIN infrastructure.
* The JAP Manager is responsible for prioritising enhancements and bugs to be
worked on for the next release.  They maintain the JAP documentation, testing
framework and issue tracking system.  The JAP manager [community]
* The JAP Deployment Engineer deploys releases of JAP on across the JASMIN
infrastructure

### What should happen
1. Someone raises a ticket on the JAP wiki to add or upgrade a tool.
2. JAP Manager prioritises the ticket and assigns JAP Release Engineer to build
the RPM. JAP Manager, in consultation with the requester, adds to the test
suite to test correct operation of the RPM.
3. JAP Release Engineer creates the SPEC files and the RPM and SRPM packages.
He/she installs it on builder.jc.rl.ac.uk.  He/she does minimal testing to
confirm the tool seems to run.
4. JAP Release Engineer commits the SPEC file, and any patches to the external
source, to  git and pushes these changes to the public git repository.
5. JAP Release Engineer triggers the test suite through Jenkins.
He/she verifies that there is no degradation in the test score.
6. When any immediate tickets are done and JAP Manager agrees we are ready to
prepare a release JAP Release Manager rebuilds the meta-rpm.  The meta-rpm is
pushed to yummit, which triggers upload to dist.ceda.ac.uk, and installed on
jasmin-sci1-test.  
7. AI or SP run the test suite manually on jasmin-sci1-test to verify there are
no unexpected failures.
8. AI prepares release notes for the next version of JAP.  These notes are
displayed on the wiki and emailed to the jasmin-users list. The notes state
that users can start evaluating the new release on jasmin-sci1-test and that an
update of the whole system will be scheduled shortly.
9. Patch-responsible managers of JAP VMs are informed we want to make a new
release and a date is set for deployment.  This will include PC and CdCN.
The date of upgrade is announced on the jasmin-users list.
10. Patch-responsible managers of JAP VMs and LOTUS upgrade on the agreed date.
11. We announce the completed installation of the next version of JAP to the
jasmin-users mailng list.