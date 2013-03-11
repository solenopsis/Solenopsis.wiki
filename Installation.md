## RPM

If you are using an RPM based system, you can build the RPM yourself with `rpmbuild` or you can use our RPM repo by adding the following file to your `/etc/yum.repos.d/` folder.

<pre>[solenopsis]
name=Solenopsis
baseurl=http://rpm.solenopsis.org/
enabled=1
gpgcheck=</pre>

## Source

### Clone the Git Repo

Follow the directions below carefully.  Variation from these steps may result in a setup that does not work correctly because of the python libraries.

_NOTE: Steps 3 & 4 require root access.  If you are on a sudo enabled system, you can prepend the commands with `sudo` but be warned, user permissions may not be correct in a multi-user scenario_

1. Install the prerequisites of python, ant and optionally python-beatbox
2. Checkout the [repo](https://github.com/solenopsis/Solenopsis) or extract the [zip](https://github.com/solenopsis/Solenopsis/zipball/master)/[tar](https://github.com/solenopsis/Solenopsis/tarball/master)
3. Symlink (or move) the repo to /usr/share/solenopsis/ `ln -s /path/to/checkout /usr/share/solenopsis/`
4. Symlink the solenopsis script into a bin directory `ln -s /usr/share/solenopsis/scripts/solenosis /usr/local/bin/solenopsis`

### Manually Install Using install.sh

Grab a copy of both [install.sh](https://github.com/solenopsis/Solenopsis/blob/master/install.sh) and[uninstall.sh](https://github.com/solenopsis/Solenopsis/blob/master/uninstall.sh).  and execute it.      If you provide no command line arguments, the Git repo will be cloned and all files will be copied and all appropriate symbolic links will be set up for you.

If you have a copy of the Git repo, you can simply execute `install.sh` as follows:
* [directory containing install.sh]/install.sh --local

_Please note:  you need to be root when you run install.sh!_