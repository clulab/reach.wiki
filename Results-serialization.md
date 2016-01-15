We have added a tool to parse papers stored as nxml files in a directory
and serialize the results for later use.

to use the tools you need to configure the paper directory
and the desired serialized filename.

See https://github.com/clulab/reach/blob/82eba40d724e1a6143321f1e4061c88ed6829d35/src/main/resources/application.conf#L51-L53

Note that options can be passed through the command line. Overwriting application.conf is not needed.
Please see https://github.com/typesafehub/config#standard-behavior for more details.

To run the tool type `sbt 'runMain edu.arizona.sista.reach.PaperReader'`

To deserialize the results use `val mentions = PaperReader.load("mentions.ser")`
where mentions is a `Map[String, Vector[Mention]]` where the key is the paper-id
and the value is a vector with all the extracted mentions.