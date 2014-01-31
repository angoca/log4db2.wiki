This page explains how to retrieve the necessary files to install the utility in a database.

## Retrieve installation files (release)

First, you need to retrieve a release that contains the files for the installation. These files are part of the sources, but they do not contain the tests nor scripts required to run tests.

The released are published at: https://sourceforge.net/projects/log4db2/files/

You choose a release to download. Once it is on your computer, you can extract it in any place.

## Installing from release

Before beginning with the installation, you need to have a established connection to the database where the utility is going to be installed. If you do not do that, an error will be raised, because DB2 does not know in which database the scripts will be run against.

Change to the _log4db2_ directory. Once you are there, you see several files with .sql extension. At the same time, you see some scripts with extension .bat and .sh. .bat are for Windows, and .sh for the other platforms (Mac, Linux, UNIX).

In order to install the application, you only need to execute the install file, and optimally indicate some parameters.

`install.bat`

`sh ./install.sh`

The optional parameters are:

* `-v9.7` to install a version with the functionality for version 9.7. The version 10.1 features are removed.
* `-v10.1` to install a version with the functionality for version 10.1. This is the default one (for the moment).
* `t` activates the option to install the temporal capabilities. This is only available for version 10.1

The possible command lines are:

    install.bat
    install.bat -v10.1
    install.bat -v10.1 t
    install.bat -9.7
    install.bat t

The same for Linux.

## Reinstalling

If you want to reinstall the application, you use the `reinstall` command (`reinstall.bat` or `reinstall.sh`) with the same parameters.

This could be useful if your configuration tables have been drastically changed, and you are not sure if everything is working fine.

Each release of this framework will have its own schema, this allows to have multiple version of this framework in a single database. This will ease the migration process of the other stored procedure or functions, because they do not have to be modified in order to be adapted to the most recent version.

Once you are sure, a given version of this framework is not longer used in your database, you could uninstall it.

## Uninstalling

If you want to uninstall the application you just call the `uninstall` command without any parameter.

***
# Wiki
* [Features & characteristics](Features).
* [Installing the framework](Install).
* [Using the framework from another application](Usage).
* [Configuring the framework](Configuration).
* [Running examples](Examples).