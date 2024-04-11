A continuación de definen las tareas en segundo plano relevantes que se contemplan actualmente.

## Servicio de Localización (LocationService.kt)

La aplicación incluirá un servicio de localización que se encargará de manejar y obtener las ubicaciones en tiempo real del dispositivo. Se empleará Google Play Services para obtener la ubicación de manera precisa y se manejará la solicitud de permisos por parte del usuario para controlar la actividad del servicio. Se emplearán los siguientes elementos para su implementación:

- FusedLocationProviderClient: Obtener la ubicación del dispositivo en tiempo real.
- LocationCallback: Recibir notificaciones cada vez que haya una actualización de la ubicación del dispositivo.
- LocationBroadcastReceiver.kt : Receptor de transmisión local que se encargará de enviar las actualizaciones de ubicación a los fragmentos que lo precisen (mapa, timeline, historial de usuario).

Actualmente LocationService se encuentra en una versión incial de su implementación, ya que no se persisten los datos de los usuarios por lo que no es posible conocer la ubicación de dispositivos que nos sean el propio. El modo de interacción del servicio con el usuario será por medio de actualizaciones visuales en el mapa y notificaciones de nuevos posts en la timeline así como en el historial propio de cada vista de usuario. 

## Servicio de almacenamiento 

La aplicación mantendrá una comunicación con Firebase, en dónde se delegarán distintas funcionalidades, siendo así el servicio responsable de almacenar datos de los usuarios y distintas entidades.
