## Why do not use `DBMS_OUTPUT` ##

* Context:
 * The routines exist with output messages.

* Question:
 * Why do I need _log4db2_ instead of continue using `DBMS_OUTPUT`?

* Answer:
 * When you use `DBMS_OUTPUT` you are only writing the message to the system output.
 * With `DBMS_OUTPUT`, you do not have control when the messages are going to be written in Sysout.
 * With `DBMS_OUTPUT`, you do not have other options to write message (persistence, for example).
 * When using `DBMS_OUTPUT`, the configuration does not have a very low granularity, you just active all output, or nothing.
 * When using `DBMS_OUTPUT` you depend on a non-Express-C edition.
 * You need an interactive session to use `DBMS_OUTPUT`. With _log4db2_, you can use from any type of client.
 * `DBMS_OUTPUT` could contaminate real important Sysout messages.
 * The output of `DBMS_OUTPUT` is retrieved once the execution is finished. With _log4db2_ you can see the progress.

This is a good article about what a logging framework should be (focused for Oracle): http://radiofreetooting.blogspot.fr/2005/06/oracle-logging-in-plsql.html

## Uninstall the utility ##

* Context:
 * The utility is already installed in the database.

* Question:
 * How can I uninstall the utility once it is installed on the database, and I do not have the sources on the server.

* Answer:
 * The easiest way to uninstall the application is via the `uninstall` script that is provided in each release.
 * If you do not have this script in your server, you can download any release from https://sourceforge.net/projects/log4db2/files/ and then execute the `uninstall` script.
 * Also, you can copy/paste the code from the forge, and put it in a file and then execute it.
 * Finally, you can try to drop the utility schemas (`logdata`, `logadmin`, `logger_X`), and then check the dependencies.

## Transaction logging ##

* Context:
 * The content of `LOGS` table is not important when a rollback is done.

* Question:
 * How can I improve the performance of writing messages in the `LOGS` table?

* Answer:
 * You can remove the transaction logging capabilities of this table; however, you have to be sure of all possible cases.

For example, if using HADR, that table is not replicated, but in the case of a takeover, the table cannot be accessed. You should be prepared to recreate the table in the old standby-new primary in order to use it.

The same occurs when doing a restore+rollforward, the table will not be accessible.

For more information, please visit: http://pic.dhe.ibm.com/infocenter/db2luw/v10r5/topic/com.ibm.db2.luw.admin.ha.doc/doc/c0006079.html

## Hide _log4db2_ calls for installing but still working. ##

* Context:
 * You have a set of routines and you want to include log some messages.
 * When installing, your routines cannot increases the dependencies to other frameworks.

* Question:
 * Can I use _log4db2_ without including this as a dependency?

* Answer:
 * The only way to not increase the quantity of dependencies at installation time, is by calling other routines dynamically. For example, you can create a global variable in your set of routines that indicates if the logger system is used. In production is FALSE, in development is TRUE. Once the routine passed the TRUE, it will call dynamically _log4db2_ and this will register the messages according your configuration.

The overhead in production (when installing) is just to check a global variable.

## Errors in `db2diag.log` while installing

* Context:
 * You are installing the utility and you are monitoring the diagnostic file.

* Question:
 * What is the meaning of the following messages?

`db2diag.log`:

    2014-08-15-02.09.13.555208+120 I170386E855           LEVEL: Warning
    PID     : 2573                 TID : 139715302909696 PROC : db2sysc
    INSTANCE: db2inst1             NODE : 000            DB   : LOG4DB2
    APPHDL  : 0-18759              APPID: *LOCAL.db2inst1.140810121707
    AUTHID  : ANGOCA               HOSTNAME: angoca-VirtualBox
    EDUID   : 6449                 EDUNAME: db2agent (LOG4DB2)
    FUNCTION: DB2 UDB, relation data serv, sqlr_init_tstat, probe:14696
    DATA #1 : String, 17 bytes
    statHeapAutomatic
    DATA #2 : Boolean, 1 bytes
    true
    DATA #3 : String, 13 bytes
    min_pool_size
    DATA #4 : unsigned integer, 8 bytes
    5536
    DATA #5 : String, 5 bytes
    hpmin
    DATA #6 : unsigned integer, 4 bytes
    2813424
    DATA #7 : String, 5 bytes
    hpmax
    DATA #8 : unsigned integer, 4 bytes
    2813424
    DATA #9 : String, 14 bytes
    stat_heap_size
    DATA #10: unsigned integer, 8 bytes
    17956864

    2014-08-15-02.09.13.555478+120 I171242E618           LEVEL: Warning
    PID     : 2573                 TID : 139715302909696 PROC : db2sysc
    INSTANCE: db2inst1             NODE : 000            DB   : LOG4DB2
    APPHDL  : 0-18759              APPID: *LOCAL.db2inst1.140810121707
    AUTHID  : ANGOCA               HOSTNAME: angoca-VirtualBox
    EDUID   : 6449                 EDUNAME: db2agent (LOG4DB2)
    FUNCTION: DB2 UDB, relation data serv, sqlr_init_tstat, probe:14717
    DATA #1 : String, 6 bytes
    maxMem
    DATA #2 : unsigned integer, 8 bytes
    2147483648
    DATA #3 : String, 7 bytes
    memLeft
    DATA #4 : unsigned integer, 8 bytes
    2147478112

    2014-08-15-02.09.13.555711+120 I171861E537           LEVEL: Warning
    PID     : 2573                 TID : 139715302909696 PROC : db2sysc
    INSTANCE: db2inst1             NODE : 000            DB   : LOG4DB2
    APPHDL  : 0-18759              APPID: *LOCAL.db2inst1.140810121707
    AUTHID  : ANGOCA               HOSTNAME: angoca-VirtualBox
    EDUID   : 6449                 EDUNAME: db2agent (LOG4DB2)
    FUNCTION: DB2 UDB, relation data serv, sqlr_init_tstat, probe:14777
    DATA #1 : String, 9 bytes
    heapspace
    DATA #2 : unsigned integer, 8 bytes
    2813424

    2014-08-15-02.09.13.622733+120 I172399E855           LEVEL: Warning
    PID     : 2573                 TID : 139715302909696 PROC : db2sysc
    INSTANCE: db2inst1             NODE : 000            DB   : LOG4DB2
    APPHDL  : 0-18759              APPID: *LOCAL.db2inst1.140810121707
    AUTHID  : ANGOCA               HOSTNAME: angoca-VirtualBox
    EDUID   : 6449                 EDUNAME: db2agent (LOG4DB2)
    FUNCTION: DB2 UDB, relation data serv, sqlr_init_tstat, probe:14696
    DATA #1 : String, 17 bytes
    statHeapAutomatic
    DATA #2 : Boolean, 1 bytes
    true
    DATA #3 : String, 13 bytes
    min_pool_size
    DATA #4 : unsigned integer, 8 bytes
    5536
    DATA #5 : String, 5 bytes
    hpmin
    DATA #6 : unsigned integer, 4 bytes
    2813424
    DATA #7 : String, 5 bytes
    hpmax
    DATA #8 : unsigned integer, 4 bytes
    2813424
    DATA #9 : String, 14 bytes
    stat_heap_size
    DATA #10: unsigned integer, 8 bytes
    17956864

    2014-08-15-02.09.13.622947+120 I173255E618           LEVEL: Warning
    PID     : 2573                 TID : 139715302909696 PROC : db2sysc
    INSTANCE: db2inst1             NODE : 000            DB   : LOG4DB2
    APPHDL  : 0-18759              APPID: *LOCAL.db2inst1.140810121707
    AUTHID  : ANGOCA               HOSTNAME: angoca-VirtualBox
    EDUID   : 6449                 EDUNAME: db2agent (LOG4DB2)
    FUNCTION: DB2 UDB, relation data serv, sqlr_init_tstat, probe:14717
    DATA #1 : String, 6 bytes
    maxMem
    DATA #2 : unsigned integer, 8 bytes
    2147483648
    DATA #3 : String, 7 bytes
    memLeft
    DATA #4 : unsigned integer, 8 bytes
    2147478112

    2014-08-15-02.09.13.623161+120 I173874E537           LEVEL: Warning
    PID     : 2573                 TID : 139715302909696 PROC : db2sysc
    INSTANCE: db2inst1             NODE : 000            DB   : LOG4DB2
    APPHDL  : 0-18759              APPID: *LOCAL.db2inst1.140810121707
    AUTHID  : ANGOCA               HOSTNAME: angoca-VirtualBox
    EDUID   : 6449                 EDUNAME: db2agent (LOG4DB2)
    FUNCTION: DB2 UDB, relation data serv, sqlr_init_tstat, probe:14777
    DATA #1 : String, 9 bytes
    heapspace
    DATA #2 : unsigned integer, 8 bytes
    2813424


* Answer:
 * They are normal, however the case of these messages is unknown. They are produced when executing the `01-Tables.sql` file, at the end with the lines:

`01-Tables.sql`:

    INSERT INTO REFERENCES (LOGGER_ID, APPENDER_REF_ID)
      VALUES (0, 1);
    RUNSTATS ON TABLE LOGDATA.CONF_APPENDERS ON ALL COLUMNS AND INDEXES ALL;

## Time travel ##

* Context:
 * _Log4db2_ allows to write any kind of message in the logs, and it can be part of a trigger.
 * Time Travel is a DB2 feature that saves the previous values of a table.
 * How to deal with temporal data (not temporary.)

* Question:
 * If _log4db2_ is configured inside a trigger, in a way that the utility records every change on the table (inserts, updates, deletes), what is the advantage of using _log4db2_ instead of Time Travel?

* Answer:
 * The temporal data feature, specifically when using Time Travel - System Time, writes the changes of the row (previous values), but this feature does not keep information about the context of the modification.

With _log4db2_ is possible to record not only the values on the row, but also the context values of the modification, as the user who performed the change, the machine where the sentence was issued, etc. But also _log4db2_ could configured to record only context information.

In addition, the data written by Time Travel - System Time persists on "important" tables. On the other hand, the data stored by _log4db2_ is written as logs, and logs are always considered as deletable if necessary; this means that if they are removed they will not impact the business history.

The conclusion is, the best is to use both. In one side, with Time Travel - System Time you can issue queries to get previous values at a specific time, and the information retrieved could be sensitive, thus it is better that this information is stored in business tables. On the other side, _log4db2_ will store information only about the environment, it will not contain any business information, and in this way the logs can be deleted without problem.

## Performance - Deterministic ##

You can improve the performance of the utility if many of the functions are changed from `NOT DETERMINISTIC` to `DETERMINISTIC`. However, the configuration cannot be changed dynamically which in most of the cases is not a problem. The functions that can be changed to `DETERMINISTIC` are clearly indicated in the code.

# Similar projects #

For DB2

* http://www.ibm.com/developerworks/data/library/techarticle/dm-0601khatri/

For Oracle

* https://github.com/tmuth/Logger---A-PL-SQL-Logging-Utility
* http://sourceforge.net/projects/oraclelog/
* https://code.google.com/p/plsql-commons/wiki/plsql_log
* https://code.google.com/p/log4ora/
* http://code.google.com/p/log4oracle-plsql/
* http://log4plsql.sourceforge.net/
* http://tylermuth.wordpress.com/2009/11/03/logger-a-plsql-logging-and-debugging-utility/ (No code)
* http://oralog.sourceforge.net/

For Sybase and SQL Server

* http://log4tsql.codeplex.com/
* http://sourceforge.net/projects/log4tsql/

Generic database

* http://log4sql.sourceforge.net/
* http://www.codeproject.com/Tips/601849/Logging-error-debug-info-messages-into-log-tables