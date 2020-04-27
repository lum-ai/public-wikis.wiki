## Operational Documentation

### Overview of application

The EidosStreamApp (ai.lum.eidos.kafka.eidos.EidosStreamApp) is a lightweight wrapper
around Eidos.  It processes arguments from the command line and properties files in
order to set up a properly configured Kafka stream.  The stream has access to one
instance of an EidosSystem which can process multiple documents simultaneously,
depending on the number of threads configured (which is in turn influenced by the
number of partitions provided by the producer).  It expects as input a CDR (json) file
and outputs the jsonld string produced by standard Eidos serialization of an annotated
document.  \[There is presently and perhaps temporarily an envelope around this jsonld
output that distinguishes between a successful and a failed reading.\]

### Relevant environment variables

Neither the EidosStreamApp nor Eidos make direct use of any environment variables.
Some underlying library methods may be influenced by environment variables, as is Java
itself, but no variables are required.

The EidosStreamApp can make use of command line parameters.  These are used to override
parameters from configuration files.  The values thought most likely to need to be
changed are those shown here along with their default values:

* app.input.topic = eidos-input
* app.output.topic = eidos-output
* kafka.bootstrap.servers = localhost:9092
* kafka.application.id = eidos-stream
* kafka.num.stream.threads = 1

### Location of configuration files

The app's jar file contains an embedded resource file for the most basic configuration settings:
eidos.stream.properties.  If that file or the command line defines app.properties, then its value
will be used as a properties file to override the default properties.  If there are still further
properties specified on the command line, then they will override anything specified elsewhere.

In the Docker image, an empty eidos.stream.properties file is provided and the values it might
contain after editing will be used if "app.properties=./eidos.stream.properties" or equivalent
is found on the command line.

The configuration settings for Eidos itself are contained in resources causeex.conf and
reference.conf and any resource they explicitly refer to.  It is not expected that these
settings change after the jar file is assembled.

### Location of log files

The log files are configured with logback.xml, which is stored as a resource in the jar file.
Its general messages are logged to both the console and to file ${HOSTNAME}-eidos.log.  Another
log file, ${HOSTNAME}-timer.log, is used for timing information.  \[Logging to file may soon
be suppressed in order to not burden the Docker container.\]
