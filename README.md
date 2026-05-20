# Sistema de Control de Asistencia Estudiantil - Liceo Bolivariano "Prof. Fernando Ramírez"

Este es un sistema web integral diseñado para automatizar los procesos de registro, control y seguimiento de la asistencia estudiantil en el Liceo Bolivariano "Prof. Fernando Ramírez". El sistema reemplaza los métodos manuales tradicionales, mejorando la precisión y eficiencia administrativa.

## 🚀 Características Principales

- **Gestión Académica Completa:** Administración de años académicos, grados, secciones y materias.
- **Control de Asistencia Detallado:** Registro de asistencia diaria con posibilidad de justificar inasistencias.
- **Gestión de Personal y Estudiantes:** Módulos para administrar datos de profesores, coordinadores y alumnos.
- **Seguimiento de Inasistencias:** Sistema de alertas y gestión de visitas domiciliarias para estudiantes con inasistencias recurrentes.
- **Generación de Reportes:** Creación de reportes detallados en formato PDF utilizando la biblioteca TCPDF.
- **Seguridad y Roles:** Control de acceso basado en roles (Administrador, Coordinador, Profesor) con gestión de sesiones segura.
- **Ubicación Geográfica:** Gestión de municipios, parroquias y sectores para una mejor localización de los estudiantes.

## 🛠️ Tecnologías Utilizadas

- **Backend:** PHP 7.4+
- **Base de Datos:** MySQL 8.0
- **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5
- **Bibliotecas:**
  - **TCPDF:** Para la generación de reportes en PDF.
  - **DataTables:** Para la visualización e interacción con tablas de datos.
  - **SweetAlert2:** Para notificaciones y alertas interactivas.
  - **Pikaday:** Selector de fechas moderno.
  - **jQuery:** Soporte para diversas funcionalidades interactivas.

## 📋 Requisitos del Sistema

- **Servidor Web:** Apache (se recomienda XAMPP o WAMP).
- **PHP:** Versión 7.4 o superior.
- **MySQL:** Versión 8.0 o superior.
- **Navegador:** Chrome, Firefox o Edge actualizados.

## 🔧 Instalación y Configuración

Siga estos pasos para configurar el sistema en su entorno local:

1.  **Preparación del Entorno:**
    - Instale un servidor local (XAMPP/WAMP) y asegúrese de que Apache y MySQL estén en ejecución.

2.  **Despliegue de Archivos:**
    - Clone o descargue este repositorio dentro de la carpeta `htdocs` (XAMPP) o `www` (WAMP).
    - Asegúrese de que la carpeta se llame `liceo` para mantener la compatibilidad con las rutas del sistema.

3.  **Configuración de la Base de Datos:**
    - Acceda a `phpMyAdmin` (http://localhost/phpmyadmin).
    - Cree una base de datos llamada `liceoo`.
    - Importe el archivo `bd.sql` ubicado en la raíz del proyecto para cargar la estructura y los datos iniciales.

4.  **Conexión a la Base de Datos:**
    - Abra el archivo `includes/conn.php`.
    - Verifique y ajuste las credenciales según su configuración local:
      ```php
      $conn = mysqli_connect("localhost", "root", "", "liceoo");
      ```

5.  **Acceso al Sistema:**
    - Abra su navegador y navegue a `http://localhost/liceo/`.

## 👥 Roles de Usuario y Acceso

El sistema cuenta con los siguientes roles predefinidos:

- **Administrador:** Acceso total a todos los módulos, incluyendo gestión de usuarios y configuración del sistema.
- **Coordinador:** Gestión de estudiantes, profesores, asignaciones y registro de asistencias/visitas.
- **Profesor:** Seguimiento de secciones asignadas, visitas y acceso a reportes específicos.

**Credenciales por defecto:**
- **Usuario:** `administrador`
- **Contraseña:** `Hola1234!`

## 📁 Estructura del Proyecto

```
.
├── controladores/      # Lógica de la aplicación (Controladores)
├── modelos/            # Interacción con la base de datos (Modelos)
├── vistas/             # Interfaz de usuario (Vistas)
├── includes/           # Componentes reutilizables (Navbar, Sidebar, Conexión)
├── js/                 # Scripts de JavaScript y librerías frontend
├── css/                # Hojas de estilo personalizadas
├── imgs/               # Recursos de imagen del sistema
├── icons/              # Iconografía del sistema
├── screenshots/        # Capturas de pantalla del manual del sistema
├── TCPDF/              # Biblioteca externa para generación de PDF
├── bd.sql              # Script de creación de la base de datos
├── index.php           # Punto de entrada / Inicio de sesión
└── main.php            # Dashboard principal
```
