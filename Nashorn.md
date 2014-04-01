## Nashorn scripting

* start with `jjs -cp ... - scripting`
* in scripting mode everything in back quote (>>alt<< + 096) will be executed on the command line
* nashorn scripting files started with `#!` [Oracle Docu](http://docs.oracle.com/javase/8/docs/technotes/guides/scripting/nashorn/shell.html)
* extensions to ECMA [Oracle Documentation](https://wiki.openjdk.java.net/display/Nashorn/Nashorn+extensions)


## Java Classloaders

* You can only get resources by using a class in the same classloader  
`com.Main.class.getResource('/com/Main.class');` returns the resource

* general purpos class loaders seem not to be available
 * `java.lang.Thread.currentThread().getContextClassLoader().findResource("/com/Main.class")` returns null
 * `java.lang.ClassLoader.getSystemClassLoader().getResource("/com/Main.class")` retruns null

## Nashorn tooling
* [Avatar.js](https://avatar-js.java.net/) Node API and lightwight MVC Framework? for Nashorn. should run all major frameworks for node including grunt
