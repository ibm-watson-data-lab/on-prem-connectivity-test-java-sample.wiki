To enable support for a relational database, such as PostgreSQL:

```` 
$ pwd
/how/do/i

$ git clone https://github.com/ibm-cds-labs/on-prem-connectivity-test-java-sample.git
...
$ cd on-prem-connectivity-test-java-sample

$ cd src/main/resources/META-INF
````

*  Open `rdbms_config.json` in your favorite editor and locate the `connectors` property.

```JSON
 ...
 "connectors": [
   {
   	"url_scheme": "db2",
  	"display_name": "DB2",
   	"driver" : "com.ibm.db2.jcc.DB2Driver",
   	"query" : "SELECT current date FROM sysibm.sysdummy1"	
   },
   {
  	"url_scheme": "mysql",
   	"display_name": "MySQL",
   	"driver" : "com.mysql.jdbc.Driver",
   	"query" : "SELECT current_date"
   }  
 ]
 ...
```
* Append a configuration entry for the desired RDBMS, defining
   * the JDBC URL scheme for the RDBMS (e.g the scheme is `postgresql` in `jdbc:postgresql://host:port/database`)
   * the display name, e.g. `PostgreSQL`
   * the JDBC driver class name, e.g. `org.postgresql.Driver`
   * the test query which is executed in the RDBMS, e.g. `SELECT current_date`. It is recommended to use a read-only query that does not require any special privileges or database objects to be present.

```JSON
 ...
 "connectors": [
   {
   	"url_scheme": "db2",
  	"display_name": "DB2",
   	"driver" : "com.ibm.db2.jcc.DB2Driver",
   	"query" : "SELECT current date FROM sysibm.sysdummy1"	
   },
   {
  	"url_scheme": "mysql",
   	"display_name": "MySQL",
   	"driver" : "com.mysql.jdbc.Driver",
   	"query" : "SELECT current_date"
   },
   {
  	"url_scheme": "postgresql",
   	"display_name": "PostgreSQL",
   	"driver" : "org.postgresql.Driver",
   	"query" : "SELECT current_date"
   }  
 ]
 ...
```

 * Save the updated configuration file.
 * Copy the appropriate JDBC driver library (e.g. postgresql-9.4-1205.jdbc41.jar) to `src/main/webapp/WEB-INF/lib`.

```
$ pwd
/how/do/i/src/main/webapp/WEB-INF/lib

$ ls
...
postgresql-9.4-1205.jdbc41.jar
```

 * Build and deploy the app using the ant or maven build script

```
$ pwd 
/how/do/i/on-prem-connectivity-test-java-sample

$ mvn  
...

$ cf push
```

Follow the instructions in the [tutorial](https://developer.ibm.com/clouddataservices/access-an-on-premises-db2-data-server-from-the-bluemix-cloud/) to configure access to the on-premise RDBMs.


