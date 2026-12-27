# Biblioteca Universitaria – Préstamo a Domicilio

## Descripción del proyecto

Este proyecto consiste en el desarrollo de una aplicación web para la gestión y consulta del servicio de préstamo a domicilio de la Biblioteca Universitaria.

El objetivo principal es facilitar a los estudiantes la consulta de los libros disponibles en la Colección General, conocer la cantidad de ejemplares existentes, revisar los préstamos activos y solicitar libros de manera sencilla mediante una interfaz web.

La aplicación permite visualizar información sobre el funcionamiento del servicio, consultar el catálogo de libros, revisar los préstamos registrados y completar un formulario de solicitud de préstamo.

El proyecto fue desarrollado utilizando tecnologías web nativas, aplicando conceptos de diseño adaptable, accesibilidad, manipulación del DOM y consumo de datos JSON mediante peticiones HTTP.

## Funcionalidades principales

- **Página principal:** presenta información general sobre el servicio de préstamo a domicilio y sus reglas.
- **Catálogo de libros:** muestra los títulos disponibles, sus autores, años de publicación y cantidad de ejemplares.
- **Mis préstamos:** permite consultar los préstamos activos y sus respectivas fechas de devolución.
- **Renovación de préstamos:** permite renovar un préstamo hasta un máximo de tres veces, siempre que el usuario no tenga multas ni adeudos. Cada renovación agrega siete días a la fecha de devolución.
- **Solicitud de préstamo:** contiene un formulario para introducir los datos del usuario y seleccionar el libro que desea solicitar.
- **Menú de navegación:** se carga dinámicamente desde un único archivo HTML.
- **Diseño adaptable:** permite visualizar el sitio desde dispositivos móviles, tabletas y computadoras.
- **Modo oscuro:** adapta la apariencia del sitio según las preferencias del sistema.

## Tecnologías utilizadas

- **HTML5:** estructura y organización del contenido de las páginas.
- **CSS3:** diseño visual, distribución de elementos, modo oscuro y adaptabilidad.
- **JavaScript:** funcionalidades interactivas, validaciones, manipulación del DOM y eventos.
- **JSON:** almacenamiento de los datos del catálogo y de los préstamos de ejemplo.
- **Fetch API:** comunicación HTTP para obtener los archivos JSON y cargar el menú.
- **Git:** control de versiones.
- **GitHub:** almacenamiento y colaboración en el código fuente.
- **GitHub Pages:** publicación de la aplicación web.

## Estructura del proyecto

```text
docs/
│
├── index.html
├── catalogo.html
├── prestamo.html
├── menu.html
├── README.md
│
├── data/
│   ├── catalogo.json
│   └── cuenta.json
│
└── assets/
    ├── css/
    │   ├── base.css
    │   ├── tablas.css
    │   ├── formularios.css
    │   └── lab04.css
    │
    ├── js/
    │   ├── menu.js
    │   ├── catalogo.js
    │   └── prestamos.js
    │
    ├── fonts/
    └── img/
        └── logo-biblioteca.svg
```

## 💻 Instrucciones para descargar y ejecutar el proyecto

Para ejecutar correctamente la aplicación, es necesario utilizar un servidor local, ya que el proyecto utiliza `fetch()` para cargar los archivos JSON y el menú de navegación.

### 1. Descargar el proyecto

Puedes obtener el código fuente de dos maneras:

- Descargar el repositorio desde GitHub utilizando la opción **Code → Download ZIP**.
- Clonar el repositorio utilizando Git:

```bash
git clone URL_DEL_REPOSITORIO
```

### 2. Abrir el proyecto

1. Descomprimir el archivo descargado, si corresponde.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Ingresar a la carpeta `docs/`.
4. Verificar que se encuentren los archivos HTML, las carpetas `assets/` y `data/`.

### 3. Ejecutar con Live Server

1. Abrir Visual Studio Code.
2. Instalar la extensión **Live Server**, si todavía no está instalada.
3. Abrir la carpeta `docs/`.
4. Buscar el archivo `index.html`.
5. Hacer clic derecho sobre el archivo.
6. Seleccionar **Open with Live Server**.

El navegador abrirá automáticamente la aplicación web mediante un servidor local.

### 4. Acceder a las páginas

Una vez iniciado el servidor, se puede navegar por las diferentes secciones utilizando el menú principal:

- `index.html`: página principal e información del servicio.
- `catalogo.html`: catálogo de libros y consulta de préstamos.
- `prestamo.html`: formulario de solicitud de préstamo.

## Consideraciones importantes

- Se recomienda utilizar Live Server o cualquier servidor HTTP local para ejecutar el proyecto.
- No se debe abrir el archivo `index.html` directamente mediante doble clic (`file://`), porque las peticiones `fetch()` no podrán cargar correctamente los archivos JSON.
- Los datos del catálogo y de los préstamos se encuentran en archivos JSON dentro de la carpeta `data/`.
- Las renovaciones son demostrativas y se realizan en el navegador. Los cambios no se guardan permanentemente en un servidor.
- El formulario valida los datos introducidos, pero no registra solicitudes en una base de datos ni las procesa mediante un servidor.

## Equipo de desarrollo

**Universidad Tecnológica de Panamá**  
Centro Regional de Veraguas  
Facultad de Ingeniería de Sistemas Computacionales

**Asignatura:** Desarrollo de Software V (8400)  
**Grupo:** 4GS122  
**Equipo:** 04  
**Profesor:** José Peralta B.

### Integrantes

- Moisés Torres – 4GS122-18
- Jorge Robles – 4GS122-15
- David Carrión – 4GS122-08

## Objetivo del proyecto

Desarrollar una aplicación web funcional que facilite el acceso a la información del servicio de préstamo a domicilio de la Biblioteca Universitaria, aplicando los conocimientos adquiridos sobre HTML5, CSS3, JavaScript, manejo de datos JSON y trabajo colaborativo mediante Git y GitHub.

---

**Desarrollado como proyecto académico para la asignatura Desarrollo de Software V.**