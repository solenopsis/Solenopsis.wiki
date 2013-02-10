There are two ways to configure Solenopsis.  Either with the python script or by editing/creating the configuration files by hand.

## Wizard

If you have not run any solenopsis commands yet, you can just run `solenopsis` and it will walk you through the wizard to create your configuration files.  If you want to add a new configuration you can run `solenopsis config new credential`

The table below explains the fields you will be asked to fill.
<table>
<tr><th>Prompt</th><th>Definition</th></tr>
<tr><td>Please enter your environment name</td><td>This is the human readable name that you provide to your environment.  This will be used in other flags (such as -d) and must be alphanumeric with no spaces</td></tr>
<tr><td>Please enter your salesforce username</td><td>This is the login for the Salesforce environment</td></tr>
<tr><td>Please enter your salesforce password</td><td>This is the password for the Salesforce environment</td></tr>
<tr><td>Please enter your salesforce token</td><td>This is token for the Salesforce environment</td></tr>
<tr><td>Is this a production instance? (Y/N)</td><td>Is the salesforce environment a production or test environment</td></tr>
</table>

## Configuration files

### Primary configuration
The primary configuration file lives in `~/solenopsis.properties` and has the following structure
<pre>solenopsis.ENVIRONMENTS=org1 org2 org3 local
solenopsis.env.HOME=/home/user/.solenopsis/
solenopsis.env.MASTER=local
solenopsis.env.DEPENDENT=org1
solenopsis.env.local.HOME=/home/user/org1/

sf.version = 26.0

sf.ignoreFile = /home/user/org1/.sfdcignore</pre>

<table>
<tr><th>Configuration</th><th>Description</th></tr>
<tr><td>solenopsis.ENVIRONMENT</td><td>A space separated list of environments we can use</td></th>
<tr><td>solenopsis.env.HOME</td><td>The folder that contains the credentials and environment cache</td></th>
<tr><td>solenopsis.env.MASTER</td><td>The master environment.  Most of the time this will be `local`</td></th>
<tr><td>solenopsis.env.DEPENDENT</td><td>The dependent environment.  This is where files will be pushed/pulled from by default</td></th>
<tr><td>solenopsis.env.local.HOME</td><td>The directory to which files will be pulled to</td></th>
<tr><td>sf.version</td><td>(OPTIONAL) The version of the Metadata API that you are using.</td></th>
<tr><td>sf.ignoreFile</td><td>(OPTIONAL) A file that lists out what should not be pushed/pulled from the environment</td></th>
</table>

### Credentials configuration

The sandbox credential configurations are stored in `solenopsis.env.HOME/credentials/`

<pre>username=USERNAME
password=PASSWORD
token=TOKEN
url=https://[test|login].salesforce.com</pre>

<table>
<tr><th>Configuration</th><th>Description</th></tr>
<tr><td>username</td><td>The salesforce username</td></tr>
<tr><td>password</td><td>The salesforce password</td></tr>
<tr><td>token</td><td>The salesforce token</td></tr>
<tr><td>url</td><td>The base url for based on the environment type</td></tr>
</table>