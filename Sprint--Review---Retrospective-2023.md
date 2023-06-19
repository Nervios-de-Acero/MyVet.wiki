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

# Sprint 2 Retrospective
* Fue un sprint muy difícil porque había que lograr muchas cosas que requerían conocimientos que no teníamos. 
* El material fue escaso y no se subió a tiempo, además no se explicaba cómo hacer cosas que se pedían en las rúbricas, como por ejemplo la integración de servicios.
* Fue muy complicado coordinar los tiempos de cada uno para estudiar y aprender los temas.
* 15 días son muy poco tiempo.
* Mejoró la gestión del tiempo en algunos miembros y algunos aspectos.
* Sirvió dedicarle un par de días al estudio de lo teórico.
* Dividirse por área en la que se sintieran más cómodos  sirvió mucho, ayudó a que se pudieran realizar mejor algunas tareas.

### Sugerencias:
* Enfocarse más en la tarea de uno, investigar específicamente primero y no dejar para el último
* Tener más claras las tareas a realizar y a quién se le asignan, para que se pueda investigar sólo para esa tarea y resolver esos problemas.
* Implementar las dailys en una planilla de excel, para poder identificar los bloqueantes en conjunto, resaltando palabras claves

## Sprint 2 Review
* No se logró implementar el responsive en toda la página.
* Se implementaron algunos efectos y animaciones en los botones.
* Se logró el ruteo de varios componentes pero faltó el ruteo del producto hacia su vista detallada.
* Se logró completar las tareas referentes a formularios, faltan agregarles sus respectivas validaciones.
* Se crearon los componentes “Lista de deseos” y “Favoritos”, los cuales sólo consisten en los template y no se muestran en ningún lado.
* Se crearon los componentes “promociones bancarias” y “tipos de envío” ambos con su respectivo ruteo.
* Se crearon dinámicamente los productos, falta el ruteo.
* Se creó modelo de datos en Django y se implementó Django-Admin.
* Se crearon los template de filtros por categoría y filtros por animal, falta la parte lógica.
* Se creó el archivo JSON con los respectivos endpoint, productos, categorías, tipo_animal.
* No se logró realizar completamente el ABM con el panel de control de Django.

# Sprint 3 Retrospective
* Fue un sprint muy difícil porque había que lograr muchas cosas que requerían conocimientos que no teníamos. 
* El material fue escaso y no se subió a tiempo, además no se explicaba cómo hacer cosas que se pedían en las rúbricas.
* Fue muy complicado coordinar los tiempos de cada uno para estudiar y aprender los temas.
* 15 días son muy poco tiempo.
* Decayó la gestión del tiempo.


## Sprint 3 Review
* No se logró implementar el método de login, registro y logout con los endpoints del Backend.


# Sprint 4 Retrospective
* Fue un sprint muy difícil porque había que lograr muchas cosas que requerían conocimientos que no teníamos. 
* El material fue escaso y no se subió a tiempo, además no se explicaba cómo hacer cosas que se pedían en las rúbricas.
* Fue muy complicado coordinar los tiempos de cada uno para estudiar y aprender los temas.
* 15 días son muy poco tiempo.
* Decayó la gestión del tiempo.
* Decayó la moral del grupo.
* Mucha frustración. 


## Sprint 4 Review
* No se logró implementar la pasarela de pago.
* No se logró la simulación de pago 