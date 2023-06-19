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


# :clipboard: Sprint 03 

### :date: 22/05/2023

## Objetivo: 
1. Incorporar formularios reactivos de Registro y Login para la autenticación y formularios para la manipulación (Alta) de servicios/productos/suscripción, según el caso con sus respectivas validaciones.
2. Definición de la Api Rest y los endpoints necesarios para las funcionalidades

### Backlog seleccionado:
####Tareas que quedaron colgadas del Sprint 2:
1. Validaciones inicio de sesión y registro 
2. Validaciones datos de envío
3. Validación datos de tarjeta 
4. Crear lista de deseos: las peticiones necesarias para consumir los datos de la API, validar los datos, procesarlos, mostrarlos en el frontend. (Ver APIs en ISPC) (Implementar como vista) -> Agregar icono correspondiente en el navbar 
5. Favoritos: Crear las peticiones necesarias para consumir los datos de la API, validar los datos, procesarlos, mostrarlos en el frontend.  (Ver APIs en ISPC) (Implementar como vista) -> Agregar icono correspondiente en el navbar.
6. Rutear vista detallada por producto.
7. Implementar la parte lógica de filtros por categoría y filtros por animal.
8. Terminar ABM con el panel de control de Django. 

####Tareas específicas de este sprint: backend, frontend.
1. Definición de la Api Rest y los endpoints necesarios para las funcionalidades de:
2. Registro de usuarios.
3. Login de usuarios.
4. Registro / Alta de al menos 3 productos/servicios/suscripción ( solo desde el rol Administrador, mediante su panel de control).
5. Tablero de control (Gestión) o Dashboard con módulos planteados en la maquetación del FrontEnd según proyecto: 
6. El rol ADMIN pueda ver la lista de usuarios registrados y el listado de los productos/servicios/suscripción según corresponda.
7. Revisar los formularios para ver si utilizamos los input types acorde al dato que se va a ingresar (https://developer.mozilla.org/es/docs/Web/HTML/Element/input).
8. Deberán informar al usuario mediante mensajes personalizados (Validaciones) (Tareas 1 al 5 de lo que quedó del sprint 2)
* NOTA IMPORTANTE **Deberán respetar los colores semánticos que propone Bootstrap, https://getbootstrap.com/docs/5.0/utilities/borders/** NOTA IMPORTANTE
9. Conexión con el backend para el registro e inicio de sesión.
10. Conexión con backend para almacenar los datos de los productos y detalles de producto en la DB a través del modelo en Django.
11. Crear módulo usuario con componente menú de usuario desplegable. 


# :clipboard: Sprint 04 

### :date: 05/06/2023

## Objetivo: Funcionalidades completas (front + back integrado) Proyecto funcional

### Backlog seleccionado:
1. TKM97 Crear Tablero de control para usuarios: Mostrar catálogo (mínimo 3 productos o servicios o suscripción). Seleccionar para comprar. santi
Crear templates home y templates de cada endpoint (login-logout-registrarse-perfil-vista de usuarios, productos agregar y ver productos) Referenciar en la #TK96 
2. TK98 Simular Pago con API Mercado Pago o similar. https://www.mercadopago.com.ar/developers/es/docs#online-payments
3. TK99 Demo final en video con participación de todo el equipo describiendo todas las funcionalidades. (quien no explique en el mismo alguna de las funcionalidades/código/gestión del proyecto, no será tenido en cuenta para calificación)
4. TK106 crear componente favoritos y agregarle funcionalidad de agregar producto(misma lógica de lista de deseos), referenciar [HU32] Añadir o quitar productos de la lista de deseos 
5. TKM100 agregar funcionalidad para filtrar por animal y categorías, agregar funcionalidad para filtrar por animal y se puede reutilizar la lógica para la #240 Filtrar por categorías (ya se creó)
6. TKM101 crear template para componente perfil, referenciar en #TK 89 
7. TKM102 cambiar el endpoint para obtener los productos y rutear cada producto con su vista detallada, referenciar en #TK71 (Aylen)
8. TKM103 hacer template de menú usuario y rutearle los componentes al menú  perfil, lista de deseos, favoritos, función logout, referenciar en #TK91
9. TKM104 agregar icono usuario y carrito al navbar y rutearle el componente menu, referenciar #TK55 
10. TKM105 hacer template de lista de deseos y darle funcionalidad para agregar producto, referenciar #TK74 
11. TKM107 darle funcionalidad al botón emergencias, al hacer click lleve  a una llamada, sacarlo de la página de ecommerce
https://rafarjonilla.com/tutorial/crear-enlace-html-para-llamar-por-telefono/
11. TK108 - Refactorizar navbar y footer según el diseño sugerido por Yani, cambiar el ruteo para que el navbar y el footer del petshop sean distintos a los del resto de la página.
12. TKM109 -  Crear y rutear el componente carrito en el frontend. Linkear con [HU39] (Santiago)
13. TKM110 -  Crear clase carrito en el backend. Linkear con [HU39] 
14. TKM111 - Implementar inicio de sesión y cierre de sesión 

Observaciones:
* Implementar API MercadoPago para simular pagos
* En caso de no lograr la conexión con mp, podemos hacer con json que devuelva siempre la misma respuesta
* El equipo se enfocara en sacar adelante todas las tareas de modificación del frontend ya que es mucho y uno solo se encargara de las que quedan del backend 
