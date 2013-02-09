# Welcome
Welcome to the Solenopsis wiki!
## What does Solenopsis mean?
The word "solenopsis" refers to the genus name for red ants.  Why red ants?  This project started at Red Hat as a means to simplify development and deployment to Salesforce.  Initially, the Force.com Migration Tool was chosen which is built on top of Ant.  It seemed natural to choose a name that indirectly gave credit to Red Hat:  developed at Red Hat...built on top of Ant...red ant...Solenopsis!  We continue to use the name Solenopsis as its a unique name and maintains that close tie to Red Hat.  The developers were elated to be afforded the opportunity to take this in-house project to a publicly available open source project.  Red Hat++
## So what is it?
Solenopsis is a command line interface for deploying (pushing) to a Salesforce organization as well as retrieving (pulling) the contents from an organization.  Where the Force.com Migration Tool provides very simple deploy and retrieval functionality, Solenopsis adds value by:
* Facilitating org synchronization with a "master" representation.  Solenopsis can detect modifications, additions and deletions to an org and automatically build the appropriate manifests for deployment (package.xml and destructiveChanges.xml) as well as a deployable artifact containing those manifests, deploying for you.  Using the Force.com Migration Tool requires one to manually build those manifest files and deployable (for example a zip file) which you then push to your org (either from your own custom Ant script or some other mechanism).
* Selectively push files to an org.  You can easily express files to push out to an org.  The Force.com Migration Tool requires you to build your own manifest files (package.xml) that contain those entries.
* Selectively remove files from an org.  With the Force.com Migration Tool, you have to construct the appropriate manifest (destructiveChanges.xml) and push this out to your org.
* Execute test(s).  You can express, on the command line, which tests you'd like run in your org.  Using the Force.com Migration Tool, you must spell out in an Ant script which tests to run.

