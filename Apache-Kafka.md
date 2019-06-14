# Distributions
## Apache Kafka
Apache Kafka is a community distributed streaming platform capable of handling trillions of events a day. 

## Confluent Platform
The Confluent platform includes Apache Kafka with a number of community and commercially licensed features to get the most out of Apache Kafka.

# Kafka-Connect
Kafka Connect, an open source component of Apache Kafka, is a framework for connecting Kafka with external systems such as databases, key-value stores, search indexes, and file systems.

## Kafka Connectors
Connectors are responsible for moving data in and out of Kafka.
Confluent Developer guide for writing custom connectors.

## Simple Message Transform (SMT)
* Transform is a configurable action for a connector used to apply a simple transformation on the message.
* A transform is a simple function that accepts one record as input and outputs a modified record.
* Transform are chained.
* More complex transformations and operations that apply to multiple messages are best implemented with Kafka Streams

## Kafka-Connect Features
* A common framework for Kafka connectors
* Distributed and standalone modes 
* REST interface 
* Automatic offset management 
* Distributed and scalable by default
* Streaming/batch integration 
* Exception Handling in Kafka-Connect 
* Source Connector Error Configuration

## Debugging
Kafka connect can run with debug mode enabled. The start up scripts rely on a few environment variables to be set in order to run the service in debug mode:

* Enable default debug options: 
  * export KAFKA_OPTS=true
  * results: -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005
* Override suspend flag and port:
  * export DEBUG_SUSPEND_FLAG=y
  * export JAVA_DEBUG_PORT=5009

### IntelliJ IDEA
Attach running process of connector service in IntelliJ for debugging within you IDEA. 

* First import the connector plugins you have configured and transform projects as Intellij modules 
* Debugging a local running instance of Kafka connect:
  * Run the connector service locally from Kafka startup scripts with Debug enabled
  * Within IntelliJ main menu, choose Run | Attach to Process or press Ctrl+Alt+F5
  * From the list of available processes, select the running Kafka connect process
* Debugging a remote running instance of Kafka connect:
  * Ensure the remote instance is running with debug options set
  * Within IntelliJ main menu, choose Run | Edit configurations
  * Chose the plus (+) icon
  * Select Remote 
  * In configuration edit the host field and port to reflect the remote running instance settings
  * Include classpath module for local workspace
  * On saving the configuration you should be able to debug with this configuration now

# Kafka Streams
Kafka Streams is a client library for building applications and microservices, where the input and output data are stored in Kafka clusters. It combines the simplicity of writing and deploying standard Java and Scala applications on the client side with the benefits of Kafka's server-side cluster technology.

## Features
* Elastic, highly scalable, fault-tolerant
* Deploy to containers, VMs, bare metal, cloud
* Equally viable for small, medium, & large use cases
* Fully integrated with Kafka security
* Write standard Java and Scala applications
* Exactly-once processing semantics
* No separate processing cluster required
* Develop on Mac, Linux, Windows

# KSQL
KSQL is a Confluent project hosted on Github and licensed under the Confluent Community license.
> KSQL is the streaming SQL engine for Apache Kafka. It provides a simple and completely interactive SQL interface for stream processing on Kafka; no need to write code in a programming language such as Java or Python. KSQL is distributed, scalable, reliable, and real-time. It supports a wide range of powerful stream processing operations including aggregations, joins, windowing, sessionization, and much more. 

## Installation
Confluent KSQL comes packaged with Confluent Apache but it is also possible to build it separately from the source code hosted on Github. Even if you are using Apache Kafka and not Confluent you can still use the KSQL in Confluent for your Apache Kafka installations. Read the KSQL quick start page on Confluent website but keep in mind it assumes you are running Confluent Apache and not Kafka Apache.  

## Running KSQL
To use KSQL, you need to start one or more instances of KSQL Server. You can add more capacity easily by just starting more instances. The following steps can be used to start the KSQL server as well as the KSQL CLI:
* Start Kafka Zookeeper
* Start a broker server
* Start Kafka-Connect with a connector configured to consume data from a source. 
* Start KSQL server
  * Open a command prompt
  * <Location_to_ksql.cmd script>/ksql.cmd server
  * The KSQL server run command reads in a properties file. This is configured in the ksql.cmd script through the KSQL_SERVER_PROPS environment variable. You might need to edit this file or provide your own to match your local environment settings
* Start KSQL CLI
  * Open a command prompt
  * <Location_to_ksql.cmd script>/ksql.cmd cli

## Summary of common commands and queries:

* help - show help message
* exit - Exit CLI
* SHOW TOPICS; - show topics
* SHOW STREAMS; - show current streams
* SHOW TABLES; - show current table
* DROP STREAM; <stream_name> - drop stream
* TERMINATE <query_name>; - terminate running query
* DESCRIBE <stream/table name>; see details of the stream / table schema
* SELECT * FROM <streams>;

# Troubleshooting
## Trace
Running on linux you can use strace command to trace system calls and signals. This can be helpful in seeing what the network is like with the different requests and responses and their detail. To start a kafka service with this command you will need to edit the kafka-run-class script so that you include the strace before the java command, example:

`nohup strace -o /opt/confluent/confluentlogs/strace.out -s 4096 -e trace=network -f $JAVA $KAFKA_HEAP_OPTS $KAFKA_JVM_PERFORMANCE_OPTS $KAFKA_GC_LOG_OPTS $KAFKA_JMX_OPTS $KAFKA_LOG4J_OPTS -Dhttp.nonProxyHosts="localhost|som_other_server" -cp $CLASSPATH $KAFKA_OPTS "$@" > "$CONSOLE_OUTPUT_FILE" 2>&1 < /dev/null &`





 











