This utility comes with some examples to show how can it be used inside the code. The examples are:

* Bank operation simulation.
* Resignal via logger.
* Connection detection.

These scripts are not included in the distributable version, but they are part of the sources. You can find the required files in [`src/examples/sql-pl`](https://github.com/angoca/log4db2/tree/master/src/examples/sql-pl). 

## Bank

[`bank` directory](https://github.com/angoca/log4db2/tree/master/src/examples/sql-pl/bank)

This is a set of scripts that creates and drops the functions, and executes the simulation.

## DemoBank Create

Creates the tables for the simulation. The following instruction creates the stored procedures with logging capabilities, that allows you to see how the logging impact performance.

    db2 -tvf DemoBankCreate.sql

In order to compare the execution, you can create the same stored procedures without logging capabilities.

    db2 -tvf DemoBankCreateNoLogger.sql

It is up to you to decide in which mode you are going to start, however, you should execute the whole simulation for both cases.

### DemoBank Execution

The simulation creates accounts, realizes withdrawals and deposits, queries the balance and deletes the accounts. However, the order of these operation can be random or (semi)sequential.

For random operations:

    db2 -tvf DemoBankRandom.sql

For (semi)sequence operations:

    db2 -tvf DemoBankSequential.sql

It was salled semi sequential, because the amounts of the transaction are random, thus the process in some cases could not be same. For example, you have in a account $100, and the next operation is a withdrawal of a random value, if it is less or equal than $100 the answer is different to a withdrawal of a value greater thatn $100.

### DemoBank Drop

Once you have finished a simulation, you can drop the tables and stored procedures. This step is requiered to run after finishing a simulation, and re-starting with a different set of stored procedures (with or without logging capabilities)

    db2 -tvf DemoBankDrop.sql

## Connections

[`connection` directory](https://github.com/angoca/log4db2/tree/master/src/examples/sql-pl/connection)

Sometimes you will want to know who is connecting to the database and some other information about that process of establishing a connection. DB2 provides a configuration parameter that calls a stored procedure once a connection has been established. However, you will want to deal with this information dynamically, and this example shows how to create a stored procedure, and log4db2 will take some environment information to write it in the logs.

There are two files to use that, the first to create and configure DB2; the other removes the configuration done before

    db2 -tvf ExampleConnection.sql
    db2 -tvf UndoExample.sql

## Resignal

[`resignal` directory](https://github.com/angoca/log4db2/tree/master/src/examples/sql-pl/resignal)

When you are developing stored procedures, sometimes you have signals raised from other part of the code. However, it is not always easy to deal with them, sometimes they are only a warning, or probably they really represent a problem. The best way is to write them down, and in order to do that, you use log4db2.

The code raises a division-by-zero error.

    db2 -tvf ExampleResignal.sql

***
# Wiki
* [Features & characteristics](Features).
* [Installing the utility](Install).
  * [Install the utility from the sources](Install from sources)
* [Using the utility from another application](Usage).
* [Configuring the utility](Configuration).
* [FAQs](FAQs).