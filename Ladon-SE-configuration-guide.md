## Ladon startup properties

|property|meaning|default|
|:---------|:-------------|------:|
|* ladon.home |folder with config (cassandra.yaml) and data|${user.home}/ladon_data|
| ladon.s3.loggingenabled|logging for s3 requests|true|
| ladon.s3.servletthreads|count of parallel s3 requests|10|
| ladon.s3.requesttimeout|timeout for s3 requests|0(off)|
| ladon.s3.validatecontent|validate content after upload|true|
|* ladon.db.nodes|external addresses of all ladon nodes, comma separated|localhost|
|* ladon.db.port|cassandra port for ladon|9042|
|* ladon.db.user|cassandra user|cassandra|
|* ladon.db.password|cassandra password/ DB encryption password|generated uuid|
|* ladon.db.datacenter|cassandra datacenter string|datacenter1|
|* ladon.db.rack|cassandra rack string|rack1|
|* ladon.db.replicationfactor|ladon keyspace replication factor|2|
| server.port|tomcat port for ladon|8080|

There are some properties marked with * that must not be changed after initialization of ladon. They can be changed later but need some manual corrections!

To change default values add them as additional properties to the startup script.
Example:
```
java -Dserver.port=8888 -jar ladon_se_1.0.4.jar
```
----
## Ladon home