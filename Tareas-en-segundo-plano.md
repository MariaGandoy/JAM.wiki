A continuación de definen las tareas en segundo plano relevantes que se contemplan actualmente.

## Servicio de Localización (_LocationService.kt_)

La aplicación incluirá un servicio de localización que se encargará de manejar y obtener las ubicaciones en tiempo real del dispositivo. Se empleará Google Play Services para obtener la ubicación de manera precisa y se manejará la solicitud de permisos por parte del usuario para controlar la actividad del servicio. Se emplearán los siguientes elementos para su implementación:

- FusedLocationProviderClient: Obtener la ubicación del dispositivo en tiempo real.
- LocationCallback: Recibir notificaciones cada vez que haya una actualización de la ubicación del dispositivo.
- LocationBroadcastReceiver.kt : Receptor de transmisión local que se encargará de enviar las actualizaciones de ubicación a los elementos que lo precisen (mapa, timeline, historial de usuario, base de datos).

Actualmente LocationService se encuentra en una versión incial de su implementación, ya que no se persisten los datos de los usuarios por lo que no es posible conocer la ubicación de dispositivos que nos sean el propio. El modo de interacción del servicio con el usuario en esta fase es a través de actualizaciones del marcador de posición en el mapa.

Esta última parte será reemplazada por la actualización de la base de datos en iteraciones posteriores, de la que dependerán los componentes de mapa, timeline e historial de usuario.

## Servicio de almacenamiento 

La aplicación mantendrá una comunicación con Firebase, en dónde se delegarán distintas funcionalidades, siendo así el servicio responsable de almacenar datos de los usuarios y distintas entidades.

Estas llamadas se realizarán a lo largo de diversos componentes que requieran tanto realizar peticiones de escritura como de lectura, las funcionalidades que necesitan conexión a la base de datos serían las siguientes:

* Gestión de usuarios, tanto para login como registro.
* Compartir ubicación, la ubicación se almacena en base de datos.
* Creación de grupos entre varios usuarios.
* Crear eventos con texto, fotos o canciones en una ubicación.
* Timeline de los eventos creados.

Todas estas peticiones, tanto las de lectura como escritura, se han realizado de forma programática en sus componentes respectivos. Aunque adicionalmente en algunos casos se ha necesitado definir una corrutina debido a la naturaleza asíncrona de las peticiones a Firebase.

## Detector de agitación (_ShakerService_)

La aplicación incluirá un detector de agitación para ofrecer al usuario la posibilidad de crear un evento de alerta en una ubicación, para todos sus contactos. Se ha implementado como una corrutina que se ejecute mientras se usa la app, de forma que siempre y cuando este abierta y se detecte una agitación por parte del usuario, se creará el evento.

Esta corrutina a efectos técnicos va comparando el valor del acelerómetro en intervalos reducidos de tiempo para poder diferenciar si el usuario está caminando, corriendo o activamente agitando el dispositivo.
