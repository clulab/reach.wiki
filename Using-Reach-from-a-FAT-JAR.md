## Creating a FAT JAR

Reach can be compiled, along with all its required dependencies, into a single JVM JAR file, known as a 'FAT' JAR. To produce a default FAT JAR for Reach:

```
sbt assembly
```  

The resulting FAT JAR will be located in the `target/scala-2.11` subdirectory and will be named with the current project version number and the suffix '-FAT.jar' (e.g., `reach-1.3.5-FAT.jar`)

By default, the Reach FAT JAR runs in 'batch' mode: processing papers from an input directory and producing output into an output directory. Both directories, and many other configuration options, may be specified in the [`application.conf`](https://github.com/clulab/reach/blob/master/main/src/main/resources/application.conf) configuration file. For more information on running Reach over multiple papers ('batch' mode) see the [Running Reach](https://github.com/clulab/reach/wiki/Using-Reach-from-a-FAT-JAR) Wiki page.

The FAT JAR may also be configured to run a different main program. For instance, to produce a FAT JAR which runs the interactive Reach Shell, compile it like this:

```
sbt -DmainClass=org.clulab.reach.ReachShell assembly
```

To produce a FAT JAR which runs a small web service to process files, compile the FAT JAR like this:

```
sbt -DmainClass=org.clulab.reach.export.server.FileProcessorWebUI assembly
```

## Running the FAT JAR

To run the Reach FAT JAR, simply call it from using the Java runtime system:

```scala
sbt "run-main org.clulab.reach.RunReachCLI"
```

# Restart Capability

If the restart capability is enabled by the `restart.useRestart` flag (`true` by default), ReachCLI will append the name of each successfully processed input file (one per line) to a log file (by default `restart.log`). The restart log file is located, by default, in the OUTPUT directory, as Reach might not have write permission on the input directory. When ReachCLI starts up it looks for and reads the restart log file to find which input files it can SKIP. The restart log file can be empty or missing, in which case ReachCLI will process (or reprocess if restarted) all input files. Input files which fail to process are not written to the restart log file. You can manually edit this text file to control which files are skipped during the run.
