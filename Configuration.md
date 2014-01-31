The configuration of this utility is done via insert/update/delete on a set of tables. There are not properties files or similar things in log4db2, this is just because the utility is code only sql-pl.

Each table except LOGS has a role in the configuration.

# CONFIGURATION

This is a key value table.

* defaultRootLevelId: When there is not a CONF_LOGGERS value for ROOT, this is the level for ROOT.
* internalCache: The loggers could be stored in an associative array that reduces the time of retrieving a logger_id.
* logInternals: This is for developing purposes. Some parts of the code of the utility write logs about their status.
* secondsToRefresh: The configuration could be cached, and this parameter indicates the time necessary to check for new configuration.

# LEVELS

These are the levels of the application. 0 - OFF should always exists, and it does not write logs. any other level is bigger that 0 and consecutive to the preivous number.

The default ones are:

* 1 - FATAL.
* 2 - ERROR.
* 3 - WARN.
* 4 - INFO.
* 5 - DEBUG.

For you own needs, you could eventually need a different set of levels.

# CONF_LOGGERS

This indicates the level for a given logger. Before configure a specific level, ROOT should be defined.

## CONF_LOGGERS_EFFECTIVE

This is an internal table for the utility. The user cannot modified it. The application itself modifies it according to the configuration.

# REFERENCES

Indicates which loggers are active to LOG.
ROOT could not be always active, and you could desire to log only a part of the hierarchy.

# APPENDERS

Types of writting log mechanism. There are 5 by default, but you could create your own appender.

# CONF_APPENDERS

Configuration of the methods to write logs.

# Historical tables

They store the previous values after a modification. This allows to have a trace of the changes of the configuration. This is only available in DB2 10.1.

* CONF_APPENDER_HIST
* CONF_LOGGER_HIST
* LOG_HIST

***
# Wiki
* [Features & characteristics](Features).
* [Installing the utility](Install).
  * [Install the utility from the sources](Install from sources)
* [Using the utility from another application](Usage).
* [Running examples](Examples).
* [FAQs](FAQs).