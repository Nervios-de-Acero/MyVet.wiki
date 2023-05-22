# Sprint 0
## Retrospective
El equipo empezó motivado con ganas de trabajar ya que podíamos continuar con el proyecto anteriormente arrancado MyVet, se decidió quien sería el Scrum Master de forma rápida pero se sigue confundiendo el papel con el de líder. 

En mitad de Sprint la moral del equipo decayó, cada miembro se encontraba ocupado con sus cosas personales por lo que el ritmo de trabajo y los participantes en las reuniones de trabajo variaba.

También se noto que miembros del equipo tienen dudas respecto al tema que estamos trabajando y se las guardan.
No hubo comunicación entre los miembros del equipo en cuanto a la funcionalidad de los componentes que componen el Ecommerce y cuando se realizaron algunas HU no concordaban en los pasos del usuario
Otra cosa en la que falló el equipo fue dejar para último momento la realización de las tareas.

# Sprint 1
## Retrospective

* Mejoró mucho la gestión del tiempo, aunque quedaron cosas para el último.
* Se perdió tiempo de trabajo porque teníamos que aprender los conceptos de Angular primero.
* Mejoró mucho la participación diaria y en las reuniones.
* Implementar las dailys a manera de informe tuvo un impacto positivo para ayudar a tomar conciencia de lo que realmente se estuvo haciendo en el día y cómo gestionó el tiempo. También sirvió para identificar mejor los problemas que nos impedían seguir.
* Respecto a las pautas de trabajo, en los últimos sprints se insistió más en que se comunicaran las dudas lo antes posible para evitar futuros bloqueantes y atrasar al equipo.
* La restricción de los merges en Github fue muy efectivo, nos ayudó a acostumbrarnos a leer y revisar el código del otro y evitó que se mergearan errores sin que lo supiéramos.
* Propuestas: 
  * Intentar realizar la puesta en escena de lo funcional lo antes posible para corregirlo después.
  * Dedicarle un tiempo a repasar lo teórico antes de poder pasar a lo práctico.
  * Realizar diagramas o apuntes para documentar el progreso.
  * Si la tarea no es muy urgente, ir rotando al revisor de las PR, o que se los asigne a todos y se dejen comentarios.

## Review
* Se logró refactorizar el código viejo del sitio de la veterinaria en Angular, creando los módulos Shared y Pages para contenerlos.
* El css no está completamente adaptado, por lo cual el sitio no es responsive, además se decidió que se rediseñaría la página para que fuera más acorde con la estética del Petshop.
* Se creó el módulo Ecommerce, que contiene todos los componentes que corresponden al Petshop, los cuales se deben mostrar dentro del componente con el mismo nombre.
* Se logró implementar el ruteo entre los componentes.
* La página está harcodeada, se deben crear los componentes dinámicamente y crear la lógica correspondiente.
* No se logró implementar el componente de búsqueda por filtro.
* Queda pendiente implementar el responsive de la página y algunos efectos y animaciones para los botones.
* Se debe rutear el botón “Ver más” de cada producto
