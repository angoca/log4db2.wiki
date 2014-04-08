##Version 1 - Beta##

* The internal `CONF_LOGGER` representation has been changed. Currently, there is not a synchronization between this table and `CONF_LOGGERS_EFFECTIVE` via triggers. Effective table is now dependent on `CONF_LOGGERS`. All loggers are registered in `CONF_LOGGERS`, and there is not necessity to insert in both tables to change the configuration, just update the logger. With this change, the ER diagram has been change; `CONF_LOGGER_EFFECTIVE` has different relationships.
* Configuration cache was reviewed. Also, Levels, ConfAppenders, References and ConfLoggers are in cache, and they have been included in a set of tests.
* A specific configuration of an appender is associated with level. This allows to send only a set of messages of all allowed. This is another restriction in addition to the logger level. For example, you can configure to write any kind of logs to the table, but send by mail (This appender still does not exist) just lower messages (Fatal and Error). This change has implied the change of the ER diagram.
* The configuration for the appender is with an XML, and it is stored inline to reduce the IO. An XML schema has been created to include this feature, and it has been published in the Web site of this project.
* New appenders were added: NullAppender that just drops-off the message; UTL_FILE_appender that writes the messages in file via the UTL_FILE module.
* The two most important procedures, LOG and GET_LOGGER, check the input values. If the given parameters are wrong, the procedures do not throw error but instead, they adapt them to perform the task. This reduced the risk of throwing unnecessary errors.
* Queries have been tuned with the clauses: Optimized for, Fetch first N rows only and Isolation (With XX).
* New procedure `NEXT_LOGS` allows to see the more recent logs since the last call. This helps to see only the most recent, and the call procedure could be included inside a for and a sleep in the shell to have a similar function to `tail -f`.
* Runstat is executed on all tables as part of the installation process.
* A new procedure was create to register a log (with a hierarchy multilevel) and assign a level directly.
* The triggers check that is not possible to have to same sons of a same father. Also, it checks that a logger cannot be parent of himself.
* The message layout can now include the DB2_SQL_NESTING_LEVEL. This will put the current nesting level where the utility was called.
* The message replacement in the LOG procedure was changed, in order to reduce risks of having layout patterns in the given message.
* DefaultLevel is used as a variable in all code. If you want to change the value, you just need to change it in one place.
* Similar to DefaultLevel, the size limit of the message is not anchored in all parts to LOGS.MESSAGE. All parts of the code are anchored to a constant, and that constant anchors LOGS.MESSAGE. This eases the change of the message size.
* DefaultRootLevelId is used to assign a level where it does not have level, and none of its ascendancy.
* Error codes has changed. Some addition, some movements (I hope this will not happen again), and some deletions.
  * + LG0C3
  * + LG0P1
  * LG002 --> LG0P1
  * LG0C1 --> LG0C2
  * LG0C2 --> LG0C4
  * LG0E2 --> LG0E1
  * LG0E4 --> LG0E2
  * - LG0C3
  * - LGXE1
  * - LG0E3
  * - LG0E5
* All error messages try to have less that 70 characters, or at least part of the reasons are explained in this part. This helps to identify the error when wrapped in another error. Normally, the messages are truncated and that make difficult to identify the problem.
* The installation scripts have the same structure for the following shells: Linux (shell), Windows CMD and Windows PowerShell. Linux scripts do not depend on bash; they are independent and could work on KSH also. In PowerShell, the scripts show the command to load the DB2 profile.
* Also, the triggers' name have been reduced to clearly identify which trigger generate the signals.
* Comments for improve performance have been written: `LOGS` table with Not Logger Initially; Create Array from select via `ARRAY_AGG`.
* The README file explains the files and directories included in the release.
* As part of the documentation, routines and triggers indicate with which suite of tests are tested. This helps to have an idea what is being tested.
* Some files exclusive for development purposes have been excluded of the release version.
* Developers have instruction of how to install the utility from the sources. The documentation is in the Wiki.
* A new set of tests has been created for GetLoggerName.
* The GET_LOGGER procedure has now a limit of levels for the hierarchy. This prevents error of cascade nesting.

##Version 1 - Alpha##

This version contains the first set of features. For this reason this section is empty.

***

# [Wiki](home)

* [Features & characteristics](Features).
* [Installing the utility](Install).
  * [Install the utility from the sources](Install from sources)
* [Using the utility from another application](Usage).
* [Configuring the utility](Configuration).
  * [ER diagram] (ER-Diagram)
* [Running examples](Examples).
* [Error codes](Error-codes).
* [FAQs](FAQs).