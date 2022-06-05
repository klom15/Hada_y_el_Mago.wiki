ARQUITECTURA DE SOFTWARE.

1. ATRIBUTOS DE CALIDAD DEL SISTEMA.

1.1. Disponibilidad:
La empresa ya tiene implementado un servidor privado el cual almacenara los complementos y actualizaciones necesarias para el funcionamiento correcto del juego. Estos serán descargados por el usuario al momento de jugar ya que los recursos serán compartidos entre maquina local y servidor, adicional el juego estará generando reportes constantes al servidor sobre errores generados y los procesos realizados. El servidor debe de estar activo las 24 horas del día por esto se cuenta con un sistema distribuido el cual tiene la capacidad de dar respuesta si ocurren fallas en alguna de las maquinas que compone el servidor principal. También se cuenta con un servidor que hace la funcionalidad de cache donde los jugadores tengan acceso a los complementos más usados al momento de ejecutar el juego y así reducir la carga del servidor principal.

1.2. Seguridad:
Cada usuario deberá estar registrado en la página oficial para poder descargar, actualizar y jugar los juegos disponibles. Se realizará una autenticación al momento de conectar con el servidor para eventos de descargas, actualizaciones o simplemente el cargue de complementos. Se enviará correo electrónico si se inicia sesión desde un equipo diferente al habitual. La empresa cuenta con una dependencia dedicada a la seguridad informática y la protección de datos de los usuarios.

1.3. Modificabilidad:
El juego estará abierto a modificaciones ya que por solicitud de la empresa se habilitarán nuevos escenarios con otras características. El desarrollo del juego tendrá un patrón de diseño Singleton el cual facilitará la inclusión de nuevos módulos.

1.4. Capacidad de prueba:
A medida que el juego se implemente la empresa dispone de un estándar de calidad riguroso el cual garantiza que se cumplan las restricciones especificadas como evitar contenido xenofóbico o pornográfico. Adicional se harán pruebas técnicas antes de ser lanzado el juego. Se habilitarán actualizaciones para los usuarios teniendo en cuenta que después de puesto en marcha el juego se pueden encontrar bugs o errores.

1.5. Portabilidad y Usabilidad:
El juego está desarrollado solo para usarse en computadores con características básicas de un equipo actual. Se desplegarán actualizaciones a medida que se recolecte información sobre errores y desempeño del juego. La página principal cuenta con ayudas, tutoriales y manuales para la instalación y desarrollo del juego. Además, se habilita dentro de la página un blog para que cada usuario comparta sus experiencias de juego o ayuden a otros usuarios.


2. PATRÓN DE ARQUITECTURA.
Teniendo en cuenta el tipo de sistema que se implementara y los atributos de calidad especificados anteriormente se define el patrón de Microservicios para la implementación del proyecto. El objetivo con este patrón es que se tenga independencia por cada uno de los servicios disponibles para el uso del juego.


3. MODELO 4 + 1.

3.1. Vista Lógica.

* Diagrama de Clases:

![DiagClases](https://user-images.githubusercontent.com/61854549/172065956-1c5ae751-3e7a-4620-8e2a-2ab92e67860c.png)

* Diagrama de Secuencia:

![DiagSecu](https://user-images.githubusercontent.com/61854549/172065984-ea88f5bb-dba2-4972-b534-ceaf47014ae7.png)


3.2. Vista de Desarrollo.

* Diagrama de Componentes y Paquetes:

![DiagramComp drawio](https://user-images.githubusercontent.com/61854549/172066008-6ea801c7-3efa-43fb-9087-aee1b8f0169a.png)


3.3. Vista de Procesos.

* Diagrama de Actividades:

![DiagramaAct drawio](https://user-images.githubusercontent.com/61854549/172066042-72674c54-e15a-4013-9d42-dd45bbd7ef08.png)


3.4. Vista de Despliegue.

* Diagrama de Despliegue:

![DiagDespliegue drawio](https://user-images.githubusercontent.com/61854549/172066065-08c2629e-0639-4b27-b540-d9ceddcdb0e7.png)


3.5. Vista de Escenarios.

* Diagrama de Casos de Uso:

![image](https://user-images.githubusercontent.com/61854549/172066078-877848a7-4095-43d7-8b7f-0921743d5dd8.png)


