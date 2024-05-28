Hemos identificado varias necesidades de almacenamiento esenciales para proporcionar una buena experiencia de usuario. Para atender estas necesidades, se han implementado diversas funcionalidades de almacenamiento local y en la nube, utilizando tecnologías optimizadas para dispositivos Android.

## **Almacenamiento de Preferencias Locales**
Se ha implementado un sistema de almacenamiento de preferencias que guarda datos específicos del usuario y de la configuración de la aplicación. Utilizamos SharedPreferences, una solución para almacenar datos de preferencias de forma ligera. A través de la creación de un objeto SharedPreferencesHelper, facilitamos la gestión de estas preferencias con un acceso eficiente y seguro a los datos almacenados. Este helper tiene una instancia única con la que intentamos evitar conflictos y errores en el manejo de los datos.

## **Preferencias que se almacenan:**
_Email del Último Usuario Logueado:_ Guardamos el email del último usuario que inició sesión para que aparezca automáticamente en la pantalla de login, facilitando así un nuevo acceso sin necesidad de reingresar el correo electrónico.

_Configuración Última del Mapa:_ Almacenamos detalles como el nivel de zoom o las coordenadas del último estado del mapa utilizado. Así nos aseguramos que cada vez que el usuario cambie de fragmento o actividad, el mapa cargue con la configuración establecida, la experiencia del usuario.

_Inicio de sesión automático_: Utilizamos "Shared Preferences" para almacenar de forma segura la sesión de usuarios que previamente han accedido con éxito. Al abrir la aplicación, se caemos en una "Splash Activity" que automáticamente redirige a los usuarios a la actividad principal si ya tienen sesión iniciada, en caso contrario, se les dirige a la pantalla para seleccionar el registro o inicio de sesión.

_Ubicación compartida_: Hemos incorporado una opción que permite decidir si deseamos compartir la ubicación con los seguidores. Esta configuración ofrece la libertad de elegir cómo interactuar con los amigos manteniendo siempre tu privacidad a salvo.

## **Almacenamiento en la Nube con Firebase**
Además del almacenamiento local, utilizamos Firebase para gestionar el almacenamiento en la nube de datos que necesitan ser accesibles por varios de los usuarios de la aplicación como los posts, las contraseñas y otros datos relevantes.




