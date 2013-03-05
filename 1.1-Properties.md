Solenopsis uses a number of Ant based properties.  These properties can be overridden from the command line via Ant -D params.  To do so, its assumed you are calling the `solenopsis.xml` script file manually with Ant.

<table>
<tr><th>Property</th><th>Values</th><th>Default Value</th><th>Description</th></tr>
<tr><td>solenopsis.ENVIRONMENTS</td><td/><td/><td>Space delimited names of orgs.  These will refer to the names of credentials files and environments.</th></tr>
<tr><td>solenopsis.env.HOME</td><td/><td/><td>The root directory where all solenopsis env files exist.</td></tr>
<tr><td>solenopsis.env.credentials.HOME</td><td/><td>[solenopsis.env.HOME]/credentials</td><td>The root directory where all solenopsis credentials files exist.</td></tr>
<tr><td>solenopsis.env.[name].HOME</td><td/><td>[solenopsis.env.HOME]/env/[name]</td><td>The location to store files for an org locally.</td></tr>
<tr><td>solenopsis.temp.DIR</td><td/><td>[java.io.tmpdir]/[user.name]/solenopsis</td><td>Temporary scratch directory solenopsis uses to build things for pushing, pulling, etc.  By default it uses the Java system property, java.io.tmpdir (location for creating temporary files), the Java system property, user.name (user name of current user) and solenopsis.</td></tr>
<tr><td>solenopsis.env.MASTER</td><td/><td/><td>The name from solenopsis.ENVIRONMENTS that represents the master environment from which you will push or pull.</td></tr>
<tr><td>solenopsis.env.DEPENDENT</td><td/><td/><td>The name from solenopsis.ENVIRONMENTS that represents the dependent environment from which you will push or pull.</td></tr>
<tr><td>sf.trace</td><td>true or false</td><td>false</td><td>When calling to Salesforce, will log the SOAP messages to the console.</td></tr>
<tr><td>sf.allowMissingFiles</td><td>true or false</td><td>true</td><td>When deploying, determines if the deploy should fail if files specified in the package.xml are missing from the deployable zip file</td></tr>
<tr><td>sf.runAllTests</td><td>true or false</td><td>false</td><td>If set to true, when deploying run all tests</td></tr>
<tr><td>sf.maxPoll</td><td>Milliseconds</td><td>300</td><td>Number of milliseconds to wait when polling for results of a deployment.</td></tr>
<tr><td>sf.ignoreWarnings</td><td>true or false</td><td>false</td><td>If set to true, any warning and the deployment will fail and rollback.</td></tr>
<tr><td>sf.checkOnly</td><td>true or false</td><td>false</td><td>When deploying, if true will check the validity of deployed files without making any changes.</td></tr>
<tr><td>sf.logType</td><td>Can be one of None, Debugonly, Db, Profiling, Callout, or Detail.</td><td>None</td><td>Debug logging level when running tests.</td></tr>
<tr><td>sf.testClasses</td><td>Space delimited name of test classes</td><td>""</td><td>When running tests, the name of test classes to test.  File names can end in .cls or not.</td></tr>
<tr><td>sf.ignoreFile</td><td>File name</td><td>""</td><td>When pushing/pulling, contains file name patterns of files to ignore.</td></tr>
</table>