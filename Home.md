Log4db2 is a logging utility for DB2 for LUW that uses SQL instructions with SQL PL code.

Its purpose is to provide an easy way to write messages from a SQL routine, with the possibility to query these messages directly from the database and view the generated output, allowing to monitor the progression of a process. This utility aims to reduce the time used for developing, testing, debugging and monitoring SQL routines, by centralizing the messages produced by the code.

The idea and architecture of this utility are based on the popular Java logging utilities, such as Log4j and slf4j/logback.

 * Log4j [http://logging.apache.org/log4j]
 * Logback/SLF4J [http://logback.qos.ch/] [http://www.slf4j.org/]

The license of the source code is "BSD 2-Clause license", and for the documentation is "FreeBSD Documentation license." With these two licences you are free to use, modify and distribute any part of this utility.

 * The source code is hosted at:
    https://github.com/angoca/log4db2
 * The wiki is at:
    https://github.com/angoca/log4db2/wiki
 * The last released version is published at:
    https://sourceforge.net/projects/log4db2/files/
 * The issue tracker is:
    https://github.com/angoca/log4db2/issues
 * A blog that explain things about this utility:
    http://angocadb2.blogspot.fr/

***

**This documentation is licensed under the terms of the FreeBSD Documentation License.**

***

## Wiki structure

Here you can find the documentation of:

* [Features & characteristics](wiki/Features).
* [Installing the utility](wiki/Install).
  * [Install the utility from the sources](wiki/Install from sources).
* [Using the utility from another application](wiki/Usage).
  * [Tips & tricks](wiki/Tips).
  * [Writing appenders](wiki/Writting-an-Appender).
* [Configuring the utility](wiki/Configuration).
  * [ER diagram] (wiki/ER-Diagram).
* [Running examples](wiki/Examples).
  * [Hello World example](wiki/HelloWorld).
* [FAQs and other stuff](wiki/FAQs).
  * [History](wiki/History-and-other-stuff).
* [Error codes and messages](wiki/Error-codes).
* [Change log](wiki/Change-log).
* [Maven site](https://angoca.github.io/log4db2/mvnsite).