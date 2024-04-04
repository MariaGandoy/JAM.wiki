Para la división de los componentes de la aplicación se han realizado, principalmente, tres diferenciaciones. En función de si es un fragment o lo gestiona uno de los dos servicios definidos, el de usuarios o el de mapas.

A la hora de valorar si es una actividad o no, hemos considerado que todas las pantallas definidas en los mockups son actividades a excepción del desplegable de añadir un nuevo evento al mapa y a las que se accede usando los botones de la barra inferior, que son fragments.

Por claridad, se mostrarán los mockups en los que hay un servicio o un fragment con un recuadro que indica qué usaremos. Dicho recuadro seguirá la leyenda siguiente en función de lo que representa:

- ![#ff7f27](https://placehold.co/15x15/ff7f27/ff7f27.png) `Servicio usuarios`
- ![#00a8f3](https://placehold.co/15x15/00a8f3/00a8f3.png) `Servicio mapas`
- ![#0ed145](https://placehold.co/15x15/0ed145/0ed145.png) `Fragment`

***
### Sesión
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/a9a8ed46-47db-4051-aa26-a81b507aec34" width="300" height="550">

Todas las funcionalidades de sesión: Crear cuenta, Inicio de sesión y Cuenta externa. Se llevarán a cabo por el _Servicio usuarios_, que será a su vez el encargado de gestionar la información de cada una de las cuentas y sus estados.

### Mapa
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/57b2765b-58a4-4612-9126-2277d73bb033" width="300" height="550">

Para las funcionalidades del mapa se encargará el _Servicio mapas_ que, comunicándose con la API de Google Maps, será el responsable de mostrar al usuario su ubicación y la de los eventos. Como se accede a él con la barra inferior la propia pantalla es un fragment.

### Añadir evento
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/0e05a3af-e115-46d9-8150-7de91acb944f" width="300" height="550">

En el caso del desplegable para añadir un evento optamos por definir un fragment, ya que, no queremos definir una nueva actividad si no más bien añadir una funcionalidad a la actividad de mapa.

### Cámara
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/565c090f-8f17-4e0f-999f-240ead77799d" width="300" height="550">

Esta pantalla, representada como fragment al que se accede desde la barra inferior, accederá a la cámara del dispositivo para ver el entorno.

### Timeline de eventos
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/1faa5bcb-ce2d-4527-95b7-10df1240f9bd" width="300" height="550">

La Timeline de eventos es fragment que nos mostrará en forma de RecyclerView los distintos eventos que hayan definido los amigos de un usuario y se muestren en el mapa, por lo tanto se hará uso del _Servicio mapas_. Se accederá de nuevo desde el botón correspondiente de la barra inferior.

### Perfil
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/9d0b37c3-41d6-423a-81f4-d53e86e7207f" width="300" height="550">

En la página del perfil veremos la información del usuario, obtenida gracias al _Servicio usuarios_ y a su vez, una timeline reducida de los eventos creados por el propio usuario, esta timeline, de forma análoga a la general usará el _Servicio mapas_. Y como se accede a esta pantalla desde la barra inferior usaremos un fragment.

### Añadir amigos
<img src="https://github.com/MariaGandoy/JAM/assets/90551781/cdcb0395-bc36-4324-84cf-3da1d4d424be" width="300" height="550">

Finalmente el listado de añadir amigos se obtendrá del _Servicio usuarios_, que es el encargado de gestionar la información almacenada de todos los usuarios y por lo tanto, el que realizará búsquedas sobre esta información.
