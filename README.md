
# Sistema de Gestión de Productos

Aplicación web desarrollada con **Python, Flask y MySQL**, que permite administrar productos mediante operaciones CRUD (Crear, Consultar, Actualizar y Eliminar).

El proyecto utiliza una arquitectura **MVC (Modelo-Vista-Controlador)**, Flask Blueprint para organizar las rutas, Jinja2 para renderizar las vistas y SQL puro mediante PyMySQL para interactuar con la base de datos.

La gestión del entorno y las dependencias se realiza mediante **uv**, el gestor de proyectos y paquetes de Python desarrollado por Astral.

---

## Tabla de contenido

- [Descripción del proyecto](#descripción-del-proyecto)
- [Características principales](#características-principales)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Arquitectura del proyecto](#arquitectura-del-proyecto)
- [Requisitos previos](#requisitos-previos)
- [Instalación y configuración](#instalación-y-configuración)
- [Configuración de la base de datos](#configuración-de-la-base-de-datos)
- [Variables de entorno](#variables-de-entorno)
- [Ejecución del proyecto](#ejecución-del-proyecto)
- [Rutas de la aplicación](#rutas-de-la-aplicación)
- [Estructura de la base de datos](#estructura-de-la-base-de-datos)
- [Arquitectura MVC](#arquitectura-mvc)
- [Seguridad y validaciones](#seguridad-y-validaciones)
- [Pruebas automatizadas](#pruebas-automatizadas)
- [Comandos útiles de uv](#comandos-útiles-de-uv)
- [Solución de problemas](#solución-de-problemas)
- [Autor](#autor)

---

## Descripción del proyecto

Sistema de Gestión de Productos es una aplicación web diseñada para administrar un inventario básico de productos.

Su desarrollo tiene como propósito aplicar conceptos fundamentales y prácticos del desarrollo web con Python, especialmente:

- Creación de aplicaciones web con Flask.
- Organización de proyectos mediante arquitectura MVC.
- Administración de rutas con Blueprint.
- Conexión a MySQL mediante PyMySQL.
- Construcción de consultas SQL parametrizadas.
- Desarrollo de interfaces con Jinja2 y Bootstrap.
- Validación de datos desde el servidor.
- Protección de formularios mediante CSRF.
- Administración de dependencias y entornos con uv.

El proyecto utiliza SQL puro, sin recurrir a un ORM como SQLAlchemy.

## Características principales

### Gestión de productos (CRUD)

- **Crear:** registrar nuevos productos.
- **Consultar:** visualizar el listado de productos.
- **Actualizar:** modificar la información de un producto.
- **Eliminar:** eliminar productos del inventario.

### Validación de información

- Nombre obligatorio.
- Longitud máxima del nombre.
- Validación del precio.
- Restricción de precios negativos.
- Validación de cantidades enteras.
- Restricción de existencias negativas.
- Conservación de los datos ingresados cuando existen errores de validación.

### Interfaz de usuario

- Diseño adaptable mediante Bootstrap.
- Plantillas con herencia de Jinja2.
- Estilos personalizados con CSS.
- Interacciones mediante JavaScript.
- Mensajes de confirmación y notificaciones.

### Seguridad

- Consultas SQL parametrizadas.
- Protección CSRF en formularios.
- Variables de entorno mediante `.env`.
- Uso de transacciones SQL.
- Manejo de excepciones.

---

## Tecnologías utilizadas

| Tecnología | Propósito |
|---|---|
| Python | Lenguaje de programación |
| Flask | Framework web |
| Flask Blueprint | Organización de rutas |
| Jinja2 | Motor de plantillas |
| MySQL | Sistema gestor de bases de datos |
| PyMySQL | Conexión entre Python y MySQL |
| SQL | Consultas y manipulación de datos |
| Bootstrap | Diseño de interfaces |
| HTML5 | Estructura de las páginas |
| CSS3 | Estilos visuales |
| JavaScript | Interacciones del cliente |
| Flask-WTF | Protección CSRF |
| python-dotenv | Administración de variables de entorno |
| uv | Gestión del entorno y dependencias |
| pytest | Pruebas automatizadas |

---

## Arquitectura del proyecto

El proyecto está organizado mediante una arquitectura MVC, separando las responsabilidades de la aplicación.

```text
sistema_productos/
│
├── app/
│   │
│   ├── __init__.py
│   ├── config.py
│   ├── database.py
│   ├── validators.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   └── producto_model.py
│   │
│   ├── controllers/
│   │   ├── __init__.py
│   │   └── producto_controller.py
│   │
│   ├── templates/
│   │   ├── base.html
│   │   │
│   │   └── productos/
│   │       ├── index.html
│   │       ├── crear.html
│   │       └── editar.html
│   │
│   └── static/
│       ├── css/
│       │   └── styles.css
│       │
│       └── js/
│           └── scripts.js
│
├── tests/
│   └── test_validaciones.py
│
├── .env
├── .env.example
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
├── README.md
└── run.py
```

### Responsabilidad de cada directorio

| Archivo o carpeta | Responsabilidad |
|---|---|
| `app/__init__.py` | Inicialización de Flask y registro de Blueprint |
| `app/config.py` | Configuración de la aplicación |
| `app/database.py` | Conexión a MySQL |
| `app/validators.py` | Validación de los datos |
| `app/models/` | Consultas SQL y acceso a datos |
| `app/controllers/` | Rutas y lógica de control |
| `app/templates/` | Plantillas HTML con Jinja2 |
| `app/static/` | Archivos CSS y JavaScript |
| `tests/` | Pruebas automatizadas |
| `.env` | Variables de entorno privadas |
| `.env.example` | Plantilla de configuración |
| `pyproject.toml` | Configuración y dependencias del proyecto |
| `uv.lock` | Versiones bloqueadas de las dependencias |
| `run.py` | Punto de entrada de la aplicación |

---

## Requisitos previos

Antes de instalar el proyecto, asegúrate de contar con:

1. Python 3.13 o compatible con las dependencias del proyecto.
2. uv instalado.
3. MySQL o MariaDB.
4. Laragon o XAMPP para administrar el servidor MySQL.
5. Visual Studio Code u otro editor de código.
6. Git, si deseas clonar el repositorio.

### Instalar uv

Documentación oficial:

https://docs.astral.sh/uv/

En Windows PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Comprobar la instalación:

```powershell
uv --version
```

---

## Instalación y configuración

### 1. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
```

Ingresar al directorio:

```bash
cd sistema_productos
```

### 2. Sincronizar las dependencias

```bash
uv sync
```

Este comando crea o actualiza el entorno virtual y sincroniza las dependencias definidas en `pyproject.toml` y `uv.lock`.

### 3. Activar el entorno virtual (opcional)

En Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

No es obligatorio activar el entorno cuando se utilizan comandos como:

```bash
uv run python run.py
```

### 4. Configurar las variables de entorno

Copia `.env.example` y crea un archivo llamado `.env`.

En Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Edita el archivo `.env` con los datos de tu instalación de MySQL.

---

## Configuración de la base de datos

### 1. Crear la base de datos

Ingresa a phpMyAdmin o a tu cliente MySQL y ejecuta:

```sql
CREATE DATABASE db_productos
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

### 2. Seleccionar la base de datos

```sql
USE db_productos;
```

### 3. Crear la tabla productos

```sql
CREATE TABLE productos (

    id INT AUTO_INCREMENT PRIMARY KEY,

    nombre VARCHAR(100) NOT NULL,

    descripcion TEXT NULL,

    precio DECIMAL(10,2) NOT NULL DEFAULT 0.00,

    stock INT NOT NULL DEFAULT 0,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP

);
```

### 4. Insertar registros de prueba

```sql
INSERT INTO productos
(nombre, descripcion, precio, stock)
VALUES
('Laptop Lenovo', 'Portátil para trabajo y estudio', 2500000.00, 10),
('Mouse Logitech', 'Mouse inalámbrico USB', 85000.00, 25),
('Teclado mecánico', 'Teclado mecánico RGB', 180000.00, 15),
('Monitor Samsung', 'Monitor LED de 24 pulgadas', 650000.00, 8),
('Memoria USB', 'Memoria USB de 64 GB', 35000.00, 50);
```

### 5. Consultar los registros

```sql
SELECT * FROM productos;
```

---

## Variables de entorno

El archivo `.env` debe ubicarse en la raíz del proyecto.

Ejemplo:

```dotenv
SECRET_KEY=TU_CLAVE_SECRETA

DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=db_productos

FLASK_DEBUG=True
```

### Descripción de las variables

| Variable | Descripción |
|---|---|
| `SECRET_KEY` | Clave secreta de Flask |
| `DB_HOST` | Servidor de MySQL |
| `DB_PORT` | Puerto de conexión |
| `DB_USER` | Usuario de MySQL |
| `DB_PASSWORD` | Contraseña de MySQL |
| `DB_NAME` | Nombre de la base de datos |
| `FLASK_DEBUG` | Activa o desactiva el modo de depuración |

**Importante:** el archivo `.env` contiene información privada. No debe publicarse en repositorios públicos.

Para generar una clave secreta:

```bash
uv run python -c "import secrets; print(secrets.token_hex(32))"
```

---

## Ejecución del proyecto

### 1. Iniciar MySQL

Abre Laragon o XAMPP e inicia el servicio MySQL.

Comprueba que el puerto configurado coincida con el de `.env`.

### 2. Ejecutar Flask

Desde la raíz del proyecto:

```bash
uv run python run.py
```

### 3. Abrir la aplicación

Accede desde el navegador:

```text
http://127.0.0.1:5000/productos/
```

La aplicación estará disponible mientras el servidor Flask permanezca ejecutándose.

Para detenerlo, utiliza:

```text
CTRL + C
```

---

## Rutas de la aplicación

Las rutas principales están organizadas mediante Flask Blueprint.

| Método HTTP | Ruta | Funcionalidad |
|---|---|---|
| GET | `/productos/` | Listar productos |
| GET, POST | `/productos/crear` | Crear producto |
| GET, POST | `/productos/editar/<id>` | Editar producto |
| POST | `/productos/eliminar/<id>` | Eliminar producto |

La eliminación utiliza POST para evitar que una simple navegación mediante GET modifique información.

---

## Estructura de la base de datos

### Tabla: productos

| Campo | Tipo de dato | Descripción |
|---|---|---|
| `id` | INT | Identificador del producto |
| `nombre` | VARCHAR(100) | Nombre del producto |
| `descripcion` | TEXT | Descripción |
| `precio` | DECIMAL(10,2) | Precio del producto |
| `stock` | INT | Cantidad disponible |
| `created_at` | TIMESTAMP | Fecha de registro |

### Modelo relacional

La aplicación utiliza inicialmente una sola tabla, por lo que no requiere relaciones entre entidades.

---

## Arquitectura MVC

El proyecto utiliza el patrón Modelo-Vista-Controlador.

### Modelo (Model)

Se encarga de interactuar con MySQL y ejecutar las consultas SQL.

Archivo principal:

```text
app/models/producto_model.py
```

### Vista (View)

Se encarga de presentar la información al usuario mediante HTML y Jinja2.

Archivos principales:

```text
app/templates/base.html
app/templates/productos/index.html
app/templates/productos/crear.html
app/templates/productos/editar.html
```

### Controlador (Controller)

Recibe las solicitudes del navegador, valida los datos y coordina las operaciones del modelo.

Archivo principal:

```text
app/controllers/producto_controller.py
```

### Flujo de funcionamiento

```text
NAVEGADOR
    |
    v
FLASK BLUEPRINT
    |
    v
CONTROLADOR
    |
    v
VALIDACIONES
    |
    v
MODELO
    |
    v
PYMYSQL
    |
    v
MYSQL
    |
    v
JINJA2
    |
    v
RESPUESTA HTML
```

---

## Seguridad y validaciones

El proyecto implementa medidas básicas de seguridad:

- **SQL parametrizado:** evita construir consultas mediante concatenación de entradas del usuario.
- **CSRF:** protege los formularios mediante Flask-WTF.
- **Variables de entorno:** separa credenciales y configuración del código fuente.
- **Validaciones en el servidor:** verifica los datos antes de almacenarlos.
- **Transacciones:** utiliza `commit()` y `rollback()` para controlar las operaciones de escritura.
- **Manejo de excepciones:** evita mostrar detalles internos de errores de base de datos al usuario.

Para producción es necesario configurar un servidor WSGI, HTTPS, credenciales seguras y un sistema adecuado de gestión de secretos.

---

## Pruebas automatizadas

El proyecto utiliza pytest para verificar el funcionamiento de las validaciones.

### Instalar pytest

```bash
uv add --dev pytest
```

### Ejecutar las pruebas

```bash
uv run pytest -v
```

Las pruebas contemplan:

- Registro válido de productos.
- Validación de nombre obligatorio.
- Rechazo de precios negativos.
- Rechazo de stock negativo.
- Rechazo de cantidades decimales.

---

## Comandos útiles de uv

| Comando | Función |
|---|---|
| `uv init` | Inicializar un proyecto |
| `uv sync` | Sincronizar dependencias |
| `uv add flask` | Agregar Flask |
| `uv add pymysql` | Agregar PyMySQL |
| `uv add python-dotenv` | Agregar python-dotenv |
| `uv add flask-wtf` | Agregar Flask-WTF |
| `uv add --dev pytest` | Agregar pytest como dependencia de desarrollo |
| `uv run python run.py` | Ejecutar la aplicación |
| `uv run pytest -v` | Ejecutar pruebas |
| `uv tree` | Visualizar dependencias |
| `uv lock` | Actualizar el archivo de bloqueo |
| `uv lock --check` | Comprobar el archivo de bloqueo |

---

## Solución de problemas

### Error: `KeyError: 'DB_HOST'`

La configuración de Flask no contiene la variable `DB_HOST`.

Verifica que `app/config.py`, `.env` y `app/database.py` utilicen los mismos nombres de configuración.

### Error: `Access denied for user`

Las credenciales de MySQL son incorrectas.

Revisa `DB_USER` y `DB_PASSWORD` en `.env`.

### Error: `Unknown database`

La base de datos no existe o el nombre configurado no coincide.

Comprueba que hayas creado `db_productos`.

### Error: `Connection refused`

MySQL no está iniciado o el puerto configurado es incorrecto.

Inicia MySQL desde Laragon o XAMPP y revisa `DB_PORT`.

### Error: `TemplateNotFound`

Flask no encuentra una plantilla.

Comprueba la ubicación de los archivos dentro de `app/templates/`.

### Error: `CSRF token missing`

El formulario POST no contiene el token CSRF.

Agrega dentro del formulario:

```html
<input
    type="hidden"
    name="csrf_token"
    value="{{ csrf_token() }}"
>
```

---

## Autor

**César Augusto García Suárez**

Ingeniero de Sistemas  
Especialista en Informática y Multimedia en Educación.

- GitHub: https://github.com/zagaz1979
- LinkedIn: https://www.linkedin.com/in/cesar-augusto-garcia-suarez-83401a117/

---

## Licencia

Este proyecto tiene fines educativos y de aprendizaje del desarrollo de aplicaciones web con Python, Flask y MySQL.

Puedes adaptar y ampliar su funcionalidad de acuerdo con tus necesidades.
#   S i s t e m a _ p r o d u c t o  
 #   S i s t e m a _ p r o d u c t o  
 