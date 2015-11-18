Review the information below and take the appropriate action.

### Configuration file issues
The sample application uses one or more connector definition configuration files, which are located in `src/main/resources/META-INF/`. If there's a problem accessing or processing the files, one of the following error messages is displayed in the web console:

> The configuration file _config_file_name_ could not be loaded.

* Action:
  * Verify that `src/main/resources/META-INF/<config_file_name>` is present.
  * Re-build and re-deploy the application.

> The configuration file _config_file_name_ could not be processed due to a JSON parsing error: _parser error message_

* Action:
  * Open `src/main/resources/META-INF/<config_file_name>` and address the issue reported by  _parser error message_.
  * Re-build and re-deploy the application.

> The configuration file _config_file_name_ contains _error_count_ invalid connector definition(s). 

* Action:
  * Display the Cloud Foundry console log file.

    ``` 
    > cf logs on-prem-data-source-access-test --recent
    ```

  * Locate the following entries:

    ``` 
        [err] Connector entry <number>:
        [err] Property <property_name> is empty or missing.
    ```

  * Correct the issue(s) in `src/main/resources/META-INF/<config_file_name>`.
  * Re-build and re-deploy the application.

### JDBC driver issues
The Java application uses a JDBC driver to access relational data sources. The driver being used is defined by the _driver_ property in `src/main/resources/META-INF/rdbms_config.json`.

> Unable to load the JDBC driver _driver_class_name_ for on-premises _data_source_type_ database.

* Action:
  * Verify that the specified class name is correct.
  * Verify that the appropriate driver library (JAR file) is located in `src/main/webapp/WEB-INF/lib`

> Failed to connect to on-premises DB2 database. [...] The version of the IBM Universal JDBC driver in use is not licensed for connectivity [...] To connect to this server, please obtain a licensed copy of the IBM DB2 Universal Driver for JDBC and SQLJ. 

* Action:
  * To connect to DB2 for Linux, Unix and Windows or DB2 for z/OS database servers you need to package the appropriate license JAR file (named `db2jcc[4]_license_cu.jar` and `db2jcc[4]_license_cisuz.jar`, respectively) with your application. This sample application does not include the license files.
  * Locate the appropriate license file in your DB2 or DB2 Connect installation media. 
  * Copy the license file into the `src/main/webapp/WEB-INF/lib` directory.
  * Rebuild the war file by running _ant_ or _mvn_.
  * Re-deploy the application to Bluemix.

### Data source connectivity issues
A connectivity test can fail for various reasons. Verify the following:
 * Make sure the *jdbcUrl* property is set in the user-provided service. This sample application uses a JDBC driver to connect to the data source.
 * The _Secure Gateway destination configuration_ (e.g. host name,ip address,port number) in Bluemix is correct.
 * The _Secure Gateway client_ is running in your local environment.
 * The _Secure Gateway client_ Access Control List (ACL) in your local environment allows access to the data source. A message like the following is displayed in the log file (`/var/log/securegateway/client_console.log`) or console window if access is denied: 

   ```
    Connection #x to destination nnn.nnn.nnn.nnn:pppp refused due to Access Control List
   ```
 * The firewall in your local environment is not blocking access.


