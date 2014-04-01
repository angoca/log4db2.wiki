The code is distributed according to the Maven's Standard Directory Layout. This allows to developers (Specifically Java developers) to identify where each component is stored following the 'Convention over Configuration' pattern.

These instructions describe how to install the application from the source code.

First you have to retrieve the code from GitHub: https://github.com/angoca/log4db2

* Via a Clone in Desktop (zip file download)
* Via a git clone https://github.com/angoca/log4db2

If you have **Maven**, you can build the project and execute the scripts from there:

    cd log4db2
    mvn
    cd target/log4db2

If you use **Eclipse** or **DataStudio** you can import the sources in an Eclipse project. You have to include the source directory as build path (`src/main/sql-pl`, `src/main/scripts`, `src/test/sql-pl`, `src/test/scripts`) and then go to the build directory.

If you have **M2 (Maven plugin) in Eclipse**, you only need to go to your bin directory.

If you do not have any of those tools, you have to change to the src/test/scripts directory.

3 variables need to the specified in order to run the install and test scripts.

* `SRC_MAIN_CODE_PATH`
* `SRC_TEST_CODE_PATH`
* `SRC_TEST_SCRIPT_PATH`

These variables are initialized via the `init-dev` script. However, they are set based on the `LOG4DB2_PATH` variable. If the directory is not standard, you just need to set this value, and the other variables will be set correctly.

    export LOG4DB2_PATH=/home/db2inst1/log4db2/src/main
    set LOG4DB2_PATH="C:\log4db2\src\main"
    ${LOG4DB2_PATH}="C:\Users\angoca\Documents\GitHub\log4db2\

Before installing the scripts in a database, a connection to it has to be established. If not, an error will be raised.

### Linux/UNIX/Mac OS:

    cd src/main/scripts
    . ./init-dev
    . ./install

Make sure to put the dot before the command. This will 'source' the values and use the current connection.

### Windows (CMD.exe - db2clp):

    cd src\main\scripts
    init-dev.bat
    install.bat

### Windows PowerShell

    cd src\main\scripts
    .\init-dev.ps1
    .\install.ps1

After the install, all statements should have been successful.