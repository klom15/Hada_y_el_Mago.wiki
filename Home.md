Welcome to the Hada_y_el_Mago wiki!

REQUISITOS.

1. DOCUMENTO DE VISIÓN.

1.1. Situación actual.

La empresa Xj desea incluir en su línea de juegos tipo ARCADE un nuevo proyecto con el que busca captar la atención de más clientes en especial público entre 12 y 20 años. En ocasiones anteriores la compañía ha adquirido distintos juegos, pero no ha alcanzado el objetivo propuesto y busca innovar con un nuevo proyecto. 

Después de la investigación de mercado realizada por la compañía esta logro determinar la población a la que se desea llegar, el tipo de juego y la historia que llamara la atención de los visitantes de la web. También identificaron algunas estrategias de marketing online para ampliar las visitas y promocionar el nuevo proyecto.

Actualmente la única interacción de la empresa con el usuario es un servidor privado que responde a las solicitudes de la página web y entrega los complementos requeridos, adicional envía actualizaciones y guarda una robusta base de información de tutoriales y ayudas para los juegos. En el siguiente diagrama de actividades se evidencia la situación actual del proceso:

![image](https://user-images.githubusercontent.com/61854549/160298546-60aa9187-ecc8-48a5-a647-c7175c26fdd1.png)


1.2. Sistema Propuesto.

Juego de calidad que se adapte a las especificaciones requeridas y que proyecte gráficamente la historia que el negocio quiere mostrar. El juego será completamente gratis y se monetizará por medio de anuncios publicitarios para el público identificado en la investigación de mercado.

Beneficios:

* Mejora la experiencia del usuario en la web al brindar la opción de probar el juego sin descargarlo.
* Una opción nueva para los usuarios registrados que pueden estar agotados de los mismos juegos.
* Incrementa las visitas de los usuarios registrados a la página web.
* Incremento en la monetización por anuncios publicitarios al jugar en el demo de la web.

A continuación, se muestra un diagrama de actividades con el sistema propuesto:

![image](https://user-images.githubusercontent.com/61854549/160298586-af830ddf-11b5-4137-8602-56a13cf4616e.png)


1.3. Objetivos.

* Incrementar un 10% los registros de usuarios nuevos en la página web.
* Incrementar un 25% las descargas de juegos en la página web.
* Mejorar un 5% la encuesta sobre experiencia de usuario al momento de interactuar con la página web.
* Desarrollar los primeros tres niveles que contarían la primera parte de la historia que desea mostrar la compañía.


1.4. Características.

* Los usuarios deben de estar registrados en la página para poder disfrutar de los distintos juegos que se encuentran disponibles en la página.
* Los usuarios podrán jugar un demo del juego del Hada y el Mago durante la visita en la página sin necesidad de descargar instaladores. 
* Los usuarios pueden leer información sobre tutoriales y ayudas incluyendo el juego del Hada y el Mago.
* Los usuarios podrán descargar el juego del Hada y el Mago completamente gratis.


1.5. Limites.

* El sistema no lanzará el juego completo ya que la historia tendrá distintas partes.
* El demo solo alcanzara el primer nivel del juego.
* El sistema no se actualizará automáticamente.
* El sistema tendrá documentación básica, pero será la empresa la que se encargue de realizar los tutoriales y ayudas que se subirán en la web.


1.6. Restricciones:

* El juego no debe de tener contenido xenofóbico, pornográfico, que incurra en altos niveles de violencia o que afecte negativamente las emociones de algún usuario.
* Las características mínimas para ejecutar el juego se especificarán al momento de la descarga, si no se cuenta con estas la descarga no se completará.
* El servidor privado aún no cuenta con grandes características por tal razón el intercambio de información con los usuarios será limitado.


1.7. Interesados.

![image](https://user-images.githubusercontent.com/61854549/160298792-5cd1dfbf-48e4-483b-8363-29c19c71312e.png)

![image](https://user-images.githubusercontent.com/61854549/160317944-be0fee7c-c8c8-4288-9453-af56b6dac0f4.png)

![image](https://user-images.githubusercontent.com/61854549/160298833-fd83a3ef-f2ed-4a41-825b-4685fcab2041.png)

![image](https://user-images.githubusercontent.com/61854549/160298889-dc40d699-af55-491c-a285-fa268e259652.png)


1.8. Reglas del negocio.

* De acuerdo a la ley 1554 de 2012 sobre la clasificación de videojuegos el proyecto estará catalogado de abierta circulación en el subgrupo de juegos con situaciones de naturaleza fantástica que incluye personajes humanos y no humanos distinguibles a la vida real.
* Se tendrán en cuenta algunas categorías establecidas por Entertainment Software Rating Board, sistema de clasificación norteamericano el cual da garantía de que el contenido no infringe la ley y puede estar disponible para edades entre 12 y 20 años.
* El desarrollo del juego se debe adaptar a la historia entregada por la empresa y no debe modificarse.
* Se tendrán encuentros sincrónicos con las áreas relacionadas para identificar los detalles mínimos y necesarios que lleven al buen desarrollo del juego y de la historia, también se compartirán avances y se solucionaran las dudas que surjan.


1.9. Glosario.

* Juego tipo Arcade: Se caracterizan por su jugabilidad simple, repetitiva y de acción rápida. Es un calificativo para englobar juegos típicos de máquinas recreativas.
* Marketing online: Todas aquellas acciones y estrategias publicitarias o comerciales que se ejecutan en los medios y canales de internet para captar atención de los cibernautas.
* Servidor privado: Sistema privado de alojamiento de información el cual responde a los requerimientos de las páginas web configuradas.
* Ley 1554 de 2012: Por la cual se dictan normas sobre la operación y funcionamiento de establecimientos que prestan servicio de videojuegos y se dictan otras disposiciones.



2. DIAGRAMA DE CASOS DE USO.

2.1. Juego Descargado en el equipo del usuario:

![image](https://user-images.githubusercontent.com/61854549/160318010-0af9c7f2-15c8-403f-af5f-6a80c6a2193a.png)

Actores:
* Servidor Privado: Servidor de la empresa que contiene los complementos y actualizaciones necesarias para el desempeño correcto del sistema.
* Usuario: Jugador que previamente descargo e instalo el juego en su computadora.

Casos de uso:
* Actualizar Juego: actualizaciones disponibles para que el usuario las instale, mejora el desempeño y seguridad del juego.
* Cargar Complementos: Envía complementos necesarios para el funcionamiento del juego.
* Cargar Partida: Cargar avance realizado en sesiones anteriores.
* Configuración Básica: Opciones disponibles para la jugabilidad del sistema.
* Dificultad: Nivel de dificultad del juego, puede seleccionar entre fácil, medio o difícil.
* Ejecutar Juego: Juego descargado e instalado en el pc del usuario.
* Guardar Partida: Guardar avance realizado durante la sesión del juego.
* Jugar: Empezar el juego y desarrollo de la historia.

2.2. Demo del juego desde la página web.

![image](https://user-images.githubusercontent.com/61854549/160318133-315ab711-330d-4c1c-9fba-43102c983db2.png)

Actores:
* Servidor Privado: Servidor de la empresa que contiene los complementos y actualizaciones necesarias para el desempeño correcto del sistema.
* Usuario: Jugador que previamente descargo e instalo el juego en su computadora.
* Hosting: Proveedor del servicio de hosting donde se almacena la página web.

Casos de uso:
* Ejecutar Juego: El usuario visitante de la página web podrá jugar un DEMO del juego.
* Cargar Complementos: Envía complementos necesarios para el funcionamiento del juego.
* Visitar Página Web: Pagina de la empresa que cuenta con los juegos disponibles.
* Jugar: Iniciar el juego y desarrollo de la primera parte de la historia.


3. HISTORIAS DE USUARIOS

3.1.
Nombre: Ejecutar juego.
Descripción: Como jugador puedo ejecutar el juego que descargue de la página web e instale previamente para disfrutar de la historia del Hada y el Mago y mantenerme entretenido durante algunas horas.
Comprobación (Criterios de aceptación): Dado que ya descargué el juego en mi equipo cuando lo instale o si lo instale anteriormente entonces podre ejecutarlo.
Conversación (Detalles): Se debe contar con características de hardware y software mínimas para la ejecución del juego.

3.2.	
Nombre: Configurar Partida.
Descripción: Como jugador puedo configurar una nueva partida para iniciar el juego.
Comprobación: Dado que ya ejecuté el juego y cuando acabé el intro de la historia entonces podre configurar una nueva partida.
Conversación: 
* El jugador tendrá la opción de ver un intro de la historia para contextualizarse sobre el objetivo del juego.
* La configuración será sobre la dificultad del juego, esta puede ser fácil, normal o difícil.

3.3.
Nombre: Cargar Partida.
Descripción: Como jugador puedo cargar una partida que había iniciado anteriormente para continuar con el juego y el desarrollo de la historia.
Comprobación: Dado que ya ejecuté el juego y cuando acabé el intro de la historia entonces podre cargar una partida guardada.
Conversación: 
* El jugador tendrá la opción de ver un intro de la historia para contextualizarse sobre el objetivo del juego.
* La partida se cargará con el avance alcanzado en partidas anteriores.

3.4.	
Nombre: Jugar al Hada y el Mago.
Descripción: Como jugador puedo disfrutar de la historia realizando movimientos y atrapando artículos en una ambientación mágica para alcanzar puntos que me lleven al objetivo final del juego que es rescatar el Hada.
Comprobación (Criterios de aceptación): Dado que ya configuré la partida cuando selección la dificultad o cargue una anterior entonces podre disfrutar de las características y aventuras del Hada y el Mago.
Conversación (Detalles):
* Se mantendrán los estándares establecidos en la ley 1554 de 2012.
* Se mantendrán los estándares establecidos por ESRB.
* Se usarán las teclas básicas para las acciones del personaje; flecha arriba, flecha abajo, flecha a la derecha, flecha a la izquierda, tecla z, x, a, s.

3.5.	
Nombre: Guardar Partida.
Descripción: Como jugador puedo guardar los avances alcanzados en mi partida para luego continuar con él en otro momento.
Comprobación (Criterios de aceptación): Dado que ya estoy jugando una partida cuando no pueda continuar con el entonces guardare la partida para continuar en otro momento.
Conversación (Detalles): Se guardará la partida para luego continuar en el mismo punto.

3.6.	
Nombre: Actualizar Juego.
Descripción: Como jugador puedo actualizar el juego con nuevos obstáculos o artículos para buscar nuevos retos y aumentar el puntaje.
Comprobación (Criterios de aceptación): 
* Dado que ya ejecuté el juego y cuando acabe el intro de la historia entonces podre actualizar el juego.
Conversación (Detalles):
* Las actualizaciones estarán disponibles a medida que el videojuego lo requiera.
* Las actualizaciones debe de solicitarlas el jugador ya que no se harán automáticamente.


4. CREACIÓN DE PROYECTO EN JIRA.

![image](https://user-images.githubusercontent.com/61854549/160336135-327b2af6-d5ec-46e7-b78e-189178d3c849.png)






