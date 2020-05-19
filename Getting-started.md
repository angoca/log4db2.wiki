This is a 5 minutes guide to get started with _log4db2_.

# Downloading

You can download _log4db2_from [Releases](https://github.com/angoca/log4db2/releases).

One you have download the file, you need to extract it. In Linux:

`tar -xvf log4db2.tar.gz`

For more information about installing, you can visit:

* [Install](Install) section.
* [Install from sources](Install-from-sources) section.

# Preparing

There is nothing to prepare to install _log4db2_. You just need a small space in the database, and the necessary rights. There are not other tools as prerequisites.

# Installing

First you need to connect to your database:

    db2 connect to mydb

The output is:

       Database Connection Information

     Database server        = DB2/LINUXX8664 11.5.0
     SQL authorization ID   = ANGOCA
     Local database alias   = MYDB

You just need to call the installer. Make sure you use the dot (source) command.

    cd log4db2
    . ./install

The output is something like:

    Installing utility for v10.1
    /home/ext/angoca/workspace/install/log4db2/sql-pl/Tables.sql
    DB20000I  The SQL command completed successfully.

    DB20000I  The SQL command completed successfully.
    
    ...
    
    DB20000I  The SQL command completed successfully.
    
    DB20000I  The SQL command completed successfully.
    
    log4db2 was installed successfully`

For more information about how to install _log4db2_ you can visit:

* [Install](Install) section.
* [FAQs](FAQs) section.

# Calling from code

The basic way to create a log message with _log4db2_ is with an anonymous block:

    db2 -td@

    BEGIN
     -- Variable to keep the logger Id.
     DECLARE logger_id INTEGER;
     -- Generates the logger Id depending on the hierarchy of the name.
     CALL logger.get_logger('com.github.angoca.log4db2', logger_id);
     -- Creates a log message, with a WARN level.
     CALL logger.warn(logger_id, 'First test of log4db2');
    END@

For more information about how to develop code with _log4db2_ you can visit:

* [API](API) section.
* [Examples](Examples) section.
* [Explanatory video](https://www.youtube.com/watch?v=QeZmAiTLqdk)

# Dealing with logs

## Viewing the logs

With the default configuration, the logs are written in a table called LOGS (The schema is not necessary because it is public).

    SELECT level_id, logger_id, varchar(message, 64) message
      FROM logs ;

Also, you can view the logs with the following stored procedure:

    CALL logadmin.logs() ;

## Deleting the logs

Because the default logs are written in a table, the logs are deleted as normal rows:

    DELETE FROM logs ;

## Changing the log levels

There are different levels to log, and this status is kept in the following tables:

    SELECT *
      FROM logdata.conf_loggers ;
    SELECT *
      FROM logdata.conf_loggers_effective;

The CONF_LOGGERS table keeps the configuration, and the CONF_LOGGERS_EFFECTIVE table specifies dynamically the value for each member of the hierarchy.
The CONF_LOGGERS_EFFECTIVE table is changed each time the CONF_LOGGERS table is modified, via triggers.
To change the CONF_LOGGERS table, you just need to perfor UID operations:

    INSERT INTO logdata.conf_loggers
      (logger_id, name, parent_id, level_id) VALUES
      (2, 'com', 1, 2),
      (3, 'github', 2, 3);
    UPDATE logdata.conf_loggers
      SET level_id = 4
      WHERE logger_id = 3;

These changes are not taken immediately, but there is a mechanism that takes into account the values periodically.

## References

For more information about how to administer during the execution of _log4db2_ you can visit:

* [API](API) section.
* [Configuration](Configuration) section.
* [Error codes](Error-codes) section.
* [Examples](Examples) section.
* [Features](Features) section.
* [Explanatory video](https://www.youtube.com/watch?v=QeZmAiTLqdk)
