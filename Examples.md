_Log4db2_ comes with some examples to show how can it be used inside the code. The examples are:

* Bank operation simulation.
* Connection detection.
* Resignal via logger.

These scripts are not included in the distributable version, but they are part of the sources. You can find the required files in [`src/examples/sql-pl`](https://github.com/angoca/log4db2/tree/master/src/examples/sql-pl). Before continuing, you need to follow the instruction to [install from sources](Install from sources).

    cd src/examples/sql-pl

## Bank

[`bank` directory](https://github.com/angoca/log4db2/tree/master/src/examples/sql-pl/bank)

This is a set of scripts that creates and drops the functions, and executes the simulation.

    cd bank

### DemoBank Create

Creates the tables for the simulation. The following instruction creates the stored procedures with logging capabilities, which allows you to see how the logging impacts the performance.

    db2 -tsf DemoBankCreate.sql

In order to compare the execution, you can create the same stored procedures without logging capabilities.

    db2 -tsf DemoBankCreateNoLogger.sql

It is up to you to decide in which mode you are going to start, however, you should execute the whole simulation for both cases.

### DemoBank Execution

The simulation creates accounts, realizes withdrawals and deposits, queries the balance and deletes the accounts. However, the order of these operations can be random or (semi)sequential.

For random operations:

    db2 -tvf DemoBankRandom.sql

For (semi)sequence operations:

    db2 -td@ -vf DemoBankSequential.sql

It was called semi sequential, because the operations are in the same order, but the amounts of the transactions are random, thus the process in some cases could not be same. For example, let's suppose you have in a account $100, and the next operation is a withdrawal of a random value; if the withdrawal is less or equal than $100 the answer is different to a withdrawal of a value greater than $100 (invalid operation.)

Finally, there is a simulation without logging calls. This is useful to test the impact of the logger. 

    db2 -td@ DemoBankSequentialNoLogger

There is an article in ['Ideas for DB2' blog](http://angocadb2.blogspot.fr/2014/02/tracing-log4db2-with-sqlpltrc.html) that tests the performance of _log4db2_ with all these examples. Take a look at the analyses and results to discover how low _log4db2_ performance impact is.

### DemoBank Drop

Once you have finished the simulations, you can drop the tables and stored procedures. This step is required to run after having finished a simulation, and re-starting with a different set of stored procedures (with or without logging capabilities)

    db2 -tf DemoBankDrop.sql
    cd ..

## Connections

[`connection` directory](https://github.com/angoca/log4db2/tree/master/src/examples/sql-pl/connection)

Sometimes you will want to know, who is connecting to the database, and some other information about that process of establishing a connection. DB2 provides a configuration parameter that calls a stored procedure once a connection has been established. However, you will want to deal with this information dynamically. This example shows how to create a stored procedure for the connection, and log4db2 will take some environment information to write it in the logs.

There are two files in this example. The first creates and configures DB2; the other removes the configuration done before.

    cd connection
    db2 -tvsf ExampleConnection.sql
    db2 -tvf UndoExample.sql
    cd ..

## Resignal

[`resignal` directory](https://github.com/angoca/log4db2/tree/master/src/examples/sql-pl/resignal)

When you develop stored procedures sometimes you have signals raised from other parts of the code, that you do not control. It is not always easy to deal with them, sometimes they only indicate a warning, or probably they really represent a problem. The best way is to write them down, and here log4db2 is used to write that information in the logs.

The code raises a division-by-zero error.

    cd resignal
    db2 -tvsf ExampleResignal.sql
    cd ..

***
# Wiki
* [Features & characteristics](Features).
* [Installing the utility](Install).
  * [Install the utility from the sources](Install from sources)
* [Using the utility from another application](Usage).
* [Configuring the utility](Configuration).
  * [ER diagram] (ER-Diagram)
* [FAQs](FAQs).