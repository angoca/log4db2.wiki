## Time travel

* Contexto:

La aplicación permite tener un control de los cambios que se realicen en los datos de las tablas.

* Pregunta:

Si se configura el sistema dentro de un trigger, de manera que registre las inserciones, actualizaciones y modificaciones, qué ventajas me trae con respecto al uso de Time Travel.

* Respuesta:

Los datos temporales, especialmente cuando se usa System Time, registra los cambios hechos en el registro, pero no almacena valores del ambiente.

La aplicación de logging permite registrar no solo el cambio de valores, sino que también (o únicamente esto) valores de quién lo hizo, desde qué máquina, etc.

Adicionalmente, los datos registrados por medio de System Time persisten en tablas "importante", en cambio cuando los datos se almacenan por medio de Logs, estos se pueden borrar sin afectar tablas de negocio, y su borrado no tiene las mismas implicaciones que si se borran otros datos en la tabla de negocio. En otras palabras los datos almacenados como logs se pueden considerar desechables.

Lo mejor es usar ambos, Time Travel + logs, ya que la privacidad de los datos se mantendría en las tablas, pero el contexto de la modificación se almacena en los logs.

***
