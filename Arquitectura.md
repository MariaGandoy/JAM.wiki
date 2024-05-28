# Versión final
![Arquitectura02](https://github.com/MariaGandoy/JAM/assets/90551781/67285d09-9ebb-449d-9d9a-c59441a63c0c)

En este diagrama podemos ver la aproximación final del diagrama de arquitectura de la aplicación.

## Vista
La vista de la aplicación depende íntegramente de las pantallas definidas como layouts en la respectiva carpeta de src/res/layout. Estas pantallas se han conectado con sus activities/fragments respectivos, definiendo sus comportamientos y funciones.

Adicionalmente en algunos listados, al generarse estos de forma dinámica con los datos respectivos, han definido los campos de la vista de forma programática. Estos serían por ejemplo, las fotos de los perfiles, el nombre y algunos botones.

## Modelo
El modelo de la aplicación define las operaciones y lógica interna de toda la aplicación.

### Firebase
En el servicio de Firebase se ha creado un proyecto en el que se gestiona la información de la aplicación. A grandes rasgos en este servicio se almacenan las credenciales de autenticación de cada usuario registrado y la información de cada usuario, desde su localización hasta los posts.

Comenzando con el almacenamiento de los usuarios autenticados, para cada uno se almacenará: 
* Correo electrónico introducido por el usuario
* Proveedor de la cuenta, si es de google o un registro estándar
* La fecha de creación del usuario
* La fecha del último acceso que tuvo en el sistema
* Un identificador único autogenerado por Firebase

Ya pasando a la información almacenada para cada usuario se ha usado una Firestone Database, según Firebase es la base de datos más adaptada para actualizaciones en tiempo real y con soporte para numerosas transacciones. En esta base de datos almacenaremos toda la información relativa a los usuarios y eventos, la estructura de la información sería la siguiente:

> **Documento usuarios:**
> Esta es la colección de documentos principal en la que se almacenará la información de cada usuario registrado, para cada uno se indicarán los siguientes campos:
> * email
> * nombre
> * apellido
> * lugar, almacenado como campo de Longitud y Latitud
> * foto, subida desde la aplicación para almacenarse en Firebase
>
> > **Documento amigos:**
> > En este documento se almacena una referencia a los usuarios que se han agregado como amigos. Se indica además si es ya su amigo o la petición aún está pendiente.
> 
> > **Documento grupos:**
> > De forma similar a los amigos, pero en este caso se crea un grupo de estos, es decir en el documento se indica: el nombre del grupo y un listado de referencias a usuarios, siendo estos los componentes del grupo además del usuario original.
> 
> > **Documento eventos:**
> > En este documento se almacena para cada usuario los posts/eventos que ha realizado y para cada uno se almacena la siguiente información:
> > * Fecha de creación del evento
> > * Tipo de evento, pudiendo ser este de tipo 'evento', 'foto', 'canción' o 'alerta' 
> > * Localización, de nuevo indicada en forma de longitud y latitud
> > * Canción, dónde se indicará la canción en un evento de tipo canción
> > * Foto, dónde se indicará la foto en un evento tipo foto
> > * Nombre del evento
>
> >**Documento solicitudes:**
> > En este documento se indica a qué usuarios se les han enviado peticiones de amistad


### Activities y Fragments

En las activities y fragments se define el comportamiento de cada una de las pantallas y componentes de la aplicación. Pero para el caso nos centraremos en tres de ellas.

1. **MapSongFragment**

Este fragment utiliza los servicios web de Spotify para que en un evento se pueda almacenar una canción.


2. **LoginActivity**

En esta actividad se hace uso de los servicios de autenticación de GoogleAuth para que los usuarios puedan utilizar sus cuentas de gmail para iniciar sesión. A nivel interno no se diferenciarán de usuarios que hayan optado por usar el registro in-app.

3. **CamaraActivity**

Esta actividad implementa una cámara no nativa mediante _Camera 2 API_, esta nos permite incorporarle comportamientos integrados al propio ciclo de vida de la app. En concreto esta actividad se ha utilizado para añadir eventos de foto desde dicha actividad.


### Servicios
En servicios nos centraremos en el _LocationService_ encargado de que se realicen las peticiones al SDK de Google Maps para obtener la localización del usuario. Para esto se ha creado un proyecto en los servicios de Google hacia donde se realizan las solicitudes de localización. Con la información de geolocalización obtenida en este servicio se usará esta en los eventos, localización del usuario, etc.


# Versión inicial
![Arquitectura01](https://github.com/MariaGandoy/JAM/assets/90551781/2141b65d-bd48-4dec-ba39-deb2b227b08a)

En este diagrama podemos ver una aproximación inicial a la arquitectura de la aplicación. En él tenemos una aplicación Android con una vista y un modelo conectados.

Para ese modelo planteamos de forma preliminar dos subsistemas, uno que gestione las funcionalidades del mapa y otro que gestione las funcionalidades de los usuarios. También destacar que para el almacenamiento de la información se usará Firebase.

El servicio de los usuarios se comunicará con Google Account para la gestión de cuentas y con la Web API de Spotify para las funcionalidades sociales que lo requieran. Y finalmente el servicio de mapas usará el motor de Unity para funcionalidades que requieran el uso de la cámara, y del SDK de Google Maps para obtener los mapas.

