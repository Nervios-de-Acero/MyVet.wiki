# :clipboard: Sprint 0 

### :date: 11/04/2023

Una vez puesto en marcha el Sprint 0, el equipo se reunió para definir lo que se va a realizar durante el mismo, la creación del módulo Ecommerce.
Se decidió seguir trabajando con el repositorio grupal creado anteriormente ya que seguiremos con la app MyVet, también se creó su  respectivo project con estilo Kanban. Se definieron los requerimientos del IEEE830 de MyVet y las HU correspondientes al proyecto a partir de los requerimientos. Se dejó definido los días y horarios para las reuniones de acuerdo a la disponibilidad de cada integrante del grupo. Se marcó la fecha de finalización.

Además se realizaron las siguientes tareas:
- Se revisó toda la documentación (rúbricas, devolución sprint 2 2022, documento IEEE830, evidencia 2).
- Se elaboró una lista de tareas pendientes a partir de la documentación.
- Se decidió que la venta offline será por whatsapp business.
- Se revisó el repositorio del proyecto y la devolución del sprint 2 para ver qué tareas quedaron por corregir.


# :clipboard: Sprint 01 

### :date: 24/04/2023


Se realizó una reunión de todo el equipo para despejar dudas y realizar la organización inicial del sprint y la división de tareas, en la cual:
* terminamos de instalar las herramientas de trabajo entre todos
* repasamos las rúbricas del sprint 1
* se creó el milestone del sprint 1
* dividimos tareas de creación de scripts con Python.
* dejamos en el foro una pregunta con respecto a la rúbrica de Python
* Se dejó hecha una historia de usuario para que cada miembro cargue una task relacionada al script que le toca hacer.


# :clipboard: Sprint 02 

### :date: 09/05/2023

## Objetivo: Implementar la API Rest y el framework Django

### Backlog seleccionado:

* [HU24] - Funcionalidad de botones "registrarse" e "iniciar sesión" #83
* [HU32] - Añadir o quitar productos de la lista de deseos #154
* [HU33] - Añadir o quitar de favoritos #156
* [HU34] - Elegir método de pago #166
* [HU36] - Elegir métodos de envío #164
* [HU41] - Buscar por animal #158
* [HU42] - Ver promociones y ofertas #157
* [HU46] - Acceder a información de promociones bancarias #209
* [HU47] - Ver información de los tipos de envío #236

### Tareas:
1. Crear componente para inicio de sesión: Incluir campo para mail y contraseña. Añadir un botón o enlace por si se olvidó la contraseña. (Implementar funcionalidad en Sprint 3)
1. Crear componente de registro: Incluir nombre completo, email, nueva contraseña y repetición de contraseña. Incluir validaciones en la tarea.
1. Crear componente para datos de tarjeta: Formulario que se mostrará al comprar. Incluir: Nro de tarjeta, fecha de vencimiento, cvv, nombre completo y DNI del titular, tipo de tarjeta, banco y cuotas. Incluir validaciones en la tarea.
1. Crear componente para datos de envío: Formulario que se mostrará al comprar. Incluir: Calle, altura, código postal, barrio, ciudad, observaciones. Incluir validaciones en la tarea.
1. Lista de deseos: Crear las peticiones necesarias para consumir los datos de la API, validar los datos, procesarlos, mostrarlos en el frontend.
1. Favoritos: Crear las peticiones necesarias para consumir los datos de la API, validar los datos, procesarlos, mostrarlos en el frontend. 
1. Crear componente para mostrar promociones bancarias: Crear vista que muestre una lista con las promociones bancarias disponibles. Rutear de modo que se acceda desde el componente ‘promociones bancarias’
1. Crear componente para mostrar tipos de envío: Crear vista que muestre las opciones de envío de la página. Rutear de modo que se acceda desde el componente ‘promociones bancarias’
1. Agregar lógica para crear productos dinámicamente: Incluir routing para que por cada producto se acceda a una vista detallada del mismo.
1. Crear modelo de datos en Django: Organizar los datos de acuerdo a la estructura que utilizamos para la base de datos en SQL si es de ayuda. No olvidar que la tabla ‘Producto’ debe incluir un campo de tipo String con el animal.
1. Crear permisos y roles con Django-Admin: Crear usuarios o administradores. Asignarle todos los permisos al administrador.
1. Crear filtros por categoría: Filtrar los productos de forma que se muestren los de la categoría seleccionada. Combinar con filtros por animal.
1. Crear filtros por animal: Filtrar los productos de forma que se muestren los del animal seleccionado. Combinar con filtros por categoría
1. Crear el formulario para agregar una tarjeta: Incluir validaciones. (Se terminará de implementar en el Sprint 3)

### Observaciones: 

* Implementar API Rest con [npm json-server](https://www.npmjs.com/package/json-server)
* Utilizar [Fake Store Api](https://fakestoreapi.com/docs) como adicional
* El equipo se dividirá en dos grupos que se encargarán de distintas tareas según orientación.
* Se repartieron los temas a estudiar según el equipo.
* Se estableció un límite hasta el día viernes 12/05 para repasar el contenido teórico, pudiendo consultar con el equipo y realizar reuniones si es necesario.
* Se estableció el día sábado 13/05 como fecha tentativa para realizar una reunión general de avances.

