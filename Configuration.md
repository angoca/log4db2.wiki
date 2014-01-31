The configuration of this utility is done via insert/update/delete on a set of tables. There are not properties files or similar things in log4db2, this is just because the utility is coded in only sql-pl.

Each table except LOGS has a role in the configuration.

# CONFIGURATION

This is a key-value table.

* defaultRootLevelId: This parameter defines the default level for the root logger. If a given logger does not have a defined level, and root logger is neither defined, this value will be taken into account. In other words, when there is not a CONF_LOGGERS value for ROOT, this is the level for ROOT.
* internalCache: This value switches the cache on/off. The cache reduces the select operations (IOs) by querying an associative array where the logger configuration is stored, instead of querying the configuration in the table each time a call is issued. This improves the necessary time to retrieve the ID of a logger.
* logInternals: Activates the utility internal logging. This is most used for debugging or developing purposes, when parts of the code write logs about their internal status.
* secondsToRefresh: Determines the configuration refresh frequency in seconds. The configuration could be modified at any time, and it will be reloaded periodically. The configuration could also be cached, and this parameter indicates the time necessary to check for new configuration.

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