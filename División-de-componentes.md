Para la división de los componentes de la aplicación se han realizado, principalmente, tres diferenciaciones. En función de si es un fragment o lo gestiona uno de los dos servicios definidos, el de usuarios o el de mapas.

A la hora de valorar si es una actividad o no, hemos considerado que todas las pantallas definidas en los mockups son actividades a excepción del desplegable de añadir un nuevo evento al mapa, que como veremos, es un fragment.

Por claridad, se mostrarán los mockups en los que usaremos un servicio o fragment con un recuadro que indica qué usaremos. Dicho recuadro seguirá la leyenda siguiente en función de lo que representa:

- ![#ff7f27](https://placehold.co/15x15/ff7f27/ff7f27.png) `Servicio usuarios`
- ![#00a8f3](https://placehold.co/15x15/00a8f3/00a8f3.png) `Servicio mapas`
- ![#0ed145](https://placehold.co/15x15/0ed145/0ed145.png) `Fragment`

***
### Sesión
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/a9a8ed46-47db-4051-aa26-a81b507aec34" width="300" height="550">

Todas las funcionalidades de sesión: Crear cuenta, Inicio de sesión y Cuenta externa. Se llevarán a cabo por el _Servicio usuarios_, que será a su vez el encargado de gestionar la información de cada una de las cuentas y sus estados.

### Mapa
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/4f243677-7a9f-4836-bca5-3372c8629954" width="300" height="550">

Para las funcionalidades del mapa se encargará el _Servicio mapas_ que, comunicándose con la API de Google Maps, será el responsable de mostrar al usuario su ubicación y la de los eventos.

### Añadir evento
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/0e05a3af-e115-46d9-8150-7de91acb944f" width="300" height="550">

En el caso del desplegable para añadir un evento optamos por definir un fragment, ya que, no queremos definir una nueva actividad si no más bien añadir una funcionalidad a la actividad de mapa.

### Timeline de eventos
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/78b1564b-46cf-470b-baff-bd6c7cca6d2c" width="300" height="550">

La Timeline de eventos es una actividad que nos mostrará en forma de RecyclerView los distintos eventos que hayan definido los amigos de un usuario y se muestren en el mapa. Por lo tanto se hará uso del _Servicio mapas_.

### Perfil
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/d368bbda-6c9f-4fd8-835b-04ba203e52b4" width="300" height="550">

En la página del perfil veremos la información del usuario, obtenida gracias al _Servicio usuarios_ y a su vez, una timeline reducida de los eventos creados por el propio usuario, esta timeline, de forma análoga a la general usará el _Servicio mapas_.

### Añadir amigos
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/cdcb0395-bc36-4324-84cf-3da1d4d424be" width="300" height="550">

Finalmente el listado de añadir amigos se obtendrá del _Servicio usuarios_, que es el encargado de gestionar la información almacenada de todos los usuarios y por lo tanto, el que realizará búsquedas sobre esta información.
