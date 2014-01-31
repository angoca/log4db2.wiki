## Diferentes niveles de logs

La utilidad tiene diferentes nivels de logs lo que permite configurar qué niveles debe escribir y cuáles no. Esta configuración de permitir la escritura de ciertos niveles de log puede ser cambiada dinámicamente, por lo que todos los llamados a la utilidad para registrar un evento no siempre terminan escribiendo un mensajes. Esto es muy práctico ya que el codigo de una aplicación se desarrolla con el registro de varios mensajes de logs, que funcionan tanto en la etapa de desarrollo, como en pruebas y producción. Y sin modificar el código fuente, se cambia solamente la configuración de la utilidad de log, indicando el nivel y el nombre de logger que se desea sea escrita.

## Niveles de logs configurables

La utilidad trae por defecto 6 niveles: 

* debug
* info
* warn
* error
* fatal
* off

Estos pueden ser modificados para otras necesidades que requieran otros nombres o otros niveles en la jerarquia.

**NOTA**: La modificación de los niveles implica que los macros para escribir en cierto nivel de log no sean los adecuados. Se recomienda reecribir los macros de acuerdo a las necesidades, ya que los macros funcionan de acuerdo al id del nivel de logger, y no de acuerdo al nombre del nivel. Por ejemplo, si se modifica el nivel 1 como error, el macro FATAL escribirá en los logs como nivel 1, lo cual sería una asociación incorrecta entre el macro y la funcionalidad.

## Configuración almacenada en caché

Los parámetros de configuración son usados en cada llamado que se haga a uno de los procedimientos almacenados de la utilidad, pero esto **no** implica que sean leídos de la tabla de configuración en cada llamado. Ellos son almacenados en un caché interno, que permite mantener en memoria los valores, reduciendo la cantidad de operaciones de entrada / salida (IO). Los parámetros de configuración se releen cada cierto tiempo, releyendo los valores y refrescando el caché.

## Appenders diferentes

La utilidad de logs puede escribir los mensajes no solo a una tabla, sino que adicionalmente los puede enviar a otros medios, lo que permite integrar la utilidad de logs con otros sistemas ya centralizados.

## Configuración independiente para appenders

Los appenders se pueden configurar de manera independiente, permitiendo escribir ciertos mensajes en un appender, y otros en otro appender. Además, permite tener varias configuraciones para un mismo tipo de appender.

## Máximo 3 niveles de llamados en cascada

La utilidad usa un maximo de 3 llamados en cascada, lo cual no impacta la cantidad de llamados anidados. Hay que recordar que en DB2 esta cantidad esta limitada a 16 llamados anidados. Por lo tanto, el uso de 3 llamados no es mucho.

Si se llega al limite de llamados anidados, la aplicacion tiene mecanismos para escribir los mensajes sin pasar por ciertas caracteristicas, por lo que la escritura no tendra en cuenta la configuracion.

## Bajo impacto cuando un logger no está activo

Un logger puede esta configurado para no generar ningun tipo de mensaje, y por lo tanto cuando se hace un llamado para usarlo, este debe responder lo mas pronto posible sin hacer muchas operaciones ya que son innecesarias.

La primera comprobación que se hace al entrar en el proceso de escritura del log, es verificar si el logger usado puede escribir, lo cual conlleva a reducir los ciclos de CPU evitando hacer operaciones innecesarias.

## Jerarquía de loggers para tener control de niveles de logs

La jerarquía se basa en una cadena separada por puntos (como los paquetes de Java) lo que permite configurar cada nivel de log de manera independiente y tener una mayor granulidad del funcionamiento de la utilidad. 

    foo
    foo.bar
    foo.toto

De la misma manera, esto permite agrupar elementos para que compartan la misma configuración.

## Instalación básica con solo el archivo DDL / DML de la utilidad

Para instalar la funcionalidad basica utilidad en la base de datos solo se necesita del DDL que se puede descargar de la pagina de releases: http://code.google.com/p/log4db2/downloads/list

No se requiere instalar ningun driver, ni aplicacion, ni tener permisos especiales sobre el sistema operativo o los directorios. Lo unico necesario es poder acceder a la base de datos desde donde se quiere ejecutar y lanzar el proceso.

El esquema de seguridad de ejecucion y acceso a los datos (logs) depende del esquema de seguridad de la base de datos.

**NOTA**: Hay appenders especiales que requieren adicionar archivos al directorio de instalacion de DB2.

## Sistema de plugins para appenders adicionales

La utilidad tiene una arquitectura que puede ser extendida para escribir los mensajes de log en otros lugares.

La utilidad viene con varias opciones para escribir por medio de Java, o del sistema de log existente.

## Escrito en puramente en SQL PL

La funcionalidad basica de la utilidad esta escrita en SQL_PL. Esto trae muchas ventajas:

 * El codigo se puede acceder a partir de las tablas del catalogo.
 * La instalacion es mas facil y no requiere permisos especiales sobre el directorio de instalacion de DB2.
 * Se puede modificar facilmente, de la misma manera que las actualizaciones se pueden aplicar facilmente.
 * No hay problemas de fuga de memoria.
 * La seguridad de la base de datos no se ve impactada por la utilidad, sino por el contrario utiliza el mismo esquema.

## Basado en la arquitectura de log4j

La arquitectura de la utilidad esta basada en los sistemas estandar de logging para Java log4j / logback, por lo que es una arquitectura probada y conocida. Los desarrolladores conocen estos sistemas de logging, lo que reducira la curva de adopcion, ya que saben como funcionan estos sistemas.

## Transacciones de corta duración

Las transacciones de la utilidad se han disenado para que tengan una corta duracion y no incurran en grandes consumos de archivos de logs. De la misma manera, si una aplicacion realiza un rollback, la cantidad de operaciones a deshacer por parte del sistema de logging sera poca.

## Bajo nivel de generación de candados

El funcionamiento de la utilidad no incurre en grandes cantidad de candados, sino que genera la menor cantidad de candados.

***

# Wiki

* [Features & characteristics](wiki/Features).
* [Installing the framework](wiki/Install).
* [Using the framework from another application](wiki/Usage).
* [Configuring the framework](wiki/Configuration).
* [Running examples](wiki/Examples).