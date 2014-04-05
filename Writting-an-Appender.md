# Description

These are the steps to add your own appender into the utility.

1. Create the stored procedure for the appender.
2. Integrate the appender in LOG procedure.
3. Change the configuration to declare the appender and use it.

# Stored Procedure

You should create a stored procedure that will be called from the LOG stored procedure. Let's suppose it is called MY_APPENDER. It will have the following IN parameters in this order:

 * `LOGGER_ID ANCHOR LOGDATA.CONF_LOGGERS.LOGGER_ID` (SMALLINT)
 * `LEVEL_ID ANCHOR LOGDATA.LEVELS.LEVEL_ID` (SMALLINT)
 * `MESSAGE ANCHOR LOGDATA.LOGS.MESSAGE` (VARCHAR(512))
 * `CONFIGURATION ANCHOR LOGDATA.CONF_APPENDERS.CONFIGURATION` (XML)

Here, an example:

    /**
     * Description of My Appender
     *
     * IN LOGGER_ID
     *   Identification of the associated logger.
     * IN LEVEL_ID
     *   Identification of the associates level.
     * IN MESSAGE
     *   Descriptive message to write in the log table.
     * IN CONFIGURATION
     *   Any particular configuration for the appender. 
     */
    ALTER MODULE LOGGER ADD 
      PROCEDURE LOG_TABLES (
      IN LOGGER_ID ANCHOR LOGDATA.CONF_LOGGERS.LOGGER_ID,
      IN LEVEL_ID ANCHOR LOGDATA.LEVELS.LEVEL_ID,
      IN MESSAGE ANCHOR LOGDATA.LOGS.MESSAGE,
      IN CONFIGURATION ANCHOR LOGDATA.CONF_APPENDERS.CONFIGURATION
      )
      LANGUAGE SQL
      SPECIFIC P_MY_APPENDER
      DYNAMIC RESULT SETS 0
      MODIFIES SQL DATA
      NOT DETERMINISTIC
      NO EXTERNAL ACTION
      PARAMETER CCSID UNICODE
     P_MY_APPENDER: BEGIN
      -- Body of My Appender.
     END P_MY_APPENDER @

# Integration in LOG

Once you have created your stored procedure, you integrate it in the LOG procedure, where indicated with `>>>` and `<<<` symbols.

    WHEN 6 THEN
     CALL MY_APPENDER(LOG_ID, LEV_ID, NEW_MESSAGE, CONFIGURATION);

# Included in the tables

Once it is integrated, you should change the configuration to indicate the utility to use your appender.

    INSERT INTO LOGDATA.APPENDER (APPENDER_ID, NAME)
      VALUES (6, 'My Appender');

Configure your own appender:

    INSERT INTO LOGDATA.CONF_APPENDERS (NAME, APPENDER_ID, CONFIGURATION, PATTERN)
      VALUES ('My Appender configuration', 6, NULL, '%p: %c => %m');

Associate a logger with your appender:

    INSERT INTO REFERENCES (LOGGER_ID, APPENDER_REF_ID)
      VALUES (0, 2);

Now you are ready to use your appender!