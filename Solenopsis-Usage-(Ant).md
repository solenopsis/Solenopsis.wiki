This page describes how to use the Ant scripts for Solenopsis once you have configured it.

## Usage

`ant [-D values] -f [path to solenopsis ant dir]/solenopsis.xml [target]`

## Targets
<table>
<tr><th>Target</th><th>Properties</th><th>Description</th></tr>
<tr><td>git-destructive-push</td><td/><td>Push git related changes from the master environment to the dependent environment (any files removed from git are removed from the dependent env)</td></tr>
<tr><td>git-push<td/><td>Push git related changes from the master environment to the dependent environment</td></tr>
<tr><td>file-push</td><td>sf.files2push="dir1/file1 dir2/file2"</td><td>Manually push files from the master env.  Note the space separated list</td></tr>
<tr><td>file-destructive-push</th><td>sf.files2remove="dir1/file1 dir2/file2" sf.files2push="dir3/file3 dir4/file4"</th><td>Manually remove/push files from the master env.  Note the space separated list</td></tr>
<tr><td>push</td><td/><td>Additive deployment from master environment to dependent environment</td></tr>
<tr><td>destructive-push</td><td/><td>Destructive deployment from master environment to dependent environment.  This will 
</table>