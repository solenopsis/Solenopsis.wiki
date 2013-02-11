This page describes how to use the Ant scripts for Solenopsis once you have configured it.

## Usage

`ant [-Dproperty=value]* -f [path to solenopsis ant dir]/solenopsis.xml [target]+`

You may supply:
* Zero or more properties.
* One or more targets.

Any properties defined above will override properties that Solenopsis computes for defaults.  Typically, the one that you may override more often is `solenopsis.env.DEPENDENT`.  Specifically, doing this allows you to operate upon many different environments.

**_Note:  Solenopsis will always compute default properties that are "good enough" in most circumstances._**

## Targets
<table>
<tr><th>Target</th><th>Required Properties</th><th>Optional Properties</th><th>Description</th></tr>
<tr><td>git-destructive-push</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Push git related changes from the master environment to the dependent environment (any files removed from git are removed from the dependent env)</td></tr>
<tr><td>git-push</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Push git related changes from the master environment to the dependent environment</td></tr>
<tr><td>file-push</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT sf.files2push="dir1/file1 dir2/file2"</td><td/><td>Manually push files from the master env.  Note the space separated list</td></tr>
<tr><td>file-destructive-push</th><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT sf.files2remove="dir1/file1 dir2/file2" sf.files2push="dir3/file3 dir4/file4"</td><td/><td>Manually remove/push files from the master env.  Note the space separated list</td></tr>
<tr><td>push</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Additive deployment from master environment to dependent environment</td></tr>
<tr><td>destructive-push</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Destructive deployment from master environment to dependent environment.  Whatever is no longer in the master env will be removed from the dependent.  For example, classes, fields, etc.</td></tr>
<tr><td>report-diff</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Describe the differences between master environment and dependent environment.</td></tr>
<tr><td>pull-full</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Grab complete contents (folder based) from a dependent environment.  For any members in package.xml that do not support the asterisk based notation, will examine the master area for files and denote those there.  These include dashboard, documents, email and reports.</td></tr>
<tr><td>pull-full-to-master</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Grab complete contents (folder based) from a dependent environment to the master.  For any members in package.xml that do not support the asterisk based notation, will examine the master area for files and denote those there.  These include dashboard, documents, email and reports.</td></tr>
<tr><td>pull</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Grab contents (non folder based) from a dependent environment.  This uses the asterisk notation on members that support it in package.xml.</td></tr>
<tr><td>pull-to-master</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Grab contents (non folder based) from a dependent environment to the master.  This uses the asterisk notation on members that support it in package.xml.</td></tr>
<tr><td>run-tests</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td>sf.testClasses="TestClass1 TestClass2" sf.logType="some log type"</td><td>Run tests in a dependent environment without deploying first.  If sf.testClasses is denoted, will run only those tests, otherwise run all tests.  sf.logType can be one of:  None, Db, Profiling, Callout or Detail</td></tr>
<tr><td>generate-objects-csv</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Generate CSVs for objects from the master environment</td></tr>
<tr><td>generate-objects-diff-csv</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Generate a CSV of diffs for objects between the master and dependent environment.</td></tr>
<tr><td>describe-metadata</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Describe all metadata.</td></tr>
<tr><td>list-metadata</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT sf.metadataTypes="Type of metadata"</td><td/><td>List metadata.  sf.metadataTypes should be a space delimited list of the types to list.  For example ApexClass.</td></tr>
<tr><td>envs</td><td>solenopsis.env.MASTER solenopsis.env.DEPENDENT</td><td/><td>Display the envs that solenopsis knows about.</td></tr>
</table>