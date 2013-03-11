This page describes how to use the `bsolenopsis` shell script.

## Usage

The `bsolenopsis` shell script invokes Ant as if it were a Java application vs using the Ant scripts.  It supports the following command line options:
* _optional:_  --classpath [colon delimited list of jars]
* _optional defaults to 1.8.4:_  --antversion [version number]  
* _optional defaults to /usr/share/solenopsis/ant/solenopsis.xml:_ -f [path to Ant script]/[script name] 
* Any normal Ant command line options

Consider `bsolenopsis` a wrapper script to calling Ant.  You can mostly use it as you do Ant.  As a side note, Solenopsis ships with both Ant 1.8.4 and 1.9.0 (either value can be used with the --antversion command line option).

## 1.1 Examples
* bsolenopsis git-push
* bsolenopsis --classpath /tmp/foo.jar destructive-push
* bsolenopsis --antversion 1.9.0 push
* bsolenopsis -f /home/user/someBuild.xml pull
* bsolenopsis --classpath /tmp/foo.jar --antversion 1.9.0 -f --antversion 1.9.0 full-pull-to-master

