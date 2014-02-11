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

It is up to you to decide in which mode you are going to start, however, you should execute the whole simulation for both cases. You could see that both files have the same business logic, and they differ only in the logs.

    diff DemoBankCreate.sql DemoBankCreateNoLogger.sql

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

Each time a connection is issued, you would probably want to know who got connected, from where, and get information about the environmental conditions of the connection. For this purpose, we will use the feature that DB2 provides via a configuration parameter that calls a stored procedure once a connection has been established.

In this example, we will show how to log in _log4db2_ the information about the connection, and then you would have the possibility to exploit it dynamically.

There are two files in this example. The first creates and configures DB2; the other removes the configuration done before.

Let's suppose your database is called `log4db2`. It is recommended to use 2 terminal windows to run this example.

Execute these command in terminal A.

    cd connection
    db2 connect to log4db2
    db2 -tsf ExampleConnection.sql

In terminal B: 

    db2 connect to log4db2

In terminal A check the logs:

    db2 "select * from logdata.logs"

At this moment, you will see an entry in the `LOGS` table with the information of the established connection.

In terminal A, we clean the objects.

    db2 -tf UndoExample.sql
    cd ..

You can further extend this example by taking more context information, and log all of that. This [article](http://www.ibm.com/developerworks/data/library/techarticle/dm-1305db2access/) could give you more ideas.

## Resignal

[`resignal` directory](https://github.com/angoca/log4db2/tree/master/src/examples/sql-pl/resignal)

When you develop stored procedures sometimes you have signals raised from other parts of the code, that you do not control. It is not always easy to deal with them, sometimes they only indicate a warning, or probably they really represent a problem. The best way is to write them down, and here _log4db2_ is used to write that information in the logs.

Take a look at the code to understand what it is doing: https://github.com/angoca/log4db2/blob/master/src/examples/sql-pl/resignal/ExampleResignal.sql

The code raises a division-by-zero error.

    cd resignal
    db2 -tvsf ExampleResignal.sql
    db2 "select * from logdata.logs"
    cd ..

***

# [Wiki](home)

* [Features & characteristics](Features).
* [Installing the utility](Install).
  * [Install the utility from the sources](Install from sources)
* [Using the utility from another application](Usage).
* [Configuring the utility](Configuration).
  * [ER diagram] (ER-Diagram)
* [FAQs](FAQs).
* [Error codes](Error-codes).
* [Change log](Change-log).