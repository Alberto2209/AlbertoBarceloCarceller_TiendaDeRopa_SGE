# Tienda de Ropa SGE

Módulo personalizado de **Odoo 19** desarrollado en Python y XML para la gestión de una tienda de ropa.

El proyecto forma parte del módulo formativo de Sistemas de Gestión Empresarial (SGE) y tiene como objetivo ampliar las funcionalidades de Odoo mediante la creación de modelos, vistas y permisos personalizados.

## Descripción del proyecto

**Tienda de Ropa SGE** es una aplicación desarrollada para adaptar el entorno ERP de Odoo a las necesidades de una tienda de ropa.

El módulo permite organizar diferentes áreas del negocio mediante modelos personalizados para productos, empleados y ventas.

### Objetivos

- Desarrollar un módulo personalizado para Odoo 19.
- Crear modelos de datos utilizando Python.
- Diseñar interfaces mediante vistas XML.
- Configurar permisos de acceso y seguridad.
- Integrar los diferentes modelos dentro del entorno de Odoo.

## Tecnologías utilizadas

| Tecnología | Descripción |
|---|---|
| Python | Desarrollo de modelos y lógica del módulo. |
| XML | Definición de vistas e interfaces de usuario. |
| Odoo 19 | Plataforma ERP utilizada para el desarrollo. |
| PostgreSQL | Sistema de gestión de bases de datos de Odoo. |
| Git | Control de versiones. |
| GitHub | Alojamiento y gestión del repositorio. |

## Funcionalidades

El módulo se organiza en tres áreas principales:

### Gestión de productos

- Modelo personalizado para los productos de la tienda.
- Gestión de la información de los artículos.

### Gestión de empleados

- Modelo para registrar empleados.
- Administración de la información del personal.

### Gestión de ventas

- Modelo personalizado para gestionar las ventas.
- Integración con los modelos del módulo.

## Estructura del proyecto

```text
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
```

### Descripción de los directorios

| Directorio / Archivo | Descripción |
|---|---|
| `models/` | Contiene los modelos Python del módulo. |
| `security/` | Configuración de permisos de acceso. |
| `views/` | Definición de las vistas XML. |
| `__manifest__.py` | Metadatos, dependencias y configuración del módulo. |
| `__init__.py` | Inicialización de los componentes del módulo. |

## Instalación

Para instalar el módulo es necesario disponer de una instalación funcional de Odoo 19.

1. Clonar el repositorio:

```bash
git clone https://github.com/Alberto2209/AlbertoBarceloCarceller_TiendaDeRopa_SGE.git
```

2. Colocar la carpeta del proyecto dentro de una ruta de complementos (`addons`) reconocida por Odoo.

3. Reiniciar el servidor de Odoo.

4. Acceder a Odoo con un usuario administrador.

5. Activar el modo desarrollador y actualizar la lista de aplicaciones.

6. Buscar el módulo **Tienda de Ropa SGE** e instalarlo.

## Conocimientos aplicados

Durante el desarrollo del proyecto se han trabajado los siguientes conceptos:

- Desarrollo de módulos personalizados en Odoo.
- Programación orientada a objetos con Python.
- Creación y configuración de modelos.
- Diseño de vistas XML.
- Gestión de permisos y seguridad.
- Integración de modelos dentro de un sistema ERP.
- Control de versiones mediante Git y GitHub.

## Autor

**Alberto Barceló Carceller**

Proyecto académico desarrollado para el módulo de Sistemas de Gestión Empresarial (SGE).

---

**Repositorio:** [Tienda de Ropa SGE - GitHub](https://github.com/Alberto2209/AlbertoBarceloCarceller_TiendaDeRopa_SGE)
