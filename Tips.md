## Logging without logger

You can still write a log without specifying any logger. Sometimes, you just want to write a message to the `LOGS` table and you do not care about the hierarchy or similar things. This can be done by using `ROOT` logger, that is always defined in the `CONF_LOGGER_EFFECTIVE`. However, the associated logger level or appender could be configure to not log `ROOT`.

    call logger.error(0, 'My own message without logger');
    call logger.log(0, 3, 'My other message without logger');

You can could also call the procedures without all necessary parameters:

    call logger.log('My own message without logger');
    call logger.log('My other message without logger', lev_id => 2);

By doing this, you do not take advantage of the hierarchy feature, but it is a fast way to use the logging system.

## Hierarchy ##

The process to define a hierarchy could be difficult when you start to use this utility. However, you have to understand why it is useful and how your existent stored procedures are organized.

If your stored procedures are organized by schemas and/or modules, you can define the logger hierarchy based on this current structure.

    DB distribution   |  log4db2 hierarchy
    schema.SP        --> level1.level2 (level1: schema, level2: SP1)
    schema.module.SP --> level1.level2.level3 (level1: schema, level2: module, level3: SP1)

However, your current schemas or modules could not reflect the internal organization of the database. In this case, you need to group the stored procedure and functions by their nature. For example, all routines associated with sells in a level, all from marketing in another. Once you have done that, you can group those already-grouped routines in more specific levels to have a second level in the hierarchy.

    sells
    sells.local
    sells.global
    marketing

Once you have defined this hierarchy, it could change, it should not be rigid but flexible for new levels. Make sure that new developments use this hierarchy.

It is highly recommended to name a given logger with only letters and numbers. Try to not use the percentage sign '%' as part of the name, specially followed by an m (%m).

When using recursion in stored procedures, it is highly recommended to control the exception SQL0724 when the maximum nested levels has been reached. This prevent the stored procedure to finish abruptly and recover the process smoothly

    DECLARE CONTINUE HANDLER FOR SQLSTATE '54038'
      BEGIN
       -- Do something
      END;

## Performance

The utility performance can be improve by changing some properties of the DDL. However, these changes has implications and you should understand them.

 * Many routines have comments indicating which part of the code can be commented out. These parts will reduce some operations that normally are not used and by commenting them, it will reduce the CPU processes.
 * When using LOGS table to write the messages, this table can be configured with NOT LOGGED INITIALLY. However, when you put a table with this feature, the commit could be longer and there are some HARD issues: [InfoCenter](http://pic.dhe.ibm.com/infocenter/db2luw/v10r5/topic/com.ibm.db2.luw.admin.ha.doc/doc/c0006079.html).