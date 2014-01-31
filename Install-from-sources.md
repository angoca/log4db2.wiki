The code is distributed according to the Maven's Standard Directory Layout. This allows to developers (Specifically Java developers) to identify where each component is stored following the 'Convention over Configuration' pattern.

These instructions describe how to install the application from the source code.

4 variables need to the specified in order to run the install and test scripts.

* SRC_MAIN_CODE_PATH
* SRC_MAIN_SCRIPT_PATH
* SRC_TEST_CODE_PATH
* SRC_TEST_SCRIPT_PATH

These variables are initialized via the init-dev script.

Before installing the scripts in a database, a connection to it has to be established. If not, an error will be raised.

### Linux/UNIX:

    cd src/main/scripts
    . ./init-dev
    . ./install

### Windows:

    cd src\main\scripts
    init-dev.bat
    install.bat

Make sure to put the dot before the command. This will source the values and use the current connection.

After the install, all statements should have been successful.