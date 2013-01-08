# Retrieve files
You first need to retrieve the distributable files. These files are part of the sources, but it does not contain the tests nor scripts required to run tests.

You download the file, and extract in any place.

# Installing
Change to the log4db2 directory. Once you are there, you see several files with .sql extension. At the same time, you see some scripts with extension .bat and .sh. .bat are for Windows, and .sh for the other platforms (Mac, Linux, UNIX).

In order to install the application, you only need to execute the install file, and optinally indicate some parameters.

`install.bat`
`sh ./install.sh`

The optional parameters are:

* -v9.7 to install a version with the functionallity for version 9.7. The version 10.1 features are removed.
* -v10.1 to install a version with the functionallity for version 10.1. This is the default one (for the moment).
* t activates the option to install the temporal capabilities. This is only available for version 10.1

The possible command lines are:

`install.bat`
`install.bat -v10.1`
`install.bat -v10.1 t`
`install.bat -9.7`
`install.bat t`

The same for Linux.

If you want to reinstall the application, you use the `reinstall` command (`reinstall.bat` or `reinstall.sh`) with the same parameters.

If you want to uninstall the application you just call the `uninstall` command without any parameter.