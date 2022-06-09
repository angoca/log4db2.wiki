# History

I am Andres Gomez Casanova (AngocA) and I designed and developed this utility. I had the idea some time ago when I was with a client that was developing stored procedures, but it had problems with the business logic, and it was a very hard task to find the problem.

At that time, to get the origin of the problem, I created a table and inserted some messages on that table from the stored procedure. When the stored procedure was called, I was able to see the progress in another terminal by performing a query with UR. It was a very good solution and I could help my client to find the problem.

On the other hand, I love Java, and I have been a developer of this language for a long time. I like to check the new features and to know the more important frameworks. One of them is the well-known log4j and its successor logback/slf4j, which are very simple and powerful.

With these two things in mind, I asked myself if there should be a logging utility for Db2 because I could not be the first person with that problem. I did research on this topic to see what existed, and I found that there were many frameworks for other databases, such as Oracle, SQL server, but there is just one for DB2. I took a look at that for DB2, and I saw that it was not what I was exactly looking for (In one of the sections of this Wiki I wrote about the differences between DB2LOGGER and log4db2). So, I take the decision to create my own framework, by porting log4j to DB2 by writing it on SQL PL routines and tables.

First I published [an article in my blog](http://angocadb2.blogspot.fr/2012/06/log4db2-logging-in-sql-pl-db2.html), because I did not have too much time to develop it at that time. Some months after, I had the same problem of hunting an error in a stored procedure, and then, I decided to start to code. This has been a long and dedicated adventure, but I have written a nice utility and at the same time I have learned a lot about Db2 programming.

Because I am convinced that this problem has been raised by other people, I want to share it with all of you, and that is the reason this project is Open Source. You are invited to use it, and give me some feedback about it, or improve it by adding new features (or correcting my English which is not, of course, my mother language).

# The name

This is a difficult part because this is the way the people will identify the project. I always say that the name of a project is like the name of a son, you have to be comfortable with it when you talk about it. Thus, I make the decision to call him like the other projects ported from log4j: log4db2.

To give a meaningful description is also difficult because, in Db2, the word logging has a specific meaning about transaction logging. If it is not that word, it also has the meaning of the messages in the db2diag file. But, like the similar utilities for other databases, they call them logging 'utility' (Wikipedia calls log4j like that.) However, I have the possibility to give another description:

 * log4db2: a logging framework written in SQL-PL for DB2 LUW.
 * log4db2: a logging library written in SQL-PL for DB2 LUW.
 * log4db2: a logging engine written in SQL-PL for DB2 LUW.
 * log4db2: a logging facility written in SQL-PL for DB2 LUW.
 * log4db2: a logging system written in SQL-PL for DB2 LUW.
 * log4db2: a logging software written in SQL-PL for DB2 LUW.
 * log4db2: a logging tool written in SQL-PL for DB2 LUW.

What do you prefer? I called it utility.

# Similar projects #

For DB2

* [http://www.ibm.com/developerworks/data/library/techarticle/dm-0601khatri/ (invalid link)](http://www.ibm.com/developerworks/data/library/techarticle/dm-0601khatri/)
  * [http://www.zinox.com/archives/120](https://web.archive.org/web/20140401124706/http://www.zinox.com/archives/120)
* [https://github.com/waveform80/db2utils/blob/master/log.sql](https://github.com/waveform80/db2utils/blob/master/log.sql)

For Oracle

* [https://github.com/OraOpenSource/Logger](https://github.com/OraOpenSource/Logger)
* [https://github.com/tmuth/Logger---A-PL-SQL-Logging-Utility](https://github.com/tmuth/Logger---A-PL-SQL-Logging-Utility)
* [http://sourceforge.net/projects/oraclelog/](http://sourceforge.net/projects/oraclelog/)
* [https://code.google.com/p/plsql-commons/wiki/plsql_log](https://code.google.com/p/plsql-commons/wiki/plsql_log)
  * [https://github.com/areuser/plsql-commons](https://github.com/areuser/plsql-commons)
* [https://code.google.com/p/log4ora/](https://code.google.com/p/log4ora/)
* [http://code.google.com/p/log4oracle-plsql/](http://code.google.com/p/log4oracle-plsql/)
* [http://log4plsql.sourceforge.net/](http://log4plsql.sourceforge.net/)
  * [https://github.com/alangibson/log4plsql](https://github.com/alangibson/log4plsql)
  * [https://github.com/soliverr/log4plsql](https://github.com/soliverr/log4plsql)
  * [http://www.oracledbasupport.co.uk/log4plsql-for-plsql-logging/](http://www.oracledbasupport.co.uk/log4plsql-for-plsql-logging/)
* [http://tylermuth.wordpress.com/2009/11/03/logger-a-plsql-logging-and-debugging-utility/](http://tylermuth.wordpress.com/2009/11/03/logger-a-plsql-logging-and-debugging-utility/) (No code)
* [http://oralog.sourceforge.net/](http://oralog.sourceforge.net/)
* [https://github.com/Shoelace/log4oracle](https://github.com/Shoelace/log4oracle)
* [https://github.com/pete88b/plsql-core](https://github.com/pete88b/plsql-core)
* [https://sourceforge.net/projects/plsqlframestart/](https://sourceforge.net/projects/plsqlframestart/)
* [https://bitbucket.org/plsql/plsql-demo-scripts](https://bitbucket.org/plsql/plsql-demo-scripts)
* [https://www.codeproject.com/Articles/375525/Logging-information-in-Oracle](https://www.codeproject.com/Articles/375525/Logging-information-in-Oracle)
* [http://radiofreetooting.blogspot.com/2005/06/oracle-logging-in-plsql.html](http://radiofreetooting.blogspot.com/2005/06/oracle-logging-in-plsql.html)
* [https://github.com/OraOpenSource/oos-utils](https://github.com/OraOpenSource/oos-utils)
* [https://github.com/OraOpenSource/Logger](https://github.com/OraOpenSource/Logger)
* [https://github.com/AndyRivenes/OLF](https://github.com/AndyRivenes/OLF)
  * [https://andyrivenes.com/2018-5-2-oracle-logging-framework-olf/](https://andyrivenes.com/2018-5-2-oracle-logging-framework-olf/)

This part was improved from [https://gist.github.com/jayvdb/fadf22ed54bcc3febaba](https://gist.github.com/jayvdb/fadf22ed54bcc3febaba)

For Sybase and SQL Server

* [http://log4tsql.codeplex.com/](http://log4tsql.codeplex.com/)
* [http://sourceforge.net/projects/log4tsql/](http://sourceforge.net/projects/log4tsql/)
* [https://github.com/jbpion/log4mssql](https://github.com/jbpion/log4mssql)

Generic database

* [http://log4sql.sourceforge.net/](http://log4sql.sourceforge.net/)
* [http://www.codeproject.com/Tips/601849/Logging-error-debug-info-messages-into-log-tables](http://www.codeproject.com/Tips/601849/Logging-error-debug-info-messages-into-log-tables)