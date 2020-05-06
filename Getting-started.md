This is a 5 minutes guide to get started with _log4db2_.

# Downloading

You can download _log4db2_from [Releases](https://github.com/angoca/log4db2/releases).

One you have download the file, you need to extract it. In Linux:

`tar -xvf log4db2.tar.gz`

For more information about installing, you can visit:

* [Install](Install) section.
* [Install from sources](Install-from-sources) section.

# Preparing

There is nothing to prepare to install _log4db2_. You just need a small space in the database, and the necessary rights. However, there are not other tools as prerequisites.

# Installing

First you need to connect to your database:

    db2 connect to mydb

The output is:

       Database Connection Information

     Database server        = DB2/LINUXX8664 11.5.0
     SQL authorization ID   = ANGOCA
     Local database alias   = MYDB

You just need to call the installer.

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



For more information about how to develop code with _log4db2_ you can visit:

* [API](API) section.
* [Examples](Examples) section.

# Looking at the logs



For more information about how to administer during the execution of _log4db2_ you can visit:

* [API](API) section.
* [Configuration](Configuration) section.
* [Error codes](Error-codes) section.
* [Examples](Examples) section.
* [Features](Features) section.
