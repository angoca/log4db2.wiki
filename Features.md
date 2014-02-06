## Based on the _log4j_ architecture

The _log4db2_ architecture is based on the standard logging utility for Java called _log4j_. This is an architecture that has been proved that works very well in many conditions, and it is well-known in the development world. The developers know this kind of logging utility, and this reduces the time to adopt _log4db2_ in their developments.

## Different Log levels

The utility has different log levels that allows to configure which levels should be written and which not. This feature allows to change dynamically the possibility to write for certain log levels, this means that some calls to the utility do not end with a message written in the `LOG` table or similar mechanism. This is very useful because an application could be developed with many log messages with different log levels, and the application will run exactly the same in different environments, DEV, TEST and PROD. And the best is the applications will not be modified to put it on Production; the only thing to do when changing the environment is to change the _log4db2_ configuration, in order to register the lower levels (WARN, ERROR, FATAL) for the loggers that should be registered.

Normally, the developers put many flags (Output) in the code to track the progress of a process. Once, the code 'works', those flags are deleted because they degrade the performance. However, if a bug is detected in the code, those flag could be rewritten again, and this is a heavy process. With _log4db2_, you just write the messages, and according to the configuration, the messages will be or will not be writte.

## Configurable logger levels

The utility brings 6 levels by default:

* `OFF`
* `FATAL`
* `ERROR`
* `WARN`
* `INFO`
* `DEBUG`

However, these levels can be modified for your own requirements in case you need other names, or other levels in the hierarchy.

**NOTE**: The levels modification implies that the macros to write in a specific log level could not be appropriate. It is recommended to rewrite the macros according to your own requirements, because the macros works with the logger level ID, but not according to the macro name. For example, if a new hierarchy is: OFF-0, ERROR-1, TRACE-2, the level 1 is modified to write 'error' messages, but the existent `FATAL` macro will write the log messages in the level 1, and the `ERROR` macro will write in the level 2, which is incorrect according the new hierarchy.

## Independent configuration for appenders

The appenders could be configured independently one from another, allowing to write certain messages with one appender, and another messages with another appender. This also allows to have multiple configurations for the same appender (i.e. different layouts for different loggers in the hierarchy.)

## Different type of appenders

La utilidad de logs puede escribir los mensajes no solo a una tabla, sino que adicionalmente los puede enviar a otros medios, lo que permite integrar la utilidad de logs con otros sistemas ya centralizados.

**NOTA**: Esto implica usar procedimientos almacenados externos que requieren ciertos privilegios para poder ser instalados.

## Message pattern layout is configurable

Los mensajes que se generan y se envían a la utilidad pueden contener informacion del contexto de ejecucion. Los mensajes pueden incluir el nombre del usuario que establecio la conexión, el nombre del servidor, la hora de la base de datos, entre otros. Todos estos valores son parametrables gracias a la flexibilidad de configuración.

## Logger's hierachy to control the logger's level

La jerarquía se basa en una cadena separada por puntos (como los paquetes de Java) lo que permite configurar cada nivel de log de manera independiente y tener una mayor granulidad del funcionamiento de la utilidad. 

    foo
    foo.bar
    foo.toto

De la misma manera, esto permite agrupar elementos para que compartan la misma configuración.

## Plugins system to create additional appenders

La utilidad tiene una arquitectura que puede ser extendida para escribir los mensajes de log en otros lugares.

La utilidad viene con varias opciones para escribir por medio de Java, o del sistema de log existente.

## Completely configurable from the database

La configuracion reposa en la misma base de datos, en un conjunto de tablas en donde es muy intuitivo su contenido. No es necesario lidiar con archivos de configuracion, formateando archivos XML ni nada por el estilo.

La instalacion por defecto ya viene con una configuracion basica lista para funcionar.

## Configuration is changed dynamically

La configuracion de la utilidad se puede cambiar dinamicamente sin necesidad de reciclar la base de datos. Tan solo se necesitan cambiar los parametros de las tablas de configuracion, y la utilidad se encargara de tomarla en cuenta.

## Sensitive information is not exposed

Los mensajes de log en ciertas ocasiones contienen informacion sensible, y dichos mensajes pueden viajar por la red sin ser cifrados o ser escritos en lugares de baja seguridad. Gracias a la naturaleza de la utilidad que esta dentro de la base de datos, los mensajes comparten el mismo esquema de seguridad de la base de datos, por lo que si los mensajes de log tienen informacion sensible, estos podran ser manipulados solamente por personas que tienen ciertos privilegios.

Los eventos registrados por la aplicación son más seguros que si se usara otro sistema de registro de eventos, ya que estos no son transmitidos por la red, ni escritos en archivos planos, sino que son almacenados localmente (cuando se usa el appender Only Tables), por lo que le ofrece un nivel de protección mayor a la información registrada.

## Traffic network is zero

The messages are generated from routines (stored procedures or functions) inside the database, and those messages do not go out of the server, they stay and are stored there. This implies that _log4db2_ does not generate an overhead on the traffic network.

## Very low performance impact when a logger is not active

Un logger puede esta configurado para no generar ningun tipo de mensaje, y por lo tanto cuando se hace un llamado para usarlo, este debe responder lo mas pronto posible sin hacer muchas operaciones ya que son innecesarias.

La primera comprobación que se hace al entrar en el proceso de escritura del log, es verificar si el logger usado puede escribir, lo cual conlleva a reducir los ciclos de CPU evitando hacer operaciones innecesarias.

## Easy administration

The disk quote used by _log4db2_ you just need to check the database health, specifically the tablespace where the messages are written. But it is even easier with the more recent DB2 versions, because they expand the tablespaces automatically. Thus you just need to have enough disk space for the database. Also, you can delete all messages from the `LOGS` table, and that's all. You do not have to deal with external files that do not stop growing.

The _log4db2_ configuration is done via a set of tables. You just need to execute a set of UPDATEs, or sometimes INSERTs/DELETEs depending on your requirements. But the global configuration is easy to do.

## Configuration is stored in a memory cache

Los parámetros de configuración son usados en cada llamado que se haga a uno de los procedimientos almacenados de la utilidad, pero esto **no** implica que sean leídos de la tabla de configuración en cada llamado. Ellos son almacenados en un caché interno, que permite mantener en memoria los valores, reduciendo la cantidad de operaciones de entrada / salida (IO). Los parámetros de configuración se releen cada cierto tiempo, releyendo los valores y refrescando el caché.

## Maximum 3 levels of cascade calls

La utilidad usa un maximo de 3 llamados en cascada, lo cual no impacta la cantidad de llamados anidados. Hay que recordar que en DB2 esta cantidad esta limitada a 16 llamados anidados. Por lo tanto, el uso de 3 llamados no es mucho.

Si se llega al limite de llamados anidados, la aplicacion tiene mecanismos para escribir los mensajes sin pasar por ciertas caracteristicas, por lo que la escritura no tendra en cuenta la configuracion.

## Installation is done with just the DDL / DML file

Para instalar la funcionalidad basica utilidad en la base de datos solo se necesita del DDL que se puede descargar de la pagina de releases: http://code.google.com/p/log4db2/downloads/list

No se requiere instalar ningun driver, ni aplicacion, ni tener permisos especiales sobre el sistema operativo o los directorios del sistema de archivos. Lo único necesario es poder acceder a la base de datos desde donde se quiere ejecutar y lanzar el proceso.

El esquema de seguridad de ejecucion y acceso a los datos (logs) depende del esquema de seguridad de la base de datos.

**NOTA**: Hay appenders especiales que requieren adicionar archivos al directorio de instalacion de DB2.

## Written completely in SQL-PL

La funcionalidad basica de la utilidad esta escrita en SQL_PL. Esto trae muchas ventajas:

 * El codigo fuente se puede acceder a partir de las tablas del catalogo.
 * La instalacion es mas facil y no requiere permisos especiales sobre el directorio de instalacion de DB2.
 * Se puede modificar facilmente, de la misma manera que las actualizaciones se pueden aplicar facilmente.
 * No hay problemas de fuga de memoria.
 * La seguridad de la base de datos no se ve impactada por la utilidad, sino por el contrario utiliza el mismo esquema.

## Transactions of short duration

Las transacciones de la utilidad se han disenado para que tengan una corta duracion y no incurran en grandes consumos de archivos de logs. De la misma manera, si una aplicacion realiza un rollback, la cantidad de operaciones a deshacer por parte del sistema de logging sera poca.

## Low quantity of lock generation

El funcionamiento de la utilidad no incurre en grandes cantidad de candados, sino que genera la menor cantidad de candados.

## Commit independent

Las transacciones de escritura de logs son independientes de la transacción que llama la utilidad (aplicacion). Esto quiere decir que si hay un rollback en la aplicación, log4db2 de todas formas escribe de manera persistente los mensajes, lo que indica que el sistema de logs no hace parte de la transaccion. Esta caracteristica es muy util para detectar problemas.

***

## Comparison with _DB2LOGGER_

There is another logging utility for DB2 that has a different approach. Let's see the similarities and differences between them:

* Programming language:
  * _log4db2_ is written completely in _PL-SQL_. However, it has a set of plugins (qppenders) that could be in other programming languages but they are not required for the installation.
  * _DB2LOGGER_ is written in _C_ with external stored procedures.
* Performance:
  * _log4db2_ depends on the interpretation of the _SQL-PL_, because this is not a compiled language. This could lead to poor performance. However, to read the configuration it uses data cached in arrays in order to reduce the IOs.
  * _DB2LOGGER_ could have much better performance because it is compiled and runs in an independent process.
* Installation:
  * _log4db2_ is very easy to install because you just have to have the necessary rights on the database to create objects (tablespaces, tables, modules).
  * _DB2LOGGER_ requires not only rights to create stored procedures in the database, but it is also required to access the _DB2_ binaries in order to install the unfenced routines.
* Flexibility:
  * _log4db2_ could be configured via a set of tables, and the configuration takes place automatically.
  * _DB2LOGGER_ does not have many ways to configure it.
* Usability:
  * _log4db2_ takes care about how the logs are written in tables or send to other mechanism. The user just need to know the 'logger id' and send messages indicating this id. Also, the log4db2 architecture is based on the well-known _'log4j'_ (appenders, loggers, pattern layout, levels), and this helps the developers to incur very easy into this utility.
  * In order to use _DB2LOGGER_, you need to think about the file is behind this utility. I mean, you need to open the file, write, and then close the file.
* Source code:
  * _log4db2_ source code is hosted in GitHub and it is licensed under open source licenses (BSD for code, FreeBSD for documentation). It allows the developers to copy the sources and make their own changes, and propose their changes as part of the official trunk. Also, the code is part of a forge, where users can get the source code, the releases, check the wiki, create issues, etc.
  * _DB2LOGGER_ is published in IBM DeveloperWorks and it does not have an open source license. There is not a forge for this code and there are not signals of evolution.
* Administration
  * _log4db2_ uses tables for its configuration and to write the messages. Thus, you just need to care about the health of the whole database, not the database and the logger utility.
  * _DB2LOGGER_ uses external files to write its logs. From times to times, you need to check the volume is using this file. Sometimes it could grow very fast and you do not get alerted.

_DB2LOGGER_ can be obtained here: http://www.ibm.com/developerworks/data/library/techarticle/dm-0601khatri/

***

# Wiki

* [Installing the utility](Install).
  * [Install the utility from the sources](Install from sources)
* [Using the utility from another application](Usage).
* [Configuring the utility](Configuration).
  * [ER diagram] (ER-Diagram)
* [Running examples](Examples).
* [FAQs](FAQs).