This page describes how Solenopsis works and various concepts.

## Environments
Solenopsis views your orgs in terms of environments.  Why environments versus org?  If you happen to be a developer, its conceivable you are working locally on your file system.  By using the concept of an environment, this encapsulates the notion of an org and your local file system - both are a type of environment.

### Master/Dependent Environments?
The idea of a master and dependent environment depends upon the actions being performed:
* When pushing to an org, you push from a master to a dependent.  Master can either be a local development directory or an org.  If you are using an org, you may want to `pull-full` from the master org prior to pushing out to the dependent as the master org may have changes on it that are not reflected locally (please see Org Representation below for further information).  As a side note, you **_never_** push from a master org to a local file system, instead you consider your local file system as master and pull to it.
* When pulling, you are always pulling from a dependent org - period.  _**There is no way to denote your local file system as a dependent environment!**_

## Org Representation

### Local Files

Solenopsis operates on representations of your org, which are stored locally in the directory found in the property `solenopsis.env.HOME/env/[name]`.  The bracketed `name` represents a value in the space delimited list of values contained in the property `solenopsis.ENVIRONMENTS` which serves two purposes:

1. As a name for the properties file containing your credentials for an org.  All credentials can be found in the directory as denoted in the property `solenopsis.env.credentials.HOME` and named `[name].properties`.  The key/values of the credentials properties can be found below.
2. As the name of the directory to store the contents of your org.  All local copies of orgs are stored in the base directory name found in `solenopsis.env.HOME` - the org copy will be in a child directory entitled `[name]`.

### Explicitly Denote Where to Store Files 

When Solenopsis looks for the files of an environment, it will refer to the property `solenopsis.env.[name].HOME`.  If this property is not defined, it defaults to `[solenopsis.env.HOME]/env/[name]`.

You may notice that we refer to an environment entitled `local`.  This just happens to be the name we chose to denote our local development directory, which becomes our `master` environment.  You can choose any name you wish - but local seemed appropriate.

## When are Properties Loaded?

When you kick off any Solenopsis command, properties are applied in the following order:
* Load those from command line arguments (via -D Ant options).
* Load those from `~/solenopsis.properties`.
* Load those from the operating system.
* Load those from `[solenopsis install dir]/ant/solenopsis-setup.xml`.
* Load those from `[solenopsis install dir]/ant/rh-util.xml`.
* Load those from `[solenopsis install dir]/ant/sfdc-util.xml`.

Properties will not be overridden - so if you define your intention in `~/solenopsis.properties`, your value will "stick."

_Please note:  some Ant properties will not be settable in operating systems as the notation may not adhere to acceptable standards - for example solenopsis.env.HOME is not settable in Linux._

## Credentials Property Structure
All credentials files use the following properties:
* username:  your username for that org.
* password:  your password for that org.
* token:  your security token for that org.
* url:  the URL for login

## Example

Building upon the information above, below is an example representation of a Solenopsis setup/configuration.  You will notice:
* A solenopsis properties file denoting the environments:  one sandbox (`mydev`), a production instance (`prod`) and a local environment (development environment `local`).
* Solenopsis will store both the production org in the directory `/home/myuser/.solenopsis/env/prod` and sandbox in `/home/myuser/.solenopsis/env/mydev`.
* The development directory is `/home/myuser/dev/sfdc/src` and is denoted as the `local` environment and `master`.
* There are two credentials files for the sandbox and production orgs as denoted in the directory `/home/myuser/.solenopsis/credentials`:  `prod.credentials` and `mydev.credenitals`.

<pre>
/
+- home/
   +- myuser/
      +- solenopsis.properties
         +- solenopsis.ENVIRONMENTS   = mydev prod local
            solenopsis.env.HOME       = /home/myuser/.solenopsis
            solenopsis.env.MASTER     = local
            solenopsis.env.DEPENDENT  = mydev
            solenopsis.env.local.HOME = /home/myuser/dev/sfdc/src

      +- .solenopsis/
         +- env/
            +- mydev/
            +- prod/

         +- credentials/
            +- mydev.credentials
               +- username  = foo@alpha.com
                  password  = my-bad-password
                  token     = abCdEfGhIjKlMnOpQrStUv123
                  url       = https://test.salesforce.com

            +- prod.credentials
               +- username  = bar@alpha.com
                  password  = my-extra-bad-password
                  token     = 1234567890AbCdEfGhIjKlMnO
                  url       = https://login.salesforce.com

      +- dev/
         +- sfdc/
            +- src/
</pre>
**_Adding more orgs is as simple as creating a new credentials property file and adding the name to the_** `solenopsis.ENVIRONMENTS` **_property!_**

Please click [here](https://github.com/solenopsis/Solenopsis/wiki/Configuration) for more information on configuration.

 