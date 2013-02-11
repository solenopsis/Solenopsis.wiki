This page will describe how to use the Python wrapper for Solenopsis once you have configured it.

## Usage

`solenopsis [flags] [command] [params]`

## Flags
<table>
<tr><th>Flag</th><th>Description</th></tr>
<tr><td>-h, --help</td><td>show this help message and exit</td></tr>
<tr><td>-a</td><td>Absolute path should be used</td></tr>
<tr><td>-r</td><td>Relative path should be used</td></tr>
<tr><td>-d</td><td>Make the output very verbose</td></tr>
<tr><td>-v</td><td>Make the output verbose</td></tr>
<tr><td>-f</td><td>Force overwrite</td></tr>
<tr><td>-t</td><td>Run all tests</td></tr>
<tr><td>-e DEPENDENT, --env DEPENDENT</td><td>Change the dependent enviroment</td></tr>
<tr><td>-m MASTER, --master MASTER</td><td>Change master enviroment</td></tr>
<tr><td>-s PATH, --src PATH</td><td>Change the src path</td></tr>
<tr><td>-l HOME, --home HOME</td><td>Change the local.home path</td></tr>
<tr><td>-i SFIGNORE, --ignorefile SFIGNORE</td><td>Change the sfdcignore file</td></tr>
<tr><td>--tmpdir TMPDIR</td><td>Change the temporary directory</td></tr>
<tr><td>--maxpoll MAXPOLL</td><td>Change the maximum amount of time to poll SFDC</td></tr>
<tr><td>--requestid REQUESTID</td><td>The ongoing request id to repoll for</td></tr>
<tr><td>--checkonly</td><td>Will try to validate a deploy, and not do the deploy</td></tr>
<tr><td>--logtype LOGTYPE</td><td>The log type to use</td></tr>
</table>

##Commands
<table>
<tr><th>Command</th><th>Description</th></tr>
<tr><td>push</td><td>Pushes the entire DEPENDENT environment</td></tr>
<tr><td>destructive-push</td><td>Destructively pushes the entire DEPENDENT environment</td></tr>
<tr><td>git-destructive-push</td><td>Destructively pushes what has changed in git</td></tr>
<tr><td>cached-destructive-push</td><td>Destructively pushes the DEPENDENT environment without refreshing the local cache</td></tr>
<tr><td>git-push</td><td>Pushes to the files that have changed in git</td></tr>
<tr><td>pull-full</td><td>Pulls from the DEPENDENT environment using members in package.xml that support the asterisk notation.</td></tr>
<tr><td>pull-full-to-master</td><td>Pulls from the DEPENDENT environment to the MASTER environment.  For members in package.xml that do not support the asterisk notation, the master's files will be denoted appropriately.  These include dashboard, documents, email and reports.</td></tr>
<tr><td>pull</td><td>Pulls from the DEPENDENT environment</td></tr>
<tr><td>pull-to-master</td><td>Pulls from the DEPENDENT environment to the MASTER environment</td></tr>
<tr><td>create</td><td>Creates files to be pushed to Salesforce<ul><li>page</li><li>class</li><li>test</li><li>webservice</li><li>class-trigger</li></ul></td></tr>
<tr><td>config</td><td><ul><li>new credential - Creates a new credential with the wizard</li><li>setup - Runs the interactive setup</li></ul></td></tr>
<tr><td>query</td><td>Runs a SOQL query (requires Python Beatbox)</td></tr>
<tr><td>file-push</td><td>Pushes a space separated list of files</td></tr>
<tr><td>describe-metadata</td><td>Describes a specific metatdata field</td></tr>
<tr><td>list-metadata</td><td>Lists the metadata associated with a type</td></tr>
<tr><td>run-tests</td><td>Runs a space separated list of classes.  If no classes are provided, will run all tests</td></tr>
<tr><td>report-diff</td><td>Reports the difference between two environments (or the environment and disk)</td></tr>
</table>