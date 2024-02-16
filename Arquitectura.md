![Arquitectura01](https://github.com/MariaGandoy/JAM/assets/90551781/2141b65d-bd48-4dec-ba39-deb2b227b08a)

En este diagrama podemos ver una aproximación inicial a la arquitectura de la aplicación. En él tenemos una aplicación Android con una vista y un modelo conectados.

Para ese modelo planteamos de forma preliminar dos subsistemas, uno que gestione las funcionalidades del mapa y otro que gestione las funcionalidades de los usuarios. También destacar que para el almacenamiento de la información se usará Firebase.

El servicio de los usuarios se comunicará con Google Account para la gestión de cuentas y con la Web API de Spotify para las funcionalidades sociales que lo requieran. Y finalmente el servicio de mapas usará el motor de Unity para funcionalidades que requieran el uso de la cámara, y del SDK de Google Maps para obtener los mapas.

