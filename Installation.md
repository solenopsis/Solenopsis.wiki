## RPM

If you are using an RPM based system, you can build the RPM yourself with `rpmbuild` or you can use our RPM repo by adding the following file to your `/etc/yum.repos.d/` folder.

<pre>[solenopsis]
name=Solenopsis
baseurl=http://rpm.solenopsis.org/
enabled=1
gpgcheck=</pre>

## Source

Follow the directions below carefully.  Variation from these steps may result in a setup that does not work correctly because of the python libraries.

_NOTE: Steps 3 & 4 require root access.  If you are on a sudo enabled system, you can prepend the commands with `sudo` but be warned, user permissions may not be correct in a multi-user scenario_

1. Install the prerequisites of python, ant and optionally python-beatbox
2. Checkout the [repo](https://github.com/solenopsis/Solenopsis) or extract the [zip](https://github.com/solenopsis/Solenopsis/zipball/master)/[tar](https://github.com/solenopsis/Solenopsis/tarball/master)
3. Symlink (or move) the repo to /usr/share/solenopsis/ `ln -s /path/to/checkout /usr/share/solenopsis/`
4. Symlink the solenopsis script into a bin directory `ln -s /usr/share/solenopsis/scripts/solenosis /usr/local/bin/solenopsis`

# Installing ANT libraries

1. Get the ant library from your salesforce instance. Click Your Name -> Setup -> Develop -> Tools, then click Force.com Migration Tool
2. Extract the zip file and place the `ant-salesforce.jar` in `/usr/share/solenopsis/ant/lib`