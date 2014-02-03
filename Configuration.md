The configuration of this utility is done via insert/update/delete on a set of tables. There are not properties files or similar things in _log4db2_, this is just because the utility is coded only in _SQL-PL_.

Each table except `LOGS` has a role in the configuration. Please follow the next link to see a [ER diagram](ER-diagram).

## CONFIGURATION

This is a key-value table.

* `defaultRootLevelId`: This parameter defines the default level for the root logger. If a given logger does not have a defined level, and root logger is neither defined, this value will be taken into account. In other words, when there is not a `CONF_LOGGERS` value for `ROOT`, this is the level for `ROOT`.
* `internalCache`: This value switches the cache on/off. The cache reduces the select operations (IOs) by querying an associative array where the logger configuration is stored, instead of querying the configuration in the table each time a call is issued. This improves the necessary time to retrieve the ID of a logger.
* `logInternals`: Activates the utility internal logging. This is most used for debugging or developing purposes, when parts of the code write logs about their internal status.
* `secondsToRefresh`: Determines the configuration refresh frequency in seconds. The configuration could be modified at any time, and it will be reloaded periodically. The configuration could also be cached, and this parameter indicates the time necessary to check for new configuration.

## LEVELS

These are the levels of the application. 0 - `OFF` should always exists, and it means that logs are not going to be written. Any other level is bigger that 0 and consecutive to the previous number.

The default ones are:

* 0 - `OFF`.
* 1 - `FATAL`.
* 2 - `ERROR`.
* 3 - `WARN`.
* 4 - `INFO`.
* 5 - `DEBUG`.

For you own needs, you could eventually need a different set of levels, and you should modified them, except the 0 that as already said, it should always exist.

## CONF_LOGGERS

This indicates the level for a given logger. `ROOT` should be defined before configure a specific logger/level.

## CONF_LOGGERS_EFFECTIVE

This is an internal table for the utility, and the user cannot modified it. The application itself modifies it according to the configuration. It contains the effective levels for each logger, because some intermediate levels could not have been explicitly declared.

## REFERENCES

Indicates which loggers are active to write the messages (to log).
`ROOT` could not be always active, and you could want to log only a part of the hierarchy.

## APPENDERS

In this table, the different types of appenders are defined. Each appender writes the events in differents
kind of mechanisms, and each one could have multiple configurations.

There are 5 by default, but you could create your own appender.

* **Pure SQL PL - Tables**: Writes the log messages directly in the `LOG` table. This is a pure _SQL PL_ implementation, and it works perfectly with the DB2 Express-C edition.
* **db2diag.log**: The log messages are written in the _DB2 DIAG_ file. This uses the `db2AdminMsgWrite` function to write in that file. In order to activate this function, it is necessary to put the compiled C file in the DB2 binaries. **TODO** This feature has not been yet implemented.
* **UTL_FILE**: The log messages are written in an external file. This uses the built-in functions with the same name. This does not work when using DB2 Express-C edition. **TODO** This feature has not been yet implemented.
* **DB2 logger**: This uses the existent logging facility for DB2 written in C. This makes this utility like a wrapper. This mechanism need the installation of that utility before using this facility. **TODO** This feature has not been yet implemented.
* **Java logger**: This mechanism sends the messages to a Java Stored Procedure. Depending on the Java Stored Procedure and if there is a _log4j_ or _slf4j_ configuration, the logs will be written into files, or other kind mechanism. **TODO** This feature has not been yet implemented.

## CONF_APPENDERS

Specific configuration for the appenders. For each appender the configuration could be different. Each appender instance needs a need, the ID of the related appender, the specific configuration that depending on the appender could be null, and the layout.

* Pure SQL PL - Tables: This appender does not have any configuration. The field is `NULL`.
* db2diag.log: The configuration field should indicate the name of the external stored procedure (with the schema) to call that invoke the C routine to write in the `db2diag.log`.
* UTL_FILE: The configuration field indicates the name of the file where the logs are to be written.
* DB2 logger: The configuration field indicates the stored procedure (with its schema) to call the DB2 logger.
* Java logger: The configuration field indicates the name of the external stored procedure (with the schema) to call. The Java stored procedure has to deal with the message (write it to a file, send in a socket, etc.)

## Historical tables

They store the previous values after a modification. This allows to have a trace of the changes of the configuration. This is only available in _DB2 10.1_ or more recent versions. In these tables there is nothing to configure.

* `CONF_APPENDER_HIST`
* `CONF_LOGGER_HIST`
* `LOG_HIST`

***
# Wiki
* [Features & characteristics](Features).
* [Installing the utility](Install).
  * [Install the utility from the sources](Install from sources)
* [Using the utility from another application](Usage).
* Configuring the utility
  * [ER diagram] (ER-Diagram)
* [Running examples](Examples).
* [FAQs](FAQs).