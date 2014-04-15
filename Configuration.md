The configuration of this utility is done via insert/update/delete on a set of tables. There are not properties files or similar things in _log4db2_, this is just because the utility is coded only in _SQL-PL_.

Each table except `LOGS` has a role in the configuration. Please follow the next link to see a [ER diagram](ER-diagram).

## CONFIGURATION

This is a key-value table.

* `autonomousLogging`: This parameter allows to chose the logging method when using _Tables_ appender. The utility can write in the same transaction, or can be independent of the transaction (autonomous). If a rollback is done in the transaction, with autonomous, the log is written anyway; when using the normal, the message is not written.
* `defaultRootLevelId`: This parameter defines the default 'level' for the root logger. If a given logger does not have a defined level, and root logger is neither defined, this value will be taken into account. In other words, when there is not a value for `ROOT` in `CONF_LOGGERS`, this is the level `ROOT` will have assigned.
* `internalCache`: This value switches the cache on/off. The cache reduces the select operations (IOs) by querying an associative array where the configuration is stored, instead of querying the configuration in the tables each time a call to the utility is issued. This improves the time to retrieve the ID of a logger and the values of the configuration table (this table.)
* `logInternals`: Activates the utility internal logging. This is most used for debugging or developing purposes, when parts of the code write logs about their internal status. Not necessary when using _log4db2_ normally.
* `secondsToRefresh`: Determines the configuration refresh frequency in seconds. The configuration could be modified at any time, and it will be reloaded periodically. The configuration could also be cached, and this parameter indicates the time necessary to check for new configuration.

## LEVELS

These are the levels in the utility. 0 - `OFF` should always exists, and it means that logs are not going to be written. Any other level should be bigger that 0 and consecutive to the previous number (0, 1, 2, ..., no gaps.)

The default ones are:

* 0 - `OFF`.
* 1 - `FATAL`.
* 2 - `ERROR`.
* 3 - `WARN`.
* 4 - `INFO`.
* 5 - `DEBUG`.

For you own needs, you could eventually need a different set of levels. For this purpose, you can modify them, except the 0, as already said, it should always exist. Please use only letter for the level names, and try to not use characters, specially the percentage sign '%'.

## CONF_LOGGERS

This indicates the level for a given logger. `ROOT` should be defined before configuring a specific logger/level, because all loggers are descendants from `ROOT`.

## CONF_LOGGERS_EFFECTIVE

This is an internal table for the utility, and the user cannot modified it. The utility itself modifies it according to the configuration in the `CONF_LOGGERS` table. The table contains the 'effective levels' for each logger, because some intermediate levels could not have been explicitly a declared level in the `CONF_LOGGERS` table.

## REFERENCES

Indicates which loggers are active to write the messages (to log) with which appenders. You could eventually want to log only a part of the hierarchy. `ROOT` could not be always active.

## APPENDERS

In this table, the different types of appenders are defined. Each appender writes the events in different
kind of mechanisms, and each one could have multiple configurations.

There are 2 built-in appenders, 2 more dynamic appenders, and you could also create your own appender.

### Built-In appenders

* **NULL**: Just drops the messages. Good for tests.
* **TABLES**: Writes the log messages directly in the `LOGS` table. This is a pure _SQL PL_ implementation, and it works perfectly with the DB2 Express-C edition. This appender could be executed as an autonomous transaction or not. To define this behavior use the `autonomousLogging` value in the `CONFIGURATION` table.

### Dynamic appenders

* **UTL_FILE**: The log messages are written in an external file. This uses the built-in modules with the same name. This could [not work when using DB2 Express-C edition](http://pic.dhe.ibm.com/infocenter/db2luw/v10r5/topic/com.ibm.db2.luw.apdv.sqlpl.doc/doc/c0053670.html).

### Dynamic appender in the future

* **DB2LOGGER**: This uses the existent logging facility for DB2 written in C. This makes this utility like a wrapper. This mechanism needs the installation of the _DB2_LOGGER_ utility before using it. **TODO** This feature has not been tested.
* **DB2DIAG**: The log messages are written in the _DB2 DIAG_ file. This uses the `db2AdminMsgWrite` function to write in that file. In order to activate this function, it is necessary to put the compiled C file in the DB2 binaries. **TODO** This feature has not been yet implemented.
* **JAVA_LOGGER**: This mechanism sends the messages to a Java Stored Procedure. Depending on the Java Stored Procedure and if there is a _log4j_ or _slf4j_ configuration in the Java code, the logs will be written into files, or other kind of mechanism. **TODO** This feature has not been yet implemented.
* **SMTP**: TODO
* **TEMPORAL_TABLE**: TODO

## CONF_APPENDERS

Specific configuration for the appenders (instances of the appenders.) For each appender there could be different types of configuration (each instance of the same appender has different configuration.) Each appender instance needs the ID of the related appender, the specific configuration (depending on the appender it could be null), and the message layout.

* Null: This appender does not have any configuration. The field is `NULL`.
* Tables: This appender does not have any configuration. The field is `NULL`.
* UTL_FILE: The configuration field indicates the name of the file where the logs are to be written. The configuration should follow the XML Schema indicating the directory and the file.

* DB2logger: The configuration field indicates the stored procedure (with its schema) to call the DB2 logger. **TODO** There are two methods in _DB2LOGGER_, which one will be called.
* db2diag.log: **TODO**
* JavaLogger: The configuration field indicates the name of the external stored procedure (with the schema) to call. The Java stored procedure has to deal with the message (write it to a file, send in a socket, etc.) **TODO**
* **Mail**: TODO
* **TemporalTable**: TODO


### Layout

The layout specifies how messages are written. Depending on the appender, it could take or not into account this configuration.

The possible conversion is the following, and each symbol must be preceded by a percentage sign.

Conversion Word | Effect                                                  
----------------|---------------------------------------------------------
c               | Inserts the name of the logger that calls the utility.
m               | Inserts the application-supplied message.
p               | Inserts the level of the logging event.
C               | Inserts the client hostname.
H               | Inserts the application handle.
I               | Inserts the application id.
L               | Inserts the nesting level.
N               | Inserts the application name.
S               | Inserts the session authorization.

The default layout for the 'Tables' appender, called 'Tables', is: `[%p] %c - %m`. It means, each message will be composed by the logger level, the logger name (it should be routine's name in the logger hierarchy), and finally the message.

## Historical tables **TODO**

They store the previous values after a modification. This set of tables allows to have a trace of the changes in the configuration. This is available since version _DB2 10.1_. In these tables there is nothing to configure.

* `CONF_APPENDER_HIST`
* `CONF_LOGGER_HIST`
* `LOG_HIST`

***
# [Wiki](home)
* [Features & characteristics](Features).
* [Installing the utility](Install).
  * [Install the utility from the sources](Install from sources)
* [Using the utility from another application](Usage).
* Configuring the utility
  * [ER diagram] (ER-Diagram)
* [Running examples](Examples).
* [FAQs](FAQs).
* [Error codes](Error-codes).
* [Change log](Change-log).