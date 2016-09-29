We can use flight recorder to profile Reach.

https://docs.oracle.com/javacomponents/jmc-5-4/jfr-runtime-guide/run.htm#JFRUH164

In order to do so, we can add this to `.sbtopts`:

```
-J-XX:+UnlockCommercialFeatures
-J-XX:+FlightRecorder
-J-XX:FlightRecorderOptions=defaultrecording=true,dumponexit=true
```