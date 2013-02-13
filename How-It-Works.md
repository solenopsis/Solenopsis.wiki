This page describes how Solenopsis works and various concepts.

## Environments
Solenopsis views your orgs in terms of environments.  Why environments versus org?  If you happen to be a developer, its conceivable you are working locally on your file system.  By using the concept of an environment, this encapsulates the notion of an org and your local file system - both are a type of environment.

### Master/Dependent Environments?
The idea of a master and dependent environment depends upon the actions being performed:
* When pushing to an org, you push from a master to a dependent.  Master can either be a local development directory or an org.  If you are using an org, you may want to `pull-full` from the master org prior to pushing out to the dependent as the master org may have changes on it that are not reflected locally (please see Org Representation below for further information).  As a side note, you **_never_** push from a master org to a local file system, instead you consider your local file system as master and pull to it.
* When pulling, you are always pulling from a dependent org - period.  _**There is no way to denote your local file system as a dependent environment!**_

## Org Representation
Solenopsis operates on local representations of your org, which are stored locally in the directory found in the property `solenopsis.env.HOME/env/[name]`.  The bracketed `name` represents a value in the space delimited list of values contained in the property `solenopsis.ENVIRONMENTS` which serves two purposes:

1. As a name for the properties file containing your credentials for an org.  All credentials can be found in the directory as denoted in the property `solenopsis.env.credentials.HOME` and named `[name].properties`.  The key/values of the credentials properties can be found below.
2. As the name of the directory to store the contents of your org.  All local copies of orgs are stored in the base directory name found in `solenopsis.env.HOME` - the org copy will be in a child directory entitled `[name]`.

## Credentials Property Structure
All credentials files use the following properties:
* username:  your username for that org.
* password:  your password for that org.
* token:  your security token for that org.
* url:  the URL for login

As an example:<br/><br/>
username = foo@alpha.com<br/>
password  = my-bad-password<br/>
token     = abCdEfGhIjKlMnOpQrStUv123<br/>
url       = https://test.salesforce.com<br/>

**_Adding more orgs is as simple as creating a new credentials property file and adding the name to the_** `solenopsis.ENVIRONMENTS` **_property!_**

## What is the solenopsis.env.[name].HOME property?
 

