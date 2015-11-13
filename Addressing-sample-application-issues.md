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
The Java application uses a JDBC driver to access relational data sources. 

> Unable to load the JDBC driver com.mysql.jdbc.Driver for on-premises MySQL database.

* Action:
  * TODO

### Data source connectivity issues
A connectivity test can fail for various reasons. Verify the following:
 * Make sure the *jdbcUrl* property is set in the user-provided service. This sample application uses a JDBC driver to connect to the data source.
 * The _Secure Gateway destination configuration_ in Bluemix might be incorrect.
 * The _Secure Gateway client_ is running in your local environment.
 * The _Secure Gateway client_ Access Control List (ACL) in your local environment allows access to the data source.
 * The firewall in your local environment is not blocking access.


