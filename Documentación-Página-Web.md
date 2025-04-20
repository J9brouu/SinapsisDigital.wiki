# Informe del Proyecto: Sinapsis Digital

## Mockup de Página Web

![Mockup Pagina](https://github.com/user-attachments/assets/21265bbb-bf21-419a-ac7b-a05a215b6a60)


## Descripción General
El proyecto **Sinapsis Digital** es un sitio web diseñado para ofrecer servicios tecnológicos y soluciones digitales. Incluye varias páginas HTML, estilos CSS personalizados, scripts JavaScript y funcionalidades PHP para manejar formularios y conexiones a bases de datos.

---

## Estructura del Proyecto
El proyecto está organizado en diferentes carpetas y archivos que cumplen funciones específicas. A continuación, se detalla la estructura y el propósito de cada componente:

### 1. **Páginas HTML**

#### `index.html`
- **Propósito**: Página principal del sitio web.
- **Características**:
  - Contiene una introducción a Sinapsis Digital.
  - Incluye una sección de bienvenida con un botón de "Más Información".
  - Presenta tarjetas con enlaces a las páginas de "Nuestros Servicios", "Contáctenos" y "Nosotros".
  - Incluye un pie de página con derechos reservados.
- **Dependencias**:
  - Bootstrap para diseño responsivo.
  - AOS (Animate On Scroll) para animaciones al desplazarse.
  - Estilos personalizados desde `styles.css`.

#### `Paginas/nuestrosservicios.html`
- **Propósito**: Página que detalla los servicios ofrecidos por Sinapsis Digital.
- **Características**:
  - Lista de servicios con descripciones detalladas.
  - Diseño responsivo y animaciones con AOS.

#### `Paginas/nosotros.html`
- **Propósito**: Página que describe la misión, visión y valores de la empresa.
- **Características**:
  - Información sobre el equipo y la filosofía de trabajo.
  - Animaciones y diseño responsivo.

#### `Paginas/contactenos.html`
- **Propósito**: Página de contacto para que los usuarios puedan enviar consultas.
- **Características**:
  - Formulario con campos para nombre, correo, servicio y mensaje.
  - Validación de campos y envío de datos a través de `formulario.php`.
  - Uso de SweetAlert para notificaciones de éxito.
  - Dinamismo en el campo "Servicios", que se llena con datos obtenidos de una API.

---

### 2. **Archivos PHP**

#### `Paginas/formulario.php`
- **Propósito**: Procesar los datos enviados desde el formulario de contacto.
- **Características**:
  - Conexión a la base de datos MySQL.
  - Inserción de datos en la tabla `formulario` de la base de datos `eva1`.
  - Validación de campos para evitar datos vacíos.
  - Redirección a `contactenos.html` con un parámetro `status=success` en caso de éxito.
  - Mensajes de depuración para verificar la conexión al servidor y la base de datos.

---

### 3. **Archivos CSS**

#### `css/styles.css`
- **Propósito**: Estilizar el sitio web con un diseño moderno y profesional.
- **Características**:
  - Personalización de colores, fuentes y espaciados.
  - Estilos para botones, formularios y tarjetas.
  - Compatibilidad con Bootstrap para diseño responsivo.

---

### 4. **Archivos JavaScript**

#### `js/funciones.js`
- **Propósito**: Manejar la lógica personalizada del sitio web.
- **Características**:
  - Función para alternar entre modo oscuro y claro.
  - Animaciones y efectos interactivos.

#### Scripts incluidos en las páginas
- **SweetAlert2**: Para mostrar notificaciones de éxito al enviar el formulario.
- **AOS**: Para animaciones al desplazarse por la página.
- **Fetch API**: Para obtener servicios dinámicamente.

---

### 5. **Base de Datos**

#### Base de Datos: `eva1`
- **Tabla: `formulario`**
  - **Estructura**:
    ```sql
    CREATE TABLE formulario (
        id INT AUTO_INCREMENT PRIMARY KEY,
        nombre VARCHAR(255) NOT NULL,
        correo VARCHAR(255) NOT NULL,
        servicio VARCHAR(255) NOT NULL,
        mensaje TEXT NOT NULL,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    );
    ```
  - **Propósito**: Almacenar los datos enviados desde el formulario de contacto.

---

## Flujo de Trabajo

1. **Inicio**:
   - El usuario accede a `index.html` y navega por las diferentes secciones del sitio.
2. **Formulario de Contacto**:
   - El usuario completa el formulario en `contactenos.html`.
   - Los datos se envían a `formulario.php` para ser procesados.
3. **Procesamiento en PHP**:
   - `formulario.php` valida los datos y los guarda en la base de datos.
   - Si el proceso es exitoso, el usuario es redirigido a `contactenos.html` con un mensaje de éxito.
4. **Notificación**:
   - SweetAlert muestra un mensaje de confirmación al usuario.

---

## Tecnologías Utilizadas

- **Frontend**:
  - HTML5, CSS3, JavaScript.
  - Bootstrap 5 para diseño responsivo.
  - AOS para animaciones.
  - SweetAlert2 para notificaciones.
- **Backend**:
  - PHP para procesamiento de formularios.
  - MySQL para almacenamiento de datos.
- **APIs**:
  - Fetch API para obtener servicios dinámicamente.

---

## Mejoras Futuras

1. **Validación del lado del cliente**:
   - Agregar validaciones en JavaScript para mejorar la experiencia del usuario.
2. **Seguridad**:
   - Implementar medidas como la sanitización de entradas y el uso de consultas preparadas para evitar inyecciones SQL.
3. **Optimización de rendimiento**:
   - Minificar los archivos CSS y JavaScript.
   - Implementar almacenamiento en caché para recursos estáticos.
4. **Internacionalización**:
   - Agregar soporte para múltiples idiomas.

---

## Conclusión

El proyecto **Sinapsis Digital** es un sitio web funcional y bien estructurado que combina diseño moderno con funcionalidades dinámicas. Está preparado para ofrecer una experiencia de usuario atractiva y eficiente, con un enfoque en la transformación digital y la innovación tecnológica.
