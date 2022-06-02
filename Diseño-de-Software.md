DISEÑO DE SOFTWARE

1. TIPO DE OBJETOS PARA LOS CASOS DE USO.

1.1. Actualizar Juego.

* Objetos Entidad:
Se creará una base de datos que se actualizará constantemente la cual contará con las siguientes tablas:
> Tabla de información general de usuarios y passwords.
> Tabla de ranking de jugadores.
> Tabla de actualizaciones disponibles.

* Objetos Frontera:
Se identifica para este caso de uso los siguientes objetos frontera:
> Conexión con el servidor principal en búsqueda de actualizaciones.
> Conexión con el servidor principal para actualizar información.

* Objetos Control:
Se identifica para este caso de uso los siguientes objetos control:
> Ingresar datos personales de jugadores.
> Ingresar puntajes de jugadores.


1.2. Cargar Complementos.

* Objetos Entidad:
Se creará una base de datos que se actualizará constantemente la cual contará con las siguientes tablas:
> Tabla de los procesos requeridos para el funcionamiento del juego y almacenamiento de errores generados.

* Objetos Frontera:
Se identifica para este caso de uso los siguientes objetos frontera:
> Conexión con el servidor principal para cargar complementos del juego.

* Objetos Control:
Se identifica para este caso de uso los siguientes objetos control:
> Listado de complementos del juego.


1.3. Cargar Partida.

* Objetos Entidad:
Se conectará con las siguientes tablas de la base de datos.
> Tabla de información general de usuarios y passwords.
> Tabla de los procesos realizados desde el servidor al cliente.

* Objetos Frontera:
Se identifica para este caso de uso los siguientes objetos frontera:
> Conexión con el servidor principal para cargar avances de partidas anteriores.

* Objetos Control:
Se identifica para este caso de uso los siguientes objetos control:
> Cargar partida guardada anteriormente.


1.4. Configuración Básica.

* Objetos Entidad:
Se conectará con las siguientes tablas de la base de datos.
> Tabla de información general de usuarios y passwords.
> Tabla de los procesos realizados desde el servidor al cliente.

* Objetos Frontera:
Se identifica para este caso de uso los siguientes objetos frontera:
> Conexión con el servidor principal para cargar configuraciones básicas o establecidas por el usuario.

* Objetos Control:
Se identifica para este caso de uso los siguientes objetos control:
> Cargar configuración personalizada por el usuario o por defecto.


1.5. Dificultad.

* Objetos Entidad:
Se conectará con las siguientes tablas de la base de datos.
> Tabla de información general de usuarios y passwords.

* Objetos Frontera:
Se identifica para este caso de uso los siguientes objetos frontera:
> Conexión con el servidor principal para guardar configuraciones nuevas.

* Objetos Control:
Se identifica para este caso de uso los siguientes objetos control:
> Seleccionar dificultad para juego nuevo.
> Guardar configuración.


1.6. Ejecutar Juego.

* Objetos Entidad:
Se conectará con las siguientes tablas de la base de datos.
> Tabla de información general de usuarios y passwords.
> Tabla de actualizaciones disponibles.

* Objetos Frontera:
Se identifica para este caso de uso los siguientes objetos frontera:
> Conexión con el servidor principal para confirmar información del jugador y descargar el instalador del juego.

* Objetos Control:
Se identifica para este caso de uso los siguientes objetos control:
> Descargar juego desde web.
> Instalar juego en pc.


1.7. Guardar Partida.

* Objetos Entidad:
Se conectará con las siguientes tablas de la base de datos.
> Tabla de información general de usuarios y passwords.
> Tabla de los procesos realizados desde el servidor al cliente.

* Objetos Frontera:
Se identifica para este caso de uso los siguientes objetos frontera:
> Conexión con el servidor principal para confirmar información del jugador y guardar partida.

* Objetos Control:
Se identifica para este caso de uso los siguientes objetos control:
> Guardar partida.


1.8. Jugar.

* Objetos Entidad:
Se conectará con las siguientes tablas de la base de datos.
> Tabla de información general de usuarios y passwords.
> Tabla de ranking de jugadores.

* Objetos Frontera:
Se identifica para este caso de uso los siguientes objetos frontera:
> Conexión con el servidor principal para confirmar información del jugador y guardar información del errores y procesos del juego.

* Objetos Control:
Se identifica para este caso de uso los siguientes objetos control:
> Jugar.


2. DIAGRAMAS EN MERMAID.

2.1. Diagrama de Clases:

![mermaid-diagram-20220601015530](https://user-images.githubusercontent.com/61854549/171579403-8b3450fe-6b80-4d3c-9ac5-1a11b7aaef0c.png)


2.2. Diagrama de Secuencia:

![mermaid-diagram-20220602021802](https://user-images.githubusercontent.com/61854549/171579608-cc756684-8c05-470f-b429-68457db5e239.png)


2.3. Modelo Entidad Relación.

![mermaid-diagram-20220602005253](https://user-images.githubusercontent.com/61854549/171579748-e8fd03d6-a87e-440b-8981-6f2094ac805b.png)


