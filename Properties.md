Solenopsis supports a number of Ant based properties across releases.  These propertie can be overridden from the command line via Ant -D params.  To do so, its assumed you are calling the `solenopsis.xml` script file manually with Ant.

<table>
<tr><th>Property</th><th>Values</th><th>Default Value</th><th>Description</th></tr>
<tr><td>solenopsis.release.VERSION</td><td/><td>Depends on the solenopsis release.</td><td>This is available only to RPM based installations and is computed when the RPM is built.</td></tr>
<tr><td>solenopsis.version</td><td>1.1, 1.2, etc</td><td>1.1</td><td>Allows you to specify which Solenopsis release to use.</td></tr>
<tr><td>sf.version</td><td>24.0, 25.0, 26.0, 27.0, etc</td><td>26.0</td><td>Denotes the version of the Salesforce API to use.</td></tr>
<tr><td>sf.antFile<td><td>N/A</td><td>Absolute path to the Salesforce Ant Migration Tool jar.</td></tr>
</table>