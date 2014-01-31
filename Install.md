This page explains how to retrieve the necessary files and install them.

## Retreive files

You first need to retrieve the distributable files. These files are part of the sources, but it does not contain the tests nor scripts required to run tests.

You download the file, and extract in any place.

## Installing

First you have to establish a connection to the database where the framework will be installed.

Change to the _log4db2_ directory. Once you are there, you see several files with .sql extension. At the same time, you see some scripts with extension .bat and .sh. .bat are for Windows, and .sh for the other platforms (Mac, Linux, UNIX).

In order to install the application, you only need to execute the install file, and optinally indicate some parameters.

`install.bat`

`sh ./install.sh`

The optional parameters are:

* `-v9.7` to install a version with the functionallity for version 9.7. The version 10.1 features are removed.
* `-v10.1` to install a version with the functionallity for version 10.1. This is the default one (for the moment).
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
* [Features & characteristics](wiki/Features).
* [Installing the framework](wiki/Install).
* [Using the framework from another application](wiki/Usage).
* [Configuring the framework](wiki/Configuration).
* [Running examples](wiki/Examples).