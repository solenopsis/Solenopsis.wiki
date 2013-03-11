## Fedora/RHEL Linux
If you want to build your own RPM, we've included both a `solenopsis.spec` file and a `buildrpm.sh` script.  The later simply sets up some environment variables and will utilize `Makefile` (which actually builds the rpm).  _You must first clone the git repo in order to build._

`buildrpm.sh` will allow you to denote what "root" directory where all the rpm build work should be done.  By default it is `~/.solenopsis/rpm`.  As an example, the following will build the RPM files in `/tmp/foo/bar`:

`buildrpm.sh /tmp/foo/bar`

_Please note:_  running this yields `/tmp/foo/bar/rpm`!