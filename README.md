Tienda de Ropa - Módulo de Odoo

1. Descripción del proyecto

Este proyecto consiste en el desarrollo de un módulo personalizado para Odoo, orientado a la gestión de una tienda de ropa.

Ha sido desarrollado como parte del ciclo formativo de Desarrollo de Aplicaciones Multiplataforma (DAM), dentro del módulo de Sistemas de Gestión Empresarial (SGE).

El objetivo principal es aplicar los conocimientos adquiridos sobre sistemas ERP y desarrollo de módulos en Odoo, mediante la creación de modelos, relaciones entre datos, vistas y lógica de negocio.

2. Funcionalidades

El módulo permite gestionar diferentes áreas de la tienda, organizadas en tres apartados principales:

Gestión de productos

Permite administrar el catálogo de productos de la tienda.

Entre sus características se encuentran:

* Registro y edición de productos.
* Gestión de nombres, descripciones e imágenes.
* Clasificación por categorías.
* Gestión de tallas y colores.
* Control del stock disponible.
* Registro de precios.
* Control de disponibilidad.
* Cálculo automático del valor total del inventario.
* Asignación de empleados a productos.
* Registro de fechas de alta y actualización.
* Validaciones para evitar precios y cantidades negativas.

Gestión de empleados

Permite mantener un registro de los trabajadores de la tienda.

Incluye los siguientes datos:

* Nombre y apellidos.
* DNI.
* Teléfono.
* Correo electrónico.
* Puesto de trabajo.
* Fecha de contratación.
* Estado del empleado.
* Observaciones.
* Productos asignados.
* Ventas realizadas.

También incorpora validaciones para comprobar la corrección de determinados datos introducidos.

Gestión de ventas

Permite registrar y consultar las operaciones de venta realizadas en la tienda.

Sus principales características son:

* Registro de ventas.
* Asignación de un empleado responsable.
* Selección del producto vendido.
* Registro de cantidades.
* Cálculo automático del importe total.
* Fecha de realización.
* Selección del método de pago.
* Control del estado de la venta.
* Campo de observaciones.

3. Tecnologías utilizadas

Para el desarrollo del proyecto se han utilizado las siguientes tecnologías:

Tecnología	Utilización
Odoo	Plataforma ERP sobre la que se desarrolla el módulo.
Python	Desarrollo de modelos y lógica de negocio.
XML	Definición de vistas e interfaces de usuario.
CSV	Configuración de permisos de acceso.
Git	Control de versiones.
GitHub	Alojamiento y gestión del repositorio.

4. Estructura del proyecto

El proyecto sigue la estructura habitual de un módulo personalizado de Odoo:

TiendaDeRopa_SGE/
│
├── models/
│   ├── __init__.py
│   ├── producto.py
│   ├── empleado.py
│   └── venta.py
│
├── security/
│   └── ir.model.access.csv
│
├── views/
│   ├── producto_views.xml
│   ├── empleado_views.xml
│   └── venta_views.xml
│
├── __init__.py
├── __manifest__.py
└── README.md

Descripción de los directorios y archivos

* models/: contiene los modelos Python que representan las entidades principales del sistema.
* security/: incluye la configuración de los permisos de acceso a los modelos.
* views/: contiene las definiciones XML de las vistas utilizadas en Odoo.
* init.py: permite importar los componentes necesarios del módulo.
* manifest.py: contiene los metadatos, dependencias y archivos necesarios para la instalación del módulo.

5. Instalación

Para instalar el módulo en una instancia de Odoo, se deben seguir los siguientes pasos:

1. Clonar el repositorio:

git clone https://github.com/Alberto2209/AlbertoBarceloCarceller_TiendaDeRopa_SGE.git

2. Copiar el directorio del módulo en la ruta de complementos (addons) de Odoo.
3. Iniciar o reiniciar el servidor de Odoo.
4. Acceder a Odoo con un usuario que disponga de permisos de administración.
5. Activar el modo desarrollador.
6. Actualizar la lista de aplicaciones.
7. Buscar el módulo correspondiente e instalarlo.

6. Objetivos de aprendizaje

Este proyecto permite poner en práctica diferentes conceptos relacionados con el desarrollo y personalización de sistemas ERP:

* Creación de módulos personalizados en Odoo.
* Definición de modelos mediante Python.
* Utilización de diferentes tipos de campos.
* Establecimiento de relaciones entre modelos (Many2one, One2many y Many2many).
* Implementación de campos calculados mediante @api.depends.
* Creación de restricciones y validaciones mediante @api.constrains.
* Diseño de vistas mediante XML.
* Configuración de permisos de acceso.
* Organización y estructuración de módulos en Odoo.

7. Autor

Alberto Barceló Carceller

Proyecto académico desarrollado durante el ciclo formativo de Desarrollo de Aplicaciones Multiplataforma (DAM), en el módulo de Sistemas de Gestión Empresarial (SGE).

8. Licencia

Este proyecto ha sido desarrollado con fines educativos y académicos.
