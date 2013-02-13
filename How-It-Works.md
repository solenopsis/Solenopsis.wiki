This page describes how Solenopsis works and various concepts.

## Environments
Solenopsis views your orgs in terms of environments.  Why environments versus org?  If you happen to be a developer, its conceivable you are working locally on your file system.  By using the concept of an environment, this encapsulates the notion of an org and your local file system - both are a type of environment.

### Master/Dependent Environments?
The idea of a master and dependent environment depends upon the actions being performed:
* When pushing to an org, you push from a master to a dependent.  Master can either be a local development directory or an org.  If you are using an org, you may want to `pull-full` from the master org prior to pushing out to the dependent as the master org may have changes on it that are not reflected locally (please see Org View below for further information).  As a side note, you **_never_** push from a master org to a local file system, instead you consider your local file system as master and pull to it.
* When pulling, you are always pulling from a dependent org - period.  _**There is no way to denote your local file system as a dependent environment!**_

## Org View
Although solenopsis can interact with your org, it uses a locally stored copy of your org.  The 