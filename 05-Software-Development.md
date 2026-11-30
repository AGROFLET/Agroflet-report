# Capítulo V: Product Implementation, Validation & Deployment

## 5.1. Software Configuration Management

La Gestión de Configuración de Software (SCM) es la disciplina que permite identificar, controlar, versionar y auditar los distintos componentes de un sistema durante todo su ciclo de vida. Su aplicación asegura la trazabilidad de los cambios realizados sobre el código fuente, la documentación y los artefactos de diseño, reduciendo la probabilidad de errores de integración y facilitando el trabajo colaborativo del equipo.

En el caso de **AgroFlet**, la solución está compuesta por una Landing Page informativa, una Frontend Web Application y un RESTful API de elaboración interna. Durante el **Sprint 1** se priorizó la implementación, validación y despliegue de la primera versión de la **Landing Page**, desarrollada con HTML5, CSS3 y JavaScript (ES6+), manteniendo un comportamiento 100 % responsive y sin dependencias de frameworks externos.

### 5.1.1. Software Development Environment Configuration

A continuación se listan los productos de software utilizados por el equipo, organizados por tipo de actividad del ciclo de vida. Para cada herramienta se indica su propósito dentro de AgroFlet y la ruta de referencia o descarga.

**1. Project Management**

*Descripción:*

La gestión del proyecto permite organizar las actividades necesarias para alcanzar los objetivos del Sprint, asignar responsables, dar seguimiento al avance y mantener la comunicación entre los integrantes del equipo.


**Google Meet:**

Google Meet es la herramienta de videoconferencia empleada para las ceremonias formales de Scrum: Sprint Planning, Daily Meetings y Sprint Review. Permite la coordinación sincrónica del equipo y el registro audiovisual de las sesiones de revisión.

https://meet.google.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_GoogleMeet.png" alt="Google Meet" title="Google Meet" width="250">
</p>

**WhatsApp:**

Se emplean como canales de comunicación asincrónica para coordinar avances diarios, resolver bloqueos puntuales y notificar la apertura de Pull Requests pendientes de revisión.

https://whatsapp.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_whatsapp.png" alt="whatsapp" title="Whatsapp" width="250">
</p>

**2. Requirements Management**

**UXPressia:**

UXPressia se utiliza para la elaboración de los User Personas, Empathy Maps, Journey Maps e Impact Maps presentados en los capítulos anteriores, facilitando la identificación de necesidades de los segmentos objetivo (despachadores, transportistas y compradores mayoristas).

https://uxpressia.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_UXPressia.png" alt="UXPressia" title="UXPressia" width="250">
</p>

**Miro:**

Miro es la pizarra colaborativa utilizada para el Lean UX Canvas, el EventStorming y el diagrama de Arquitectura de la Información del Landing Page.

https://miro.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_Miro.png" alt="Miro" title="Miro" width="250">
</p>

**3. Product UX/UI Design**

**Figma:**

Figma es la herramienta de diseño colaborativo en la nube empleada para elaborar los wireframes, mockups y prototipos de la Landing Page y de la Web Application, así como para documentar el Design System de AgroFlet (paleta de marca y tipografía Inter). Los diseños allí definidos son la referencia directa de la implementación en HTML5 y CSS3.

https://www.figma.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_Figma.png" alt="Figma" title="Figma" width="250">
</p>

**Lucidchart:**

Lucidchart se utiliza para la elaboración de Wireflows, User Flows, diagramas UML y el Database Design de la solución.

https://www.lucidchart.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_Lucidchart.png" alt="Lucidchart" title="Lucidchart" width="250">
</p>

**Structurizr:**

Structurizr se utiliza para la elaboración de los diagramas de arquitectura de software bajo el modelo C4 (Context, Container y Component Level Diagrams) presentados en el Capítulo IV.

https://structurizr.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_Structurizr.png" alt="Structurizr" title="Structurizr" width="250">
</p>

**4. Software Development**

**Visual Studio Code:**

Visual Studio Code es el editor principal del equipo. Se utiliza para desarrollar los archivos `index.html`, `styles.css`, `app.js` y los diccionarios de internacionalización del proyecto. La configuración de formato se estandariza mediante el archivo `.editorconfig` incluido en la raíz del repositorio.

https://code.visualstudio.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_VSCode.jpg" alt="Visual Studio Code" title="Visual Studio Code" width="250">
</p>

**HTML5 / CSS3 / JavaScript (ES6+):**

Constituyen las tecnologías base de la Landing Page desplegada en el Sprint 1. HTML5 aporta la estructura semántica y accesible; CSS3 implementa el sistema de diseño mediante Custom Properties, CSS Grid y Flexbox bajo un enfoque Mobile-First; y JavaScript aporta la interactividad del lado del cliente sin dependencias externas.

<p align="center">
  <img src="assets/images/Cap5_Logo_HTML_CSS_JS.png" alt="HTML5 CSS3 JavaScript" title="HTML5 / CSS3 / JavaScript" width="250">
</p>

**Vue.js:**

Vue.js es el framework de JavaScript seleccionado para el desarrollo de la Frontend Web Application (dashboard de monitoreo). Su implementación está planificada para los siguientes Sprints.

https://vuejs.org/

<p align="center">
  <img src="assets/images/Cap5_Logo_VueJS.png" alt="Vue.js" title="Vue.js" width="250">
</p>

**PrimeVue:**

PrimeVue es la biblioteca de componentes de interfaz para Vue.js con la que se implementarán las Data Tables, formularios y componentes de navegación del dashboard, de acuerdo con el diseño definido en el Capítulo IV.

https://primevue.org/

<p align="center">
  <img src="assets/images/Cap5_Logo_PrimeVue.png" alt="PrimeVue" title="PrimeVue" width="250">
</p>

**ASP.NET Core:**

ASP.NET Core es el framework utilizado para el desarrollo del RESTful API de AgroFlet, responsable de la lógica de negocio de los bounded contexts *Fleet Management*, *Shipment Tracking* e *Identity and Access Management*.

https://dotnet.microsoft.com/apps/aspnet

<p align="center">
  <img src="assets/images/Cap5_Logo_AspNetCore.png" alt="ASP.NET Core" title="ASP.NET Core" width="250">
</p>

**C#:**

C# es el lenguaje de programación empleado en la implementación de los Web Services mediante ASP.NET Core y Entity Framework Core.

https://dotnet.microsoft.com/languages/csharp

<p align="center">
  <img src="assets/images/Cap5_Logo_CSharp.png" alt="C#" title="C#" width="250">
</p>

**Entity Framework Core:**

Entity Framework Core es el ORM utilizado para la persistencia de usuarios, unidades de transporte, operaciones e incidencias desde el RESTful API hacia la base de datos relacional.

https://learn.microsoft.com/ef/core/

<p align="center">
  <img src="assets/images/Cap5_Logo_EFCore.png" alt="Entity Framework Core" title="Entity Framework Core" width="250">
</p>

**MySQL Server:**

MySQL es el sistema de gestión de base de datos relacional (RDBMS) definido en el Container Level Diagram del modelo C4 para almacenar la información operativa de la plataforma.

https://www.mysql.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_MySQL.jpg" alt="MySQL Server" title="MySQL Server" width="250">
</p>

**Git:**

Git es el sistema de control de versiones distribuido utilizado localmente por cada integrante para registrar cambios, crear ramas y sincronizar el código fuente con el repositorio remoto.

https://git-scm.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_Git.png" alt="Git" title="Git" width="250">
</p>

**GitHub:**

GitHub es la plataforma de colaboración donde se alojan los repositorios del proyecto. Sobre ella se aplican el flujo GitFlow, las revisiones mediante Pull Requests y el registro de contribuciones por integrante.

https://github.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_GitHub.jpg" alt="GitHub" title="GitHub" width="250">
</p>

**5. Software Deployment**

**GitHub Pages:**

GitHub Pages es el servicio de hosting estático utilizado para publicar la versión `v1.0.0` de la Landing Page de AgroFlet directamente desde la rama `main` del repositorio. El archivo `.nojekyll` incluido en la raíz del proyecto deshabilita el procesamiento por Jekyll y garantiza la carga correcta de los directorios de assets.

https://pages.github.com/

<p align="center">
  <img src="assets/images/Cap5_Logo_GitHubPages.jpg" alt="GitHub Pages" title="GitHub Pages" width="250">
</p>

**Proveedor de hosting en la nube para ASP.NET Core:**

Para el despliegue del RESTful API se utilizará un proveedor de hosting en la nube compatible con ASP.NET Core y MySQL. El proveedor definitivo se determinará en función de los requerimientos de disponibilidad y costo del proyecto.

<p align="center">
  <img src="assets/images/Cap5_Logo_CloudHosting.png" alt="Cloud Hosting" title="Cloud Hosting Provider" width="250">
</p>

**6. Software Documentation**

**Markdown + Visual Studio Code:**

Markdown es el formato utilizado para la elaboración del `README.md` del repositorio y de los capítulos del Project Report. Visual Studio Code permite editar y previsualizar dichos archivos antes de publicarlos en GitHub.

<p align="center">
  <img src="assets/images/Cap5_Logo_Markdown.png" alt="Markdown" title="Markdown + Visual Studio Code" width="250">
</p>

**Swagger / OpenAPI:**

Swagger se utilizará para documentar los endpoints del RESTful API mediante la especificación OpenAPI, permitiendo visualizar e interactuar con los servicios desde una interfaz web. Su uso corresponde a los Sprints en los que se implemente el backend.

https://swagger.io/

<p align="center">
  <img src="assets/images/Cap5_Logo_Swagger.jpg" alt="Swagger / OpenAPI" title="Swagger / OpenAPI" width="250">
</p>

El entorno seleccionado permite mantener coherencia entre el diseño elaborado en Figma y la implementación web desarrollada por el equipo: Visual Studio Code, Live Server y Chrome DevTools facilitan la construcción y validación local del producto; Git y GitHub aseguran la trazabilidad de los cambios; GitHub Pages permite publicar la solución; y la combinación de Gherkin y Cucumber documenta y ejecuta las pruebas de aceptación asociadas a los requerimientos funcionales.

---

### 5.1.2. Source Code Management

La administración del código fuente es un pilar del trabajo colaborativo del equipo. En este apartado se define el modelo organizativo y de control de versiones aplicado mediante GitHub y el flujo de trabajo GitFlow, junto con las convenciones de nombrado de ramas, estructura de mensajes de commit y versionado semántico de los lanzamientos.

**1. Establecimiento de repositorios en GitHub**

La solución distribuida de AgroFlet se organiza en repositorios independientes, separando las responsabilidades de cada producto:

*Landing Page:* repositorio dedicado al sitio web informativo y promocional del producto. Contiene la totalidad de los recursos estáticos (HTML5, CSS3, JavaScript, diccionarios de internacionalización e imágenes) orientados a comunicar la propuesta de valor de AgroFlet a los segmentos objetivo. En este mismo repositorio se alojarán los archivos `.feature` de las pruebas de aceptación asociadas al landing.

*Frontend Web Application:* repositorio destinado a la aplicación web del lado del cliente desarrollada con Vue.js y PrimeVue. Contiene las vistas, componentes y la lógica de consumo del RESTful API.

*Web Services:* repositorio que aloja la lógica del backend implementada con ASP.NET Core y Entity Framework Core, incluyendo las pruebas unitarias, de integración y de aceptación.

*Project Report:* repositorio destinado a la redacción y versionamiento de los capítulos del informe del proyecto en formato Markdown.

**Enlaces a los repositorios:**

* Repositorio de Landing Page: `[https://github.com/<organizacion>/agroflet-landing-page]`
* Repositorio de Frontend Web Application: Disponible en futuras entregas
* Repositorio de Web Services: Disponible en futuras entregas
* Repositorio del Project Report: `[https://github.com/<organizacion>/agroflet-project-report]`

**2. Estructura del repositorio de la Landing Page**

La organización de directorios sigue una arquitectura modular y desacoplada, separando estilos, scripts, diccionarios de idioma y recursos gráficos:

```text
agroflet-landing-page/
├── assets/
│   ├── css/
│   │   └── styles.css              # Design tokens, layouts y componentes
│   ├── i18n/
│   │   ├── es.json                 # Diccionario de traducción en español
│   │   └── en.json                 # Diccionario de traducción en inglés
│   ├── js/
│   │   └── app.js                  # Interactividad, validaciones, i18n y carrusel
│   └── images/
│       ├── logo.jpg                # Identidad visual oficial
│       └── team/                   # Fotografías de los integrantes
│           ├── adriano.jpg
│           ├── bernie.png
│           ├── cesar.jpg
│           ├── christoper.jpeg
│           └── jose.png
├── docs/
│   └── Terms-and-conditions.html   # Términos y condiciones del servicio
├── .editorconfig                   # Formato consistente entre editores
├── .gitignore                      # Exclusión de archivos temporales
├── .nojekyll                       # Compatibilidad con GitHub Pages
├── index.html                      # Landing Page principal
├── LICENSE                         # Licencia MIT
└── README.md                       # Documentación técnica del repositorio
```



**3. Workflow de control de versiones (GitFlow)**

Para gestionar la integración de nuevas características y coordinar los cambios del equipo se emplea el modelo **GitFlow**, que define ramas con propósitos estrictos y permite el desarrollo en paralelo sin afectar la estabilidad del producto publicado.

| Nombre de la rama | Descripción |
| --- | --- |
| **Main Branch** (`main`) | Rama base que refleja el estado de producción. Solo recibe código validado y aprobado para despliegue. Es la rama publicada por GitHub Pages. |
| **Develop Branch** (`develop`) | Rama de integración del equipo. Unifica el código de las funcionalidades en curso antes de preparar un lanzamiento. |
| **Feature Branches** (`feature/*`) | Ramas temporales creadas desde `develop` para desarrollar funcionalidades de forma aislada. <br> **Convención:** `feature/nombre-de-la-funcionalidad` |
| **Release Branches** (`release/*`) | Ramas de estabilización previas al pase a producción: pruebas finales, documentación y corrección de fallos menores. <br> **Convención:** `release/vX.Y.Z` |
| **Hotfix Branches** (`hotfix/*`) | Ramas de emergencia creadas desde `main` para corregir fallos críticos en producción. Se fusionan en `main` y en `develop`. <br> **Convención:** `hotfix/descripcion-del-parche` |

*Ramas utilizadas durante el Sprint 1:*

```text
feature/header-navigation
feature/hero-section
feature/plans-section
feature/testimonials-carousel
feature/solve-section
feature/team-section
feature/videos-section
feature/auth-modal
feature/i18n
feature/footer-legal
feature/responsive-layout
release/v1.0.0
```

Las funcionalidades desarrolladas en ramas `feature/*` se integran a `develop` mediante Pull Requests con al menos una revisión cruzada (Code Review). Una vez validado el Sprint, la versión se estabiliza en una rama `release/*` y posteriormente se fusiona en `main`, lo que dispara la publicación automática en GitHub Pages.

**4. Versionado Semántico (Semantic Versioning 2.0.0)**

AgroFlet adopta el estándar **Semantic Versioning 2.0.0** bajo el formato `MAJOR.MINOR.PATCH`:

* **Major:** cambios profundos que rompen la compatibilidad con versiones anteriores.
* **Minor:** incorporación de nuevas funcionalidades manteniendo la compatibilidad.
* **Patch:** correcciones de errores o mejoras que no alteran la funcionalidad general.

Ejemplos de aplicación en el proyecto:

* `v1.0.0`: primera versión desplegada de la Landing Page (Sprint 1).
* `v1.1.0`: incorporación del formulario de contacto y nuevas secciones informativas.
* `v1.0.1`: corrección de comportamiento del menú responsive en dispositivos móviles.

**5. Convenciones de mensajes de commit (Conventional Commits)**

Todos los mensajes de commit siguen la especificación **Conventional Commits**, redactados en inglés e iniciados con un prefijo que indica la naturaleza del cambio:

* `feat:` incorpora una funcionalidad nueva (ej. `feat: implement testimonials carousel`).
* `fix:` corrige un error o comportamiento anómalo (ej. `fix: correct mobile navigation behavior`).
* `docs:` modifica exclusivamente documentación (ej. `docs: update landing page README`).
* `style:` aplica ajustes de formato o estilos sin alterar la lógica (ej. `style: improve responsive card layout`).
* `refactor:` reestructura código existente sin añadir funcionalidades ni corregir errores.
* `test:` agrega o corrige pruebas (ej. `test: add gherkin scenarios for landing navigation`).
* `chore:` tareas de mantenimiento y configuración (ej. `chore: add .nojekyll for GitHub Pages`).

---

### 5.1.3. Source Code Style Guide & Coding Conventions

En esta sección se definen las normativas de codificación aplicadas al desarrollo de la solución, con el objetivo de estandarizar la escritura de HTML, CSS, JavaScript y C#, asegurando código legible, mantenible y escalable.

Como regla transversal, **toda la nomenclatura técnica (identificadores, clases, variables, funciones, métodos y comentarios) se redacta exclusivamente en inglés**. El equipo se alinea con las siguientes guías de la industria:

* HTML Style Guide and Coding Conventions (W3Schools)
* Google HTML/CSS Style Guide
* Google JavaScript Style Guide
* MDN JavaScript Guidelines
* BEM Methodology (Block, Element, Modifier)
* C# Coding Conventions (Microsoft)
* Microsoft ASP.NET Core Coding Guidelines

**Principios transversales**

* **Idioma:** todo el nombrado técnico y la documentación interna se redactan en inglés.
* **DRY (Don't Repeat Yourself):** se evita la duplicidad mediante clases reutilizables y variables CSS centralizadas.
* **KISS (Keep It Simple, Stupid):** se prioriza la simplicidad y claridad de la lógica.
* **Indentación:** consistente y estandarizada mediante el archivo `.editorconfig` (2 espacios, UTF-8, LF, eliminación de espacios finales).

---

**HTML**

Se utiliza HTML5 para definir la estructura semántica y accesible de la Landing Page.

*Convenciones de formato y estructura:*

* **Indentación:** 2 espacios por nivel; no se utilizan tabulaciones.
* **Etiquetas y atributos:** siempre en minúsculas (ej. `<section>`, `<article>`).
* **Comillas:** dobles para todos los valores de atributos (ej. `class="container"`).
* **Documento base:** declaración `<!DOCTYPE html>` en la primera línea y atributo de idioma `<html lang="es">`.
* **Semántica:** uso prioritario de `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>` sobre el uso indiscriminado de `<div>`.
* **Nomenclatura:** identificadores y clases redactados en inglés (`#hero`, `#plans`, `#testimonials`, `#what-we-solve`, `#team`, `#videos`).
* **Accesibilidad:** atributo `alt` obligatorio en imágenes informativas y `aria-label` en controles cuyo propósito no resulta evidente (ej. `aria-label="Cambiar idioma"`, `aria-label="Abrir menú"`, `aria-expanded`).
* **Internacionalización:** los nodos traducibles se marcan mediante el atributo `data-i18n`, lo que permite actualizar el contenido sin recargar la página.

Ejemplo aplicado en el proyecto:

```html
<section id="testimonials" class="testimonials section section--dark">
  <div class="container">
    <div class="section__header">
      <span class="section__tag" data-i18n="testimonials.tag">Testimonios</span>
      <h2 class="section__title" data-i18n="testimonials.title">Lo que dicen nuestros usuarios</h2>
    </div>
  </div>
</section>
```

<p align="center">
  <img src="assets/images/Cap5_Convenciones_HTML.png" alt="Convenciones HTML aplicadas en index.html" title="HTML Conventions" width="700">
</p>

---

**CSS**

Se utiliza CSS3 puro para controlar la presentación visual, bajo un enfoque modular y responsivo (Mobile-First).

*Convenciones de formato y arquitectura:*

* **Indentación:** 2 espacios por nivel.
* **Sintaxis:** espacio antes de la llave de apertura `{`, llave de cierre `}` en una línea propia y cada declaración terminada en punto y coma `;`.
* **Nomenclatura BEM:** clases escritas como bloque, elemento y modificador (`.plan-card`, `.plan-card__title`, `.plan-card--featured`; `.header`, `.header__nav`, `.header__logo`).
* **Design Tokens:** las variables globales de marca se centralizan en `:root` mediante Custom Properties.
* **Orden de propiedades:** posicionamiento, modelo de caja, tipografía, aspecto visual y animaciones.
* **Especificidad:** se evita anidar selectores más de tres niveles y se restringe el uso de `!important`.
* **Responsive:** media queries incrementales con puntos de corte en `768px` y `1024px`, más ajustes específicos en `max-width: 767px` y `480px`.
* **Accesibilidad:** se respeta la preferencia del sistema mediante `@media (prefers-reduced-motion: reduce)`.

Ejemplo aplicado en el proyecto:

```css
:root {
  /* Brand Colors */
  --green:        #27AE60;
  --navy:         #0B3B60;
  --orange:       #F39C12;
  --font-family:  'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.plan-card {}
.plan-card__title {}
.plan-card--featured {}
```

<p align="center">
  <img src="assets/images/Cap5_Convenciones_CSS.png" alt="Design tokens y nomenclatura BEM en styles.css" title="CSS Conventions" width="700">
</p>

---

**JavaScript**

Se aplica JavaScript moderno (ECMAScript ES6+) para la interactividad del lado del cliente, sin frameworks ni dependencias externas.

*Convenciones de formato y nomenclatura:*

* **Indentación:** 2 espacios.
* **Modo estricto:** el código se ejecuta dentro de `'use strict';` y se inicializa con `document.addEventListener('DOMContentLoaded', ...)`.
* **Nomenclatura:** `camelCase` para variables y funciones (`setLanguage`, `openAuthModal`, `saveUserSession`, `clearUserSession`); `PascalCase` para clases y componentes; `UPPER_SNAKE_CASE` para constantes globales.
* **Declaración de variables:** `const` por defecto, `let` únicamente para variables reasignables; se prohíbe `var`.
* **Igualdad estricta:** uso obligatorio de `===` y `!==`.
* **Manejo de eventos:** exclusivamente mediante `addEventListener`, evitando atributos de evento en el HTML.
* **Organización:** el archivo se estructura en bloques lógicos numerados y comentados (internacionalización, scroll del header, menú móvil, partículas del hero, contadores, carrusel de testimonios, modales, validaciones y sesión).
* **APIs del navegador:** uso de `IntersectionObserver` para animaciones al hacer scroll y de `localStorage` para persistir preferencias de idioma y la sesión demostrativa.

Ejemplos de funciones implementadas:

```javascript
setLanguage(lang);
openAuthModal(mode, preselectedPlan);
closeAuthModal();
saveUserSession(userData);
clearUserSession();
validateEmail(email);
getPasswordStrength(password);
```

<p align="center">
  <img src="assets/images/Cap5_Convenciones_JS.png" alt="Convenciones JavaScript aplicadas en app.js" title="JavaScript Conventions" width="700">
</p>

---

**C# (.NET Core)**

Estas convenciones se aplicarán durante la implementación del RESTful API en los siguientes Sprints, siguiendo las guías oficiales de Microsoft.

*Convenciones de formato y nomenclatura:*

* **Indentación:** 4 espacios.
* **Llaves:** estilo Allman (cada llave en su propia línea).
* **Nomenclatura:** `PascalCase` para clases, métodos y propiedades públicas (`ShipmentsController`, `GetActiveShipments`); prefijo `I` para interfaces (`IShipmentRepository`); `camelCase` para parámetros y variables locales; guion bajo inicial para campos privados (`_dbContext`).
* **Longitud de línea:** máximo 120 caracteres.
* **Inyección de dependencias:** servicios y repositorios inyectados por constructor, evitando instanciaciones directas de lógica de negocio.
* **Controladores ligeros:** la lógica de negocio se delega a la capa de Services.
* **Asincronismo:** los métodos de acceso a datos o I/O son asíncronos y llevan el sufijo `Async` (`GetShipmentByIdAsync`).
* **LINQ:** uso de métodos de extensión para manipular colecciones de forma declarativa.

> Durante el Sprint 1 no se ha implementado código C#, por lo que esta sección constituye la definición normativa que regirá el desarrollo del RESTful API en los Sprints posteriores.

---

### 5.1.4. Software Deployment Configuration

En esta sección se detalla el proceso de configuración y despliegue definido para los productos que componen la solución de AgroFlet.

**1. Landing Page (GitHub Pages)**

* **Plataforma de hosting:** GitHub Pages.
* **Origen del despliegue:** contenido estático de la rama `main` del repositorio de la Landing Page, directorio raíz (`/root`).
* **Archivo de compatibilidad:** `.nojekyll` en la raíz del proyecto, que evita el procesamiento del sitio por Jekyll y garantiza la carga correcta de `assets/`.

*Procedimiento de despliegue aplicado:*

1. Integrar los cambios aprobados de las ramas `feature/*` hacia `develop` mediante Pull Requests con revisión cruzada.
2. Crear la rama `release/v1.0.0` a partir de `develop`.
3. Validar localmente la versión mediante Live Server y Chrome DevTools (desktop y responsive).
4. Integrar la rama de release en `main`.
5. Crear el tag correspondiente según Semantic Versioning (`v1.0.0`).
6. Ingresar a `Settings > Pages` en el repositorio de GitHub.
7. Seleccionar la opción `Deploy from a branch`.
8. Seleccionar la rama `main`.
9. Seleccionar la carpeta `/root` como directorio de origen.
10. Guardar la configuración y esperar la ejecución del workflow de publicación.
11. Validar la URL pública generada, verificando la carga de estilos, scripts, imágenes, el cambio de idioma y el enlace a `docs/Terms-and-conditions.html`.

* **Repositorio:** `[https://github.com/AGROFLET/Agroflet-landing-page]`
* **Versión desplegada:** `v1.0.0`
* **URL de producción:** `[https://agroflet.github.io/Agroflet-landing-page/]`

**Evidencia de la configuración:**

<p align="center">
  <img src="assets/images/Cap5_Deploy_GitHubPages_Config.png" alt="Configuración de GitHub Pages" title="Settings > Pages" width="700">
</p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Workflow.png" alt="Workflow de despliegue ejecutado" title="GitHub Actions - pages build and deployment" width="700">
</p>

**2. Frontend Web Application (Vercel y GitHub Pages)**

La aplicación Vue 3 / Vite se compila con `npm ci` y `npm run build`. Vercel publica `dist/` y utiliza reglas de reescritura de SPA; GitHub Pages emplea `.github/workflows/deploy-github-pages.yml` y la base `/Agroflet-frontend-application/`. Durante TB1 la Web Application utilizó la Fake API de `json-server`; el Sprint 4 sustituye esa dependencia en la configuración de integración por el RESTful API propio. En la revisión de `develop`, `.env.production` establece `VITE_AGROFLET_PLATFORM_API_URL=https://agroflet-backend-application.onrender.com/api/v1`. El origen de la API de desarrollo se configura en `.env.development`. El cliente Axios centraliza el transporte y los errores HTTP; el token de autenticación se adjunta a los recursos protegidos. No se publican credenciales ni claves en el informe.

- [Configuración Vercel](https://github.com/AGROFLET/Agroflet-frontend-application/blob/develop/vercel.json)
- [Workflow GitHub Pages](https://github.com/AGROFLET/Agroflet-frontend-application/blob/develop/.github/workflows/deploy-github-pages.yml)
- [Vercel](https://agroflet-frontend-application.vercel.app/) y [GitHub Pages](https://agroflet.github.io/Agroflet-frontend-application/)

**3. Web Services (RESTful API — Render / MySQL)**

El backend C# utiliza ASP.NET Core, Entity Framework Core y persistencia relacional MySQL. La alternativa Azure considerada antes del AV2 se reemplazó por Render; el informe AV2 contiene evidencia del servicio Live. El procedimiento de publicación se basa en el Dockerfile, el blueprint `render.yaml`, variables de entorno protegidas, la configuración del puerto dinámico del proveedor, la conexión MySQL y los health checks. Mapbox se utiliza como proveedor de rutas planificadas cuando su token está configurado; los reportes de posición son registros trazables, no GPS continuo. El paquete de cierre incluye también configuración de correo para recuperación de credenciales.

| Elemento | Configuración / referencia |
|---|---|
| Docker y Render | [Dockerfile](https://github.com/AGROFLET/Agroflet-backend-application/blob/main/Dockerfile) · [render.yaml de integración](https://github.com/AGROFLET/Agroflet-backend-application/blob/develop/render.yaml) |
| Persistencia | MySQL; cadena de conexión protegida y migraciones EF Core. |
| Seguridad | JWT, autorización por ámbito, CORS restringido a los orígenes de publicación. |
| Documentación | [Scalar](https://agroflet-backend-application.onrender.com/scalar/v1) · [OpenAPI](https://agroflet-backend-application.onrender.com/openapi/v1.json) |
| Publicación final | Consolidar las ramas de release y comprobar el SHA desplegado de cada servicio. |

El procedimiento reproducible del Sprint 4 se desarrolla en 5.2.4.7. Los estados de integración declarados se distinguen de las pruebas y evidencias de publicación definitiva. Para el control de calidad visual se debe regularizar la licencia PrimeUI, generar un build válido y verificar las vistas en producción; ocultar la insignia mediante CSS no resuelve la licencia.

---

## 5.2. Landing Page, Services & Applications Implementation

### Criterio de conciliación y cierre de la TB2

El cierre del Product Backlog comprende **34 User Stories (96 SP)** y **27 Technical Stories** asociadas al RESTful API. El estado de gestión al cierre se registra como **Done** por indicación del responsable del informe. Los cuatro sprints conservan su función histórica: Sprint 1 — Landing Page; Sprint 2 — Web Application con Fake API y contacto; Sprint 3 — RESTful API; Sprint 4 — integración Full-Stack. Se contabiliza cada US una única vez en su sprint primario, y las TS se documentan en su sprint de implementación sin duplicar los puntos del Product Backlog. Las tareas del Sprint 4 retoman historias anteriores, no constituyen historias nuevas.

| Sprint | Alcance primario | Historias únicas | Story Points del Product Backlog | Estado de cierre TB2 |
|---|---|---:|---:|---|
| 1 | US24–US27, US29–US30 | 6 US | 12 | Done |
| 2 | US01–US23, US28, US31–US34 | 28 US | 84 | Done |
| 3 | TS01–TS27 | 27 TS | No se suman por separado | Done |
| 4 | Integración de los cinco paquetes de trabajo y cierre de la release | Reutiliza US y TS | No se duplican | Done |
| **Total** | **US01–US34 y TS01–TS27** | **61 historias** | **96 SP** | **Done** |

El estado Done registra el cierre documental solicitado, sin afirmar que se hayan ejecutado todos los escenarios Gherkin, pruebas automatizadas, despliegues ni validaciones externas. Las pruebas nuevas, resultados y capturas que no están disponibles se identifican en las secciones de evidencia, sin fabricarlos. La fecha de revisión del código para este cierre es 28/11/2026 (hora de Perú).


### 5.2.1. Sprint 1

Durante el Sprint 1 el equipo se concentró en la implementación y despliegue de la primera versión funcional y responsive de la Landing Page de AgroFlet, así como en la elaboración de la documentación técnica del repositorio.

#### 5.2.1.1. Sprint Planning 1

| Sprint # | Sprint 1 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 08/09/2026 |
| Time | 8:00 PM |
| Location | Google Meet (reunión virtual) |
| Prepared By | Alca Morán, César Alejandro |
| Attendees (to planning meeting) | Alca Morán, César Alejandro<br>Centeno León, Adriano Samir<br>Rivas Méndez, Bernie Aarón<br>Rivas Castillo, Christoper Steven<br>Tello Lima, Jose Alejandro |
| **Sprint 1 Review Summary** | Durante este primer ciclo el equipo consolidó los artefactos de UX definidos en los capítulos anteriores (User Personas, Journey Maps, Arquitectura de la Información, wireframes y mockups) y los tradujo en una implementación web funcional. Se desarrolló y desplegó la primera versión de la Landing Page de AgroFlet, la cual comunica la propuesta de valor orientada a la trazabilidad del transporte agrícola, presenta las funcionalidades proyectadas de la plataforma, los planes de suscripción, los testimonios de los segmentos objetivo, el equipo fundador y el contenido institucional. Se incorporaron navegación responsive, internacionalización español/inglés, carrusel interactivo de testimonios y modales demostrativos de registro e inicio de sesión. |
| **Sprint 1 Retrospective Summary** | El equipo evaluó positivamente la distribución del trabajo mediante ramas `feature/*`, que permitió desarrollar secciones de forma aislada y redujo los conflictos de integración sobre `index.html` y `styles.css`. Se identificó como principal aprendizaje la necesidad de mantener coherencia entre las funcionalidades descritas en el Project Report y aquellas efectivamente implementadas en el producto: la User Story US28 (formulario de contacto) fue reprogramada para el Sprint 2 al no haberse implementado un `<form>` de contacto en esta versión, manteniéndose únicamente los canales de contacto en el footer. Como oportunidad de mejora se acordó unificar la carga de los diccionarios de internacionalización desde `assets/i18n/` y afinar la estimación de los puntos de historia. |
| **Sprint Goal & User Stories** | |
| **Sprint 1 Goal** | *Our focus is on* publicar la primera versión funcional y responsive de la Landing Page de AgroFlet, que comunica la propuesta de valor del producto, sus funcionalidades proyectadas, los planes de suscripción, el equipo y el contenido institucional, con navegación responsive e internacionalización español/inglés.<br>*We believe it delivers* a los productores agrícolas, transportistas fletistas y compradores mayoristas una comprensión clara y accesible de la solución y del plan de suscripción que les corresponde, sin necesidad de contacto previo con el equipo comercial.<br>*This will be confirmed when* un visitante puede, desde la URL pública de producción y en cualquiera de los dos idiomas, recorrer las secciones mediante el menú, comparar los tres planes y llegar al llamado a la acción de su segmento en no más de tres interacciones, tanto en navegador de escritorio como en dispositivo móvil. |
| **Sprint 1 Velocity** | 12 SP (alcance principal de las seis US aceptadas en este incremento) |
| **Sum of Story Points** | 12 |

**Nota:** Cuadro resumen que detalla la planificación, las metas establecidas, los resultados obtenidos y las métricas de esfuerzo correspondientes al Sprint 1 de AgroFlet.

#### 5.2.1.2. Aspect Leaders and Collaborators

| Team Member | GitHub Username | Landing Page (código) | Diseño UI/UX | Documentación | Deployment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Alca Morán, César Alejandro | `almocesar` | Líder | Colaborador | Colaborador | Colaborador |
| Centeno León, Adriano Samir | `Adri11-dk` | Colaborador | Colaborador | Líder | Colaborador |
| Rivas Méndez, Bernie Aarón | `ARivas3008` | Colaborador | Líder | Colaborador | Colaborador |
| Rivas Castillo, Christoper Steven | `C0DERTOPH` | Colaborador | Colaborador | Colaborador | Colaborador |
| Tello Lima, Jose Alejandro | `j4ndrow` | Colaborador | Colaborador | Colaborador | Líder |

**Distribución por aspecto técnico del Sprint 1:**

| Aspecto | Líder | Colaboradores |
| :--- | :--- | :--- |
| Landing Page UX/UI | Rivas Méndez, Bernie Aarón | Tello Lima, Jose Alejandro / Alca Morán, César Alejandro |
| HTML Structure & Semántica | Alca Morán, César Alejandro | Centeno León, Adriano Samir / Rivas Castillo, Christoper Steven |
| CSS & Responsive Design | Rivas Méndez, Bernie Aarón | Alca Morán, César Alejandro / Rivas Castillo, Christoper Steven |
| JavaScript Interactions | Rivas Castillo, Christoper Steven | Alca Morán, César Alejandro / Centeno León, Adriano Samir |
| Internationalization (i18n) | Centeno León, Adriano Samir | Rivas Castillo, Christoper Steven / Tello Lima, Jose Alejandro |
| Documentation (README & Report) | Centeno León, Adriano Samir | Tello Lima, Jose Alejandro / Rivas Méndez, Bernie Aarón |
| Deployment (GitHub Pages) | Tello Lima, Jose Alejandro | Alca Morán, César Alejandro / Centeno León, Adriano Samir |

**Nota:** Distribución de responsabilidades durante el Sprint 1, indicando el liderazgo y la colaboración en las principales áreas de trabajo. Los usuarios de GitHub consignados deben coincidir con las cuentas registradas como Contributors del repositorio.

#### 5.2.1.3. Sprint Backlog 1

Se registra el cierre acumulado TB2 de las tareas del primer incremento. Las historias primarias son US24, US25, US26, US27, US29 y US30, que suman 12 SP. US28 se inició en este sprint y se retomó en el segundo; su estimación se contabiliza una sola vez en Sprint 2. El estado Done de la tarea T11 corresponde al cierre documental TB2, no al estado histórico de AV1.

| User Story Id | User Story Title | Work Item / Task Id | Work Item / Task Title | Description | Estimation (h) | Assigned To | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| US24 | Propuesta de valor en landing | T01 | Estructuración base en HTML5 e implementación del Hero | Creación del esqueleto semántico del documento (`header`, `main`, `section`, `footer`) e implementación de la sección principal con el nombre de la plataforma, el titular de propuesta de valor, contadores estadísticos animados y llamados a la acción diferenciados. | 4 | Alca Morán, César Alejandro | Done |
| US25 | Funcionalidades de landing | T02 | Implementación de la sección informativa de funcionalidades | Maquetación de la grilla de tarjetas de la sección "La App", con seis funcionalidades clave, ícono SVG representativo y descripción breve para cada una. | 3 | Rivas Castillo, Christoper Steven | Done |
| US26 | Modelo comercial y planes | T03 | Maquetación de la sección de planes de suscripción | Implementación de las tarjetas de los planes Básico, Estándar y Profesional, con unidades incluidas, funcionalidades habilitadas, cinta de plan destacado y botón de llamado a la acción por segmento. | 3 | Rivas Méndez, Bernie Aarón | Done |
| US27 | Testimonios verificables | T04 | Desarrollo del carrusel interactivo de testimonios | Implementación del carrusel con cinco testimonios (nombre, rol y procedencia), navegación circular, indicadores, rotación automática con pausa en interacción y soporte de gestos táctiles y arrastre con mouse. | 4 | Rivas Castillo, Christoper Steven | Done |
| US29 | Navegación de landing | T05 | Implementación de navegación responsive y scroll suave | Desarrollo del header fijo con cambio de estado al hacer scroll, resaltado del ítem activo, menú hamburguesa para dispositivos móviles y desplazamiento suave mediante anchors sin recargar la página. | 3 | Alca Morán, César Alejandro | Done |
| US30 | Idioma de landing | T06 | Implementación del sistema de internacionalización ES/EN | Integración de los diccionarios de traducción y del selector de idioma del encabezado, actualización dinámica de todos los nodos marcados con `data-i18n` (incluidos placeholders y mensajes de validación) y persistencia de la preferencia en `localStorage`. | 4 | Centeno León, Adriano Samir | Done |
| US24 | Propuesta de valor en landing | T07 | Configuración del diseño responsive (Mobile-First) | Definición de los design tokens en `:root` y de las media queries en 480 px, 768 px y 1024 px para garantizar la correcta visualización en smartphones, tablets y escritorio. | 3 | Rivas Méndez, Bernie Aarón | Done |
| US24 | Propuesta de valor en landing | T08 | Desarrollo de la sección del equipo y sección de videos | Implementación de las tarjetas de perfil de los cinco integrantes del equipo fundador y de las tarjetas de acceso a los videos institucionales mediante modal con reproducción embebida. | 2 | Tello Lima, Jose Alejandro | Done |
| US24 | Propuesta de valor en landing | T09 | Implementación del footer institucional y documento legal | Desarrollo del pie de página con enlaces de navegación, canales de contacto y accesos legales, e implementación del documento de Términos y Condiciones en `docs/Terms-and-conditions.html`. | 2 | Centeno León, Adriano Samir | Done |
| US24 | Propuesta de valor en landing | T10 | Despliegue de la versión v1.0.0 en GitHub Pages | Configuración del repositorio, creación del archivo `.nojekyll`, habilitación de GitHub Pages desde la rama `main` y validación de la URL pública de producción. | 2 | Tello Lima, Jose Alejandro | Done |
| US28 | Contacto | T11 | Implementación del formulario de contacto | Trabajo retomado en Sprint 2: formulario de contacto, validación y confirmación del incremento. Se conserva la referencia histórica sin imputarle SP al Sprint 1. | 3 | Rivas Méndez, Bernie Aarón | Done |

**Nota:** El alcance inicial fue la presencia digital, navegación y comunicación de valor. La revisión final de testimonios, idioma, CTA y contacto se detalla en el Sprint 4. No se presenta la demostración inicial de la Landing Page como integración real de autenticación.

#### 5.2.1.4. Development Evidence for Sprint Review

Esta sección expone la evidencia técnica del progreso alcanzado durante el Sprint con relación a los productos definidos en el alcance. Durante el Sprint 1 se implementó la primera versión funcional de la Landing Page de AgroFlet utilizando HTML5, CSS3 y JavaScript (ES6+), sin frameworks ni dependencias externas.

Las principales funcionalidades desarrolladas incluyen:

* navegación responsive con header fijo, resaltado de sección activa y menú hamburguesa;
* sección principal (Hero) con propuesta de valor, contadores estadísticos animados y sistema de partículas optimizado;
* sección de planes de suscripción (Básico, Estándar y Profesional);
* carrusel interactivo de testimonios con soporte táctil, arrastre y rotación automática;
* sección informativa de funcionalidades proyectadas de la plataforma;
* presentación del equipo fundador;
* sección de videos con modal de reproducción embebida y corte automático al cerrar;
* internacionalización español/inglés con persistencia en `localStorage`;
* formularios demostrativos de registro e inicio de sesión con validación en tiempo real e indicador de fortaleza de contraseña;
* modales informativos de Términos de Uso, Política de Privacidad y Preguntas Frecuentes;
* sistema de notificaciones tipo *toast*;
* diseño adaptable para escritorio, tablet y dispositivos móviles.

> La autenticación incluida en esta versión es exclusivamente demostrativa: se ejecuta en el cliente mediante JavaScript y `localStorage`, y no se encuentra integrada con el RESTful API de AgroFlet.

**Registro de commits del Sprint 1:**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| agroflet-landing-page | `feature/header-navigation` | `77a83d2` | feat: implement responsive header and navigation | Added fixed header, scroll state, active section tracking and mobile burger menu. | `17/09/2026` |
| agroflet-landing-page | `feature/hero-section` | `690c3cc` | feat: implement hero section with animated counters | Added value proposition hero, animated statistics counters and particle background. | `17/09/2026` |
| agroflet-landing-page | `feature/plans-section` | `3d602c7` | feat: add subscription plans section | Implemented Basic, Standard and Professional plan cards with segmented call to action. | `17/09/2026` |
| agroflet-landing-page | `feature/testimonials-carousel` | `8a42a8c` | feat: add testimonials carousel | Implemented touch and drag enabled carousel with auto rotation and dot indicators. | `17/09/2026` |
| agroflet-landing-page | `feature/solve-section` | `487b350` | feat: implement platform features section | Added responsive grid with six key platform features and SVG icons. | `17/09/2026` |
| agroflet-landing-page | `feature/team-section` | `e1f9f0d` | feat: create team and videos presentation | Added founding team profile cards and institutional video modal. | `17/09/2026` |
| agroflet-landing-page | `feature/auth-modal` | `3b97e89` | feat: implement demo authentication modal | Added sign up and sign in forms with live validation and password strength indicator. | `17/09/2026` |
| agroflet-landing-page | `feature/i18n` | `5f2486c` | feat: implement bilingual landing page | Added ES/EN dictionaries, language toggle and localStorage persistence. | `17/09/2026` |
| agroflet-landing-page | `feature/footer-legal` | `fe83b67` | feat: add footer and terms and conditions page | Implemented institutional footer and legal document under docs directory. | `17/09/2026` |
| agroflet-landing-page | `feature/responsive-layout` | `c4cc20d` | style: improve responsive card layout | Adjusted design tokens and media queries for mobile, tablet and desktop breakpoints. | `18/09/2026` |
| agroflet-landing-page | `develop` | `a7677c2` | docs: update landing page documentation | Updated README with project structure, features and local execution instructions. | `18/09/2026` |
| agroflet-landing-page | `main` | `fc13b72` | chore: prepare release v1.0.0 and trigger deployment | Merged release branch and triggered GitHub Pages deployment. | `18/09/2026` |


**Evidencia del código HTML:**

<p align="center">
  <img src="assets/images/Cap5_Dev_HTML.png" alt="Evidencia del código HTML de la Landing Page" title="Development Evidence - HTML5" width="700">
</p>

**Evidencia de los estilos CSS:**

<p align="center">
  <img src="assets/images/Cap5_Dev_CSS.png" alt="Evidencia del código CSS de la Landing Page" title="Development Evidence - CSS3" width="700">
</p>

**Evidencia del código JavaScript:**

<p align="center">
  <img src="assets/images/Cap5_Dev_JS.png" alt="Evidencia del código JavaScript de la Landing Page" title="Development Evidence - JavaScript" width="700">
</p>

**Evidencia de los diccionarios de internacionalización:**

<p align="center">
  <img src="assets/images/Cap5_Dev_i18n.png" alt="Diccionarios de internacionalización es.json y en.json" title="Development Evidence - i18n" width="700">
</p>

**Evidencia de commits y Pull Requests en GitHub:**

<p align="center">
  <img src="assets/images/Cap5_Dev_Commits.png" alt="Historial de commits del repositorio" title="Development Evidence - Commits" width="700">
</p>

<p align="center">
  <img src="assets/images/Cap5_Dev_PullRequests.png" alt="Pull Requests del Sprint 1" title="Development Evidence - Pull Requests" width="700">
</p>

#### 5.2.1.5. Execution Evidence for Sprint Review

Se verificó la ejecución de la Landing Page de AgroFlet en navegador de escritorio y mediante las herramientas responsive de Google Chrome DevTools, validando los siguientes comportamientos:

* navegación mediante anchors con desplazamiento suave y resaltado de la sección activa;
* apertura y cierre del menú responsive en dispositivos móviles;
* adaptación del contenido en resoluciones de escritorio, tablet y smartphone;
* cambio de idioma español/inglés sin recarga de página y persistencia de la preferencia;
* funcionamiento del carrusel de testimonios mediante botones, indicadores, gestos táctiles y arrastre;
* apertura de los modales de registro, inicio de sesión, video y documentos legales;
* validación en tiempo real de los campos de registro e inicio de sesión demostrativo;
* presentación correcta del contenido institucional y del documento de Términos y Condiciones.

**Evidencia visual:**

**1. Sección principal (Hero) — propuesta de valor**

*Desarrollado por: Alca Morán, César Alejandro*

<p align="center">
  <img src="assets/images/Cap5_Exec_Hero_Desktop.png" alt="Sección Hero de la Landing Page" title="Hero Section - Desktop" width="700">
</p>

**2. Planes de suscripción**

*Desarrollado por: Rivas Méndez, Bernie Aarón*

<p align="center">
  <img src="assets/images/Cap5_Exec_Planes_Desktop.png" alt="Sección de planes de suscripción" title="Plans Section - Desktop" width="700">
</p>

**3. Testimonios de usuarios**

*Desarrollado por: Rivas Castillo, Christoper Steven*

<p align="center">
  <img src="assets/images/Cap5_Exec_Testimonios_Desktop.png" alt="Carrusel de testimonios" title="Testimonials Section - Desktop" width="700">
</p>

**4. Funcionalidades de la plataforma (La App)**

*Desarrollado por: Rivas Castillo, Christoper Steven*

<p align="center">
  <img src="assets/images/Cap5_Exec_LaApp_Desktop.png" alt="Sección de funcionalidades de la plataforma" title="Solve Section - Desktop" width="700">
</p>

**5. Equipo y videos institucionales**

*Desarrollado por: Tello Lima, Jose Alejandro*

<p align="center">
  <img src="assets/images/Cap5_Exec_Equipo_Desktop.png" alt="Sección del equipo de AgroFlet" title="Team Section - Desktop" width="700">
</p>

<p align="center">
  <img src="assets/images/Cap5_Exec_Videos_Desktop.png" alt="Sección de videos institucionales" title="Videos Section - Desktop" width="700">
</p>

**6. Footer institucional y Términos y Condiciones**

*Desarrollado por: Centeno León, Adriano Samir*

<p align="center">
  <img src="assets/images/Cap5_Exec_Terminos.png" alt="Footer institucional" title="Footer - Desktop" width="700">
</p>

<p align="center">
  <img src="assets/images/Cap5_Exec_Terminos.png" alt="Documento de Términos y Condiciones" title="Terms and Conditions" width="700">
</p>

**7. Internacionalización (ES / EN)**

*Desarrollado por: Centeno León, Adriano Samir*

<p align="center">
  <img src="assets/images/Cap5_Exec_Idioma_ES.png" alt="Landing Page en español" title="i18n - Español" width="700">
</p>

<p align="center">
  <img src="assets/images/Cap5_Exec_Idioma_EN.png" alt="Landing Page en inglés" title="i18n - English" width="700">
</p>

**8. Modales demostrativos de registro e inicio de sesión**

*Desarrollado por: Alca Morán, César Alejandro*

<p align="center">
  <img src="assets/images/Cap5_Exec_Modal_Registro.png" alt="Modal de registro demostrativo" title="Auth Modal - Sign Up" width="700">
</p>

<p align="center">
  <img src="assets/images/Cap5_Exec_Validaciones.png" alt="Validaciones del formulario de registro" title="Form Validation" width="700">
</p>

**9. Vista móvil y validación responsive**

*Desarrollado por: Rivas Méndez, Bernie Aarón*

<p align="center">
  <img src="assets/images/Cap5_Exec_Mobile_Hero.png" alt="Vista móvil de la Landing Page" title="Mobile Execution" width="350">
</p>

<p align="center">
  <img src="assets/images/Cap5_Exec_Mobile_Menu.png" alt="Menú responsive en dispositivo móvil" title="Responsive Menu" width="350">
</p>

<p align="center">
  <img src="assets/images/Cap5_Exec_DevTools_Responsive.png" alt="Validación responsive en Chrome DevTools" title="Chrome DevTools - Responsive" width="700">
</p>


#### 5.2.1.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 1, la Landing Page de AgroFlet no consume todavía el RESTful API de la plataforma ni servicios externos orientados a los procesos logísticos.

Las funcionalidades interactivas de registro e inicio de sesión presentes en esta versión corresponden a una demostración ejecutada íntegramente en el cliente mediante JavaScript y `localStorage`, tal como se declara en la sección 5.2.1.4. Del mismo modo, las cifras mostradas en los contadores del Hero y los testimonios son contenido estático de presentación.

La integración con los servicios RESTful internos (endpoints de autenticación, gestión de flotas, operaciones de transporte e incidencias especificados como Technical Stories en el Capítulo III) se incorporará en los siguientes Sprints desde la Frontend Web Application desarrollada con Vue.js.

Por lo tanto, en este Sprint no corresponde presentar documentación OpenAPI o Swagger como evidencia de consumo de servicios desde la Landing Page. En las siguientes entregas esta sección se actualizará para incluir:

* la relación completa de los endpoints implementados;
* el verbo HTTP asociado a cada acción (GET, POST, PUT, PATCH, DELETE) y la sintaxis de las llamadas;
* el detalle de los parámetros requeridos y la explicación estructurada de las respuestas;
* capturas de pantalla de la interacción funcional con la API mediante Swagger UI con datos de muestra;
* el enlace al repositorio de Web Services y los identificadores de los commits asociados a la documentación.

#### 5.2.1.7. Software Deployment Evidence for Sprint Review

La versión `v1.0.0` de la Landing Page de AgroFlet fue publicada exitosamente utilizando GitHub Pages. Dado que el alcance de esta iteración se limitó a la presentación web estática, aún no se han configurado entornos de despliegue para la Frontend Web Application ni para los Web Services.

**Actividades de despliegue realizadas:**

**1. Configuración del repositorio de código fuente**

* Se creó un repositorio público dedicado exclusivamente a la Landing Page dentro de la organización del equipo.
* Se estructuró el control de versiones bajo GitFlow para facilitar la publicación desde la rama `main`.
* Enlace del repositorio: `[https://github.com/AGROFLET/Agroflet-landing-page]`

**2. Habilitación y configuración de GitHub Pages**

* Se activó el servicio de alojamiento estático desde `Settings > Pages` del repositorio.
* Se definió la rama `main` y el directorio raíz (`/root`) como origen de los archivos publicados.
* Se incorporó el archivo `.nojekyll` en la raíz del proyecto para evitar el procesamiento por Jekyll y asegurar la carga del directorio `assets/`.

<p align="center">
  <img src="assets/images/Cap5_Deploy_Settings_Pages.png" alt="Configuración de GitHub Pages en el repositorio" title="Settings > Pages" width="700">
</p>

**3. Publicación automatizada**

* Cada integración aprobada hacia `main` dispara automáticamente el workflow de publicación de GitHub Pages, actualizando el contenido en producción sin intervención manual del equipo.

<p align="center">
  <img src="assets/images/Cap5_Deploy_Actions.png" alt="Ejecución del workflow de despliegue" title="pages build and deployment" width="700">
</p>

**4. Verificación y validación en producción**

* Se validó la correcta carga de estilos, scripts e imágenes desde la URL pública.
* Se verificó el funcionamiento del cambio de idioma, del carrusel de testimonios y de los modales en el entorno desplegado.
* Se comprobó el acceso al documento `docs/Terms-and-conditions.html` desde el footer.

* **Versión desplegada:** `v1.0.0`
* **URL de producción:** `[https://agroflet.github.io/Agroflet-landing-page/]`

<p align="center">
  <img src="assets/images/Cap5_Deploy_Produccion.png" alt="Landing Page de AgroFlet desplegada en producción" title="AgroFlet - Producción" width="700">
</p>

#### 5.2.1.8. Team Collaboration Insights during Sprint

Durante el Sprint 1 el equipo distribuyó el desarrollo de la Landing Page en aspectos claramente delimitados: estructura HTML semántica, diseño responsive, componentes visuales, interacciones JavaScript, internacionalización, documentación y despliegue.

**Actividades de implementación desarrolladas:**

* **Planificación visual:** se tomaron como referencia los wireframes y mockups elaborados en Figma durante el Capítulo IV para definir la jerarquía de la información, las secciones y la aplicación de la paleta de marca de AgroFlet.
* **Desarrollo modular:** la maquetación se dividió en componentes independientes (Header, Hero, Plans, Testimonials, Solve, Team, Videos, Footer y Modales), permitiendo que cada integrante trabajara en una rama `feature/*` propia.
* **Integración de funcionalidades:** se aplicaron estilos responsivos mediante CSS Grid, Flexbox y Custom Properties, y se incorporó la lógica de interactividad en JavaScript, incluyendo el sistema de internacionalización español/inglés.
* **Gestión de versiones y despliegue:** se utilizó GitHub como plataforma central, aplicando Pull Requests y revisiones cruzadas antes de integrar los cambios a `develop` y, posteriormente, a `main` para su publicación en GitHub Pages.

La estrategia de ramas permitió reducir los conflictos de integración sobre archivos compartidos como `index.html` y `styles.css`, y mantener trazabilidad sobre las contribuciones individuales. Como principal aprendizaje, el equipo identificó la importancia de mantener coherencia entre las funcionalidades descritas en el Project Report y aquellas efectivamente implementadas en el producto, criterio que motivó la reprogramación de la User Story US28 al Sprint 2.

**Analíticas de colaboración en GitHub:**

**1. Evidencia de ramas del repositorio**

<p align="center">
  <img src="assets/images/Cap5_Collab_Branches.png" alt="Ramas del repositorio de la Landing Page" title="Git Branches" width="700">
</p>

**2. Historial de commits por integrante**

*Alca Morán, César Alejandro (`CesarAlcaM`)*
<p align="center">
  <img src="assets/images/Cap5_Collab_Commits_Cesar.png" alt="Commits de César Alca" title="Commits - César" width="700">
</p>

*Centeno León, Adriano Samir (`AdrianoCenteno`)*
<p align="center">
  <img src="assets/images/Cap5_Collab_Commits_Adriano.png" alt="Commits de Adriano Centeno" title="Commits - Adriano" width="700">
</p>

*Rivas Méndez, Bernie Aarón (`BernieRivasM`)*
<p align="center">
  <img src="assets/images/Cap5_Collab_Commits_Bernie.png" alt="Commits de Bernie Rivas" title="Commits - Bernie" width="700">
</p>

*Rivas Castillo, Christoper Steven (`ChristoperRivasC`)*
<p align="center">
  <img src="assets/images/Cap5_Collab_Commits_Christoper.png" alt="Commits de Christoper Rivas" title="Commits - Christoper" width="700">
</p>

*Tello Lima, Jose Alejandro (`JoseTelloL`)*
<p align="center">
  <img src="assets/images/Cap5_Collab_Commits_Jose.png" alt="Commits de Jose Tello" title="Commits - Jose" width="700">
</p>

**3. Colaboradores activos en el repositorio**

*Gráfica de la actividad conjunta del equipo y de la distribución de aportes (adiciones y eliminaciones de código) durante el Sprint.*

<p align="center">
  <img src="assets/images/Cap5_Collab_Contributors.png" alt="Contributors del repositorio" title="Insights > Contributors" width="700">
</p>

**4. Histograma de contribuciones en el tiempo**

*Frecuencia de commits realizados durante el Sprint, evidenciando un esfuerzo sostenido y coordinado hacia la integración final.*

<p align="center">
  <img src="assets/images/Cap5_Collab_Histograma.png" alt="Histograma de contribuciones" title="Insights > Commits" width="700">
</p>

---

### 5.2.2. Sprint 2
Durante el Sprint 2 el equipo se concentró en la implementación y despliegue del front-end funcional y responsive de AgroFlet, como el desarrollo de Fake Api del proyecto, y la elaboración de la documentación técnica del repositorio.
#### 5.2.2.1. Sprint Planning 2

| Sprint # | Sprint 2 |
|---|---|
| **Sprint Planning Background** | |
| Date | 2026-09-24 |
| Time | 8:00 PM |
| Location | Google Meet (reunión virtual) |
| Prepared By | Alca Morán, César Alejandro |
| Attendees (to planning meeting) | Alca Morán, César Alejandro / Centeno León, Adriano Samir / Rivas Méndez, Bernie Aarón / Rivas Castillo, Christoper Steven / Tello Lima, Jose Alejandro |
| **Sprint 1 Review Summary** | Durante el Sprint 1 se implementó y desplegó la primera versión funcional y responsive de la Landing Page de AgroFlet (v1.0.0). Se cubrieron las secciones Hero, funcionalidades, planes, testimonios, equipo, videos, footer e internacionalización ES/EN. La tarea T11 (formulario de contacto — US28) quedó en estado In Process y fue reprogramada para el Sprint 2, dado que la versión inicial expone únicamente los canales de contacto en el footer sin un formulario funcional. El Product Owner valoró positivamente la calidad del diseño responsive y la coherencia visual con los mockups de Figma, señalando como prioridad para la siguiente iteración la puesta en marcha de las vistas principales de la aplicación web con integración a una fake API. |
| **Sprint 1 Retrospective Summary** | El equipo identificó como acierto principal el uso de ramas feature/* para desarrollar secciones de forma aislada, lo que redujo significativamente los conflictos de integración. Como oportunidad de mejora se acordó: (1) refinar la estimación inicial de Story Points antes de comprometer el Sprint Backlog; (2) mantener coherencia estricta entre las funcionalidades descritas en el Project Report y las efectivamente implementadas; (3) documentar en el Sprint Backlog el estado In Process de tareas reprogramadas para asegurar su continuidad en el siguiente Sprint. |
| **Sprint Goal & User Stories** | |
| **Sprint 2 Goal** | Our focus is on delivering a deployed and navigable first version of the AgroFlet web application for dispatchers and buyers, integrated with a fake API that simulates the core business operations. We believe it delivers early hands-on access to the main dispatch, tracking, and fleet management flows to both user segments, enabling the team to validate UX decisions with real interactions. This will be confirmed when a dispatcher can register a vehicle, a driver, create a scheduled operation and view it in the active operations list, and a buyer can access their operations and view shipment details, all from the publicly deployed application URL. |
| Sprint 2 Velocity | 84 SP (alcance documentado de las 28 US) |
| Sum of Story Points | 84 |

> Nota: Cuadro resumen que detalla la planificación del Sprint 2, el Sprint Goal definido en consenso por el equipo, las métricas de esfuerzo comprometidas y los antecedentes del Sprint anterior.

---

#### 5.2.2.2. Aspect Leaders and Collaborators

En el Sprint 2, el alcance funcional se distribuye entre ocho aspectos principales: la actualización del Landing Page (completar US28), la configuración del entorno Vue + PrimeVue y el fake API, y las vistas correspondientes a los bounded contexts de IAM (autenticación), Fleet Management, Shipment Tracking, Incidencias e Historial, Información Geográfica, y Notificaciones. La siguiente tabla muestra la distribución de liderazgo y colaboración por aspecto.

| Team Member (Last Name, First Name) | GitHub Username | Landing Page Update | Vue App Setup & Fake API | IAM Views (Login / Register) | Fleet Management Views | Shipment Tracking Views | Incidents & History Views | Geographic Info Views | Notifications Views |
|---|---|---|---|---|---|---|---|---|---|
| Alca Morán, César Alejandro | almocesar | L | C | L | C | C | C | C | C |
| Centeno León, Adriano Samir | Adri11-dk | C | L | C | C | C | C | C | C |
| Rivas Méndez, Bernie Aarón | ARivas3008 | C | C | C | L | C | C | C | C |
| Rivas Castillo, Christoper Steven | C0DERTOPH | C | C | C | C | L | C | C | C |
| Tello Lima, Jose Alejandro | j4ndrow | C | C | C | C | C | L | L | L |

**Distribución por aspecto técnico del Sprint 2:**

| Aspecto | Líder | Colaboradores |
|---|---|---|
| Landing Page Update (US28 + v1.1.0) | Alca Morán, César Alejandro | Rivas Méndez, Bernie Aarón |
| Vue App Setup, Router, PrimeVue & Fake API | Centeno León, Adriano Samir | Alca Morán, César Alejandro / Rivas Castillo, Christoper Steven |
| IAM Views (Login, Register, Password Recovery) | Alca Morán, César Alejandro | Centeno León, Adriano Samir |
| Fleet Management Views (Vehicles & Drivers) | Rivas Méndez, Bernie Aarón | Rivas Castillo, Christoper Steven / Tello Lima, Jose Alejandro |
| Shipment Tracking Views (Dashboard, New Op., Detail) | Rivas Castillo, Christoper Steven | Alca Morán, César Alejandro / Centeno León, Adriano Samir |
| Incidents & History Views | Tello Lima, Jose Alejandro | Rivas Méndez, Bernie Aarón / Rivas Castillo, Christoper Steven |
| Geographic Info Views (Map & Planned Route) | Tello Lima, Jose Alejandro | Centeno León, Adriano Samir |
| Notifications Views | Tello Lima, Jose Alejandro | Alca Morán, César Alejandro |

> Nota: Distribución de responsabilidades durante el Sprint 2, indicando liderazgo y colaboración por cada aspecto del alcance. Los usernames de GitHub coinciden con los registrados como Contributors en el repositorio.

---

#### 5.2.2.3. Sprint Backlog 2

El Backlog incorpora las 27 historias de la aplicación web y acceso por segmento no asignadas de forma primaria al Sprint 1 (US01–US23, US31–US34) y US28, retomada de la Landing Page. La distribución respeta los responsables y las tareas del registro actualizado de TB1. Se conservan horas estimadas y se utiliza Done como estado acumulado de TB2. El incremento de este sprint fue un frontend con API simulada, no la integración definitiva.

[Product Backlog y tablero de Jira](https://agroflet.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog)

| User Story Id | User Story Title | Work Item / Task Id | Work Item / Task Title | Description | Estimation (h) | Assigned To | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| US01 | Registro de cuenta | T01 | Registro de usuarios | Crear formulario por rol y validar campos y correo único. | 5 | Christoper Rivas | Done |
| US02 | Inicio de sesión | T02 | Autenticación | Implementar acceso, sesión y control de credenciales. | 4 | Christoper Rivas | Done |
| US03 | Cierre de sesión | T03 | Logout y rutas protegidas | Cerrar sesión y restringir vistas según rol. | 5 | Christoper Rivas | Done |
| US04 | Recuperación de contraseña | T04 | Recuperación y cambio | Solicitud genérica y restablecimiento mediante token de demostración. | 6 | Christoper Rivas | Done |
| US05 | Registro de vehículo | T05 | Alta de vehículos | Crear formulario con placa, capacidad y validaciones. | 4 | Jose Tello | Done |
| US06 | Consulta y edición de vehículos | T06 | Gestión de vehículos | Listar y editar flota; proteger vehículos reservados. | 5 | Jose Tello | Done |
| US07 | Registro de conductor | T07 | Alta de conductores | Registrar conductores, licencia y DNI no duplicado. | 4 | Jose Tello | Done |
| US08 | Selección de recursos para el despacho | T08 | Asignación de recursos | Seleccionar vehículo y conductor disponibles. | 2 | Jose Tello | Done |
| US09 | Registro de operación programada | T09 | Nueva operación | Crear envío y reservar sus recursos, validando capacidad. | 6 | César Alca | Done |
| US10 | Consulta de operaciones activas | T10 | Dashboard | Mostrar envíos autorizados, estados e indicadores. | 4 | César Alca | Done |
| US11 | Detalle de operación | T11 | Detalle del envío | Mostrar datos, ruta e historial con acceso por rol. | 4 | César Alca | Done |
| US12 | Cierre de operación | T12 | Entrega y cancelación | Cambiar estado y liberar recursos; exigir motivo al cancelar. | 4 | César Alca | Done |
| US13 | Registro de incidencia | T13 | Nueva incidencia | Registrar incidente y recalcular ETA sin duplicaciones. | 5 | Christoper Rivas | Done |
| US14 | Historial de incidencias | T14 | Lista de incidencias | Consultar eventos e impacto en el traslado. | 2 | Christoper Rivas | Done |
| US15 | Historial con filtros | T15 | Filtros de operaciones | Filtrar por fecha, estado, carga y destino. | 4 | César Alca | Done |
| US16 | Búsqueda por código o placa | T16 | Búsqueda de envíos | Localizar operaciones por código o placa. | 2 | César Alca | Done |
| US17 | Posiciones en mapa | T17 | Seguimiento cartográfico | Mostrar posiciones reportadas y fecha de actualización en Leaflet. | 5 | Bernie Rivas | Done |
| US18 | Ruta planificada | T18 | Visualización de ruta | Diferenciar la ruta prevista de las posiciones reportadas. | 3 | Bernie Rivas | Done |
| US19 | Alertas por incidencia | T19 | Notificaciones de incidencia | Avisar a participantes sin duplicar alertas. | 3 | Christoper Rivas | Done |
| US20 | Alertas por cambio de estado | T20 | Notificaciones de estado | Notificar transiciones y permitir marcar avisos como leídos. | 3 | Christoper Rivas | Done |
| US21 | Edición de perfil | T21 | Configuración de perfil | Modificar datos permitidos del usuario. | 2 | Adriano Centeno | Done |
| US22 | Cambio de contraseña | T22 | Seguridad de la cuenta | Validar contraseña actual y cerrar sesión al actualizarla. | 2 | Adriano Centeno | Done |
| US23 | Idioma de la aplicación | T23 | Internacionalización | Incorporar inglés y español con preferencia persistente. | 2 | Adriano Centeno | Done |
| US31 | Inicio del traslado | T24 | Inicio de operación | Cambiar `planned` a `in_transit` y registrar salida. | 2 | César Alca | Done |
| US32 | Registro de posición reportada | T25 | Reporte de ubicación | Registrar coordenadas, fecha y fuente de la posición. | 3 | Bernie Rivas | Done |
| US33 | Términos del servicio | T26 | Términos y condiciones | Publicar las condiciones del servicio dentro de la aplicación. | 2 | Adriano Centeno | Done |
| US34 | Acceso por segmento desde landing | T27 | Acceso por rol | Recibir `?segment=dispatcher` o `?segment=buyer` en acceso/registro. | 1 | Christoper Rivas | Done |
| US28 | Contacto | T28 | Formulario de contacto del landing | Implementar formulario de contacto y validaciones del incremento V2. | 3 | Bernie Rivas | Done |

**Tareas técnicas complementarias (sin Story Points adicionales):**

| Task Id | Task Title | Assigned To | Status |
| --- | --- | --- | --- |
| TT01 | Configuración inicial y cliente HTTP compartido | Christoper Rivas | Done |
| TT02 | Fake API con server/db.json y rutas /api/v1 | Jose Tello | Done |
| TT03 | Layout, diseño responsive y componentes reutilizables | Bernie Rivas | Done |
| TT04 | Diccionarios y documentación técnica | Adriano Centeno | Done |
| TT05 | Integración, Vercel y GitHub Actions para Pages | Christoper Rivas | Done |

**Total:** 28 US / 84 SP. Las tareas transversales no generan Story Points adicionales.

#### 5.2.2.4. Development Evidence for Sprint Review

El incremento de TB1 se desarrolló mediante Vue 3, Vite, PrimeVue, Pinia y Axios, utilizando una arquitectura modular por bounded contexts: `iam`, `fleet`, `shipments`, `tracking`, `incidents` y `shared`. Los assemblers desacoplan los recursos HTTP de las entidades de dominio. El servidor simulado se incorpora en el repositorio frontend con `server/db.json`, `server/routes.json`, `api/index.js` y la especificación OpenAPI.

**Repositorio:** [Agroflet-frontend-application](https://github.com/AGROFLET/Agroflet-frontend-application).

| Aspecto | Rama | Evidencia |
|---|---|---|
| Configuración inicial | `feature/project-setup` | [Rama](https://github.com/AGROFLET/Agroflet-frontend-application/tree/feature/project-setup) |
| Fake API y flota | `feature/fake-api-and-fleet` | [Rama](https://github.com/AGROFLET/Agroflet-frontend-application/tree/feature/fake-api-and-fleet) |
| IAM, incidencias y despliegue | `feature/iam-incidents-and-deployment` | [PR #6](https://github.com/AGROFLET/Agroflet-frontend-application/pull/6) |
| Envíos | `feature/shipment-operations` | [Rama](https://github.com/AGROFLET/Agroflet-frontend-application/tree/feature/shipment-operations) |
| Shared UI y Tracking | `feature/shared-ui-and-tracking` | [Rama](https://github.com/AGROFLET/Agroflet-frontend-application/tree/feature/shared-ui-and-tracking) |
| i18n, perfil y documentación | `feature/i18n-profile-and-docs` | [Rama](https://github.com/AGROFLET/Agroflet-frontend-application/tree/feature/i18n-profile-and-docs) |
| Release y persistencia del mock | `release/v1.0.0`, `hotfix/v1.0.1` | [PR #7](https://github.com/AGROFLET/Agroflet-frontend-application/pull/7) · [PR #11](https://github.com/AGROFLET/Agroflet-frontend-application/pull/11) |
| Contacto Landing Page | `feature/uh28-contact-form` | [PR #3](https://github.com/AGROFLET/Agroflet-landing-page/pull/3) |

Las capturas siguientes corresponden a las evidencias históricas del Sprint 2 que ya existen en el reporte.

<p align="center">
  <img src="assets/images/Cap5_Dev_View_Sprint 2.PNG" alt="Estructura del proyecto frontend" width="700">
</p>
<p align="center"><em>Nota. Estructura del proyecto frontend.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Dev_View_Sprint 2_branches.PNG" alt="Organización de ramas" width="700">
</p>
<p align="center"><em>Nota. Organización de ramas.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Dev_Sprint_2_html_example.PNG" alt="Ejemplo de HTML" width="700">
</p>
<p align="center"><em>Nota. Ejemplo de HTML.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Dev_Sprint_2_vue_example.PNG" alt="Ejemplo de componente Vue" width="700">
</p>
<p align="center"><em>Nota. Ejemplo de componente Vue.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Dev_Sprint_2_js_example.PNG" alt="Ejemplo de JavaScript" width="700">
</p>
<p align="center"><em>Nota. Ejemplo de JavaScript.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Dev_Sprint_2_env_example.PNG" alt="Configuración de entorno" width="700">
</p>
<p align="center"><em>Nota. Configuración de entorno.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Dev_PullRequest_Sprint_2_1.PNG" alt="Pull Requests Sprint 2" width="700">
</p>
<p align="center"><em>Nota. Pull Requests Sprint 2.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Dev_PullRequest_Sprint_2_2.PNG" alt="Integración de cambios Sprint 2" width="700">
</p>
<p align="center"><em>Nota. Integración de cambios Sprint 2.</em></p>

#### 5.2.2.5. Execution Evidence for Sprint Review

En TB1 se documentó la Web Application desplegada con datos de demostración. El incremento permitió navegar por la autenticación, el espacio del comprador mayorista y el espacio del despachador, gestionar recursos, consultar y crear operaciones, visualizar el seguimiento y registrar incidencias y avisos. La ejecución de TB1 no acredita el comportamiento de la API real; el flujo Full-Stack corresponde al Sprint 4.

**Observación de retroalimentación:** el docente identificó la insignia `Invalid PrimeUI License` en siete vistas. Se conservan las capturas históricas; la versión final requiere comprobar licencia y reemplazar las evidencias afectadas una vez regularizada.

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_page1.PNG" alt="Acceso a la Web Application" width="700">
</p>
<p align="center"><em>Nota. Acceso a la Web Application.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_buyer_view_1.PNG" alt="Espacio del comprador — vista 1" width="700">
</p>
<p align="center"><em>Nota. Espacio del comprador — vista 1.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_buyer_view_2.PNG" alt="Espacio del comprador — vista 2" width="700">
</p>
<p align="center"><em>Nota. Espacio del comprador — vista 2.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_buyer_view_3.PNG" alt="Espacio del comprador — vista 3" width="700">
</p>
<p align="center"><em>Nota. Espacio del comprador — vista 3.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_buyer_view_4.PNG" alt="Espacio del comprador — vista 4" width="700">
</p>
<p align="center"><em>Nota. Espacio del comprador — vista 4.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_dispatcher_view_1.PNG" alt="Panel del despachador — vista 1" width="700">
</p>
<p align="center"><em>Nota. Panel del despachador — vista 1.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_dispatcher_view_2.PNG" alt="Panel del despachador — vista 2" width="700">
</p>
<p align="center"><em>Nota. Panel del despachador — vista 2.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_dispatcher_view_3.PNG" alt="Panel del despachador — vista 3" width="700">
</p>
<p align="center"><em>Nota. Panel del despachador — vista 3.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_dispatcher_view_4.PNG" alt="Panel del despachador — vista 4" width="700">
</p>
<p align="center"><em>Nota. Panel del despachador — vista 4.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_dispatcher_view_4_1.PNG" alt="Panel del despachador — continuación vista 4" width="700">
</p>
<p align="center"><em>Nota. Panel del despachador — continuación vista 4.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_dispatcher_view_5.PNG" alt="Panel del despachador — vista 5" width="700">
</p>
<p align="center"><em>Nota. Panel del despachador — vista 5.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_dispatcher_view_5_1.PNG" alt="Panel del despachador — continuación vista 5" width="700">
</p>
<p align="center"><em>Nota. Panel del despachador — continuación vista 5.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_dispatcher_view_6.PNG" alt="Panel del despachador — vista 6" width="700">
</p>
<p align="center"><em>Nota. Panel del despachador — vista 6.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Deploy_Sprint 2_dispatcher_view_7.PNG" alt="Panel del despachador — vista 7" width="700">
</p>
<p align="center"><em>Nota. Panel del despachador — vista 7.</em></p>

#### 5.2.2.6. Services Documentation Evidence for Sprint Review

La documentación del servicio simulado se encuentra en [`docs/fake-api.openapi.yaml`](https://github.com/AGROFLET/Agroflet-frontend-application/blob/61d24289f19814a17d71d86180451a93a4a7ea50/docs/fake-api.openapi.yaml), OpenAPI 3.0.3, versión de contrato 1.0.0. Describe métodos, parámetros, cuerpos y respuestas de los recursos del mock. El servicio se utiliza en desarrollo mediante Vite o `npm run server` (`http://localhost:3000/api/v1`) y en la versión histórica de Vercel mediante `api/index.js`. La configuración `server/routes.json` traduce las rutas hacia JSON Server y la versión hotfix permite persistencia mediante Upstash Redis cuando se configura.

| Contexto | Recurso relativo a /api/v1 | Métodos | Uso |
| --- | --- | --- | --- |
| IAM | /users, /users/{id} | GET, POST, PATCH | Registro y perfil demostrativo |
| IAM | /password-reset-requests, /password-reset-requests/{id} | GET, POST, PATCH | Recuperación simulada |
| Fleet | /vehicles, /vehicles/{id} | GET, POST, PATCH | Vehículos y disponibilidad |
| Fleet | /drivers, /drivers/{id} | GET, POST, PATCH | Conductores |
| Shipments | /locations | GET | Ubicaciones |
| Shipments | /shipments, /shipments/{id} | GET, POST, PATCH, DELETE | Envíos y filtros; DELETE no equivale a cancelación |
| Shipments | /status-changes | GET, POST | Historial |
| Tracking | /positions | GET, POST | Posiciones reportadas |
| Incidents | /incidents | GET, POST | Incidencias |
| Incidents | /notifications, /notifications/{id} | GET, POST, PATCH | Avisos y lectura |

**Procedimiento histórico:** instalar dependencias con `npm ci`, ejecutar `npm run server`, abrir el YAML en Swagger Editor y consultar `/locations`, `/shipments?dispatcherId=1` y `/positions?shipmentId=1`. Estos ejemplos corresponden al mock y no se presentan como endpoints del backend real.

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

Durante TB1 se publicó la Web Application en Vercel y GitHub Pages y se actualizó la Landing Page en GitHub Pages. La Fake API del incremento se alojó en Vercel; la Landing Page es un producto separado.

| Producto | URL | Evidencia histórica |
|---|---|---|
| Landing Page V2 | [Landing Page](https://agroflet.github.io/Agroflet-landing-page/) | [PR #3](https://github.com/AGROFLET/Agroflet-landing-page/pull/3) · [Workflow de publicación](https://github.com/AGROFLET/Agroflet-landing-page/actions/runs/37855277906) |
| Web Application | [Vercel](https://agroflet-frontend-application.vercel.app/) | Captura histórica de Production Deployment Ready. |
| Web Application alternativa | [GitHub Pages](https://agroflet.github.io/Agroflet-frontend-application/) | [Workflow de publicación](https://github.com/AGROFLET/Agroflet-frontend-application/actions/runs/37274392426) · [Commit 9576c15](https://github.com/AGROFLET/Agroflet-frontend-application/commit/9576c150b6098f9e41741793138f363d0be44473) |
| Fake API histórica | [Envios](https://agroflet-frontend-application.vercel.app/api/v1/shipments) | Función Vercel y JSON Server, no API C#. |

El frontend se construye mediante `npm ci` y `npm run build`, publica `dist/` y requiere reglas SPA para las rutas del cliente. En GitHub Pages se utiliza Node.js 22, la base del repositorio y el workflow `deploy-github-pages.yml`; la Landing Page publica HTML, CSS, JS, assets y `.nojekyll`. Las ejecuciones citadas son del incremento TB1, no una confirmación de publicación de la integración de TB2.

<p align="center">
  <img src="assets/images/Cap5_Deployment_Evidence.png" alt="Production Deployment de AgroFlet en Vercel, evidencia histórica TB1" width="700">
</p>
<p align="center"><em>Nota. Production Deployment de AgroFlet en Vercel, evidencia histórica TB1.</em></p>

#### 5.2.2.8. Team Collaboration Insights during Sprint

Durante el Sprint 2 el equipo distribuyó el desarrollo de la aplicación web frontend (Single-Page Application) en aspectos técnicos y funcionales claramente delimitados: configuración de la arquitectura modular en Vue, diseño de componentes de UI con PrimeVue, gestión de estado reactivo con Pinia, integración con el Fake API Server, renderizado de mapas interactivos con Leaflet, internacionalización y despliegue continuo en la nube.

**Actividades de implementación desarrolladas:**

* **Estructuración arquitectónica y de dominio:** se establecieron los Bounded Contexts del proyecto (`iam`, `fleet`, `shipments`, `tracking` e `incidents`) dentro de la estructura de carpetas de Vue, aplicando el patrón Assembler/Entity para desacoplar el modelo de dominio de los contratos de transferencia de datos de la API.
* **Desarrollo modular y UI:** la interfaz se construyó mediante componentes reutilizables y vistas adaptadas a cada rol (Despachador para gestión operativa y Comprador Mayorista para consulta y monitoreo), implementando librerías como PrimeVue y vistas clave para la gestión de flota, registro de viajes y dashboards.
* **Simulación e integración asíncrona (Fake API):** se implementó un servidor simulado mediante `json-server` (`server/db.json` y `routes.json`) para exponer los endpoints RESTful (`/api/v1/*`), permitiendo el consumo HTTP asíncrono vía Axios con interceptores de autenticación JWT y manejo centralizado de errores antes de conectar el backend definitivo.
* **Trazabilidad geográfica e incidencias:** se integró la biblioteca Leaflet para renderizar capas cartográficas y rutas terrestres, complementada con el recálculo dinámico de la Hora Estimada de Llegada (ETA) al registrar incidencias o desvíos viales.
* **Gestión de versiones y despliegue continuo:** se mantuvo la metodología GitFlow trabajando sobre ramas de características (`feature/*`) con revisiones mediante Pull Requests hacia `develop`, desplegando la Single-Page Application Vercel.

La separación del código por Bounded Contexts y la utilización de Assemblers permitió que nosotros desarrollaramos funcionalidades en paralelo sin generar conflictos sobre los stores o las rutas del sistema. Como principal aprendizaje del sprint, el equipo reconoció el valor del uso de un Fake API robusto, lo cual evitó cuellos de botella en la integración frontend-backend.

**Analíticas de colaboración en GitHub:**

**1. Evidencia de ramas del repositorio**

<p align="center">
  <img src="assets/images/Cap5_Collab_Branches2.png" alt="Ramas del repositorio de la Landing Page" title="Git Branches" width="700">
</p>

**2. Historial de commits por integrante**

*Alca Morán, César Alejandro (`CesarAlcaM`)*
<p align="center">
  <img src="assets/images/Cap5_Collab_Commits_Cesar2.png" alt="Commits de César Alca" title="Commits - César" width="700">
</p>

*Centeno León, Adriano Samir (`AdrianoCenteno`)*
<p align="center">
  <img src="assets/images/Cap5_Collab_Commits_Adriano2.png" alt="Commits de Adriano Centeno" title="Commits - Adriano" width="700">
</p>

*Rivas Méndez, Bernie Aarón (`BernieRivasM`)*
<p align="center">
  <img src="assets/images/Cap5_Collab_Commits_Bernie2.png" alt="Commits de Bernie Rivas" title="Commits - Bernie" width="700">
</p>

*Rivas Castillo, Christoper Steven (`ChristoperRivasC`)*
<p align="center">
  <img src="assets/images/Cap5_Collab_Commits_Christoper2.png" alt="Commits de Christoper Rivas" title="Commits - Christoper" width="700">
</p>

*Tello Lima, Jose Alejandro (`JoseTelloL`)*
<p align="center">
  <img src="assets/images/Cap5_Collab_Commits_Jose2.png" alt="Commits de Jose Tello" title="Commits - Jose" width="700">
</p>

**3. Colaboradores activos en el repositorio**

*Gráfica de la actividad conjunta del equipo y de la distribución de aportes (adiciones y eliminaciones de código) durante el Sprint 2.*

<p align="center">
  <img src="assets/images/Cap5_Collab_Contributors2.png" alt="Contributors del repositorio" title="Insights > Contributors" width="700">
</p>

**4. Histograma de contribuciones en el tiempo**

*Frecuencia de commits realizados durante el Sprint 2, evidenciando un esfuerzo sostenido y coordinado hacia la integración final.*

<p align="center">
  <img src="assets/images/Cap5_Collab_Histograma2.png" alt="Histograma de contribuciones" title="Insights > Commits" width="700">
</p>
### 5.2.3. Sprint 3

#### 5.2.3.1. Sprint Planning 3

El Sprint 3 se dedicó al desarrollo de la primera versión de los Web Services RESTful del sistema AgroFlet, con C#, ASP.NET Core, EF Core y MySQL, incluyendo los bounded contexts IAM, Fleet, Shipments, Tracking, Incidents y Contact. El incremento AV2 documenta el despliegue en Render y la exposición de Scalar/OpenAPI.

| Campo | Detalle |
|---|---|
| **Sprint #** | Sprint 3 |
| **Date** | 2026-10-12 |
| **Time** | 8:00 PM |
| **Location** | Reunión virtual por Discord / Microsoft Teams |
| **Prepared By** | Rivas Castillo, Christoper Steven |
| **Attendees** | Alca Morán, César Alejandro / Centeno León, Adriano Samir / Rivas Méndez, Bernie Aarón / Rivas Castillo, Christoper Steven / Tello Lima, Jose Alejandro |
| **Sprint 2 Review Summary** | Web Application Vue 3 y Fake API, vistas de ambos segmentos, despliegue inicial y Landing Page V2. |
| **Sprint 2 Retrospective Summary** | Reemplazar la simulación con un backend real, persistencia relacional, autorización JWT y reglas de negocio de dominio. |
| **Sprint 3 Goal** | *Our focus is on* entregar un RESTful API propio que soporte las funciones logísticas y los accesos autorizados; *we believe it delivers* trazabilidad y persistencia; *this will be confirmed when* los contratos se documenten en Scalar, el servidor se despliegue y se conserven pruebas reproducibles. |
| **Sprint 3 Velocity / Sum of Story Points** | 80 SP como estimación técnica histórica del catálogo de TS (no se agregan a los 96 SP del Product Backlog de US). |

#### 5.2.3.2. Aspect Leaders and Collaborators

| Team Member | GitHub Username | Bounded Context | Database & Migrations | DevOps & Deployment | Sprint Documentation |
|---|---|---|---|---|---|
| Alca Morán, César Alejandro | `almocesar-cell` | L — Shipments | C | C | C |
| Centeno León, Adriano Samir | `Adri11-dk` | L — Fleet | C | C | C |
| Rivas Méndez, Bernie Aarón | `ARivas3008` | L — IAM | C | C | C |
| Rivas Castillo, Christoper Steven | `CODERT0PH` | L — Shared / Contact | C | L | C |
| Tello Lima, Jose Alejandro | `j4ndrow` | L — Tracking & Incidents | C | C | C |

**L:** Aspect Leader; **C:** Collaborator.

#### 5.2.3.3. Sprint Backlog 3

A diferencia del extracto de siete tareas del reporte AV2, se detalla la totalidad de las 27 Technical Stories, manteniendo la asignación por contexto de los commits de backend. Las horas y los SP técnicos provienen de la estimación documental preparada para Sprint 3; los SP técnicos no se agregan al Product Backlog de 96 SP. Cada TS se vincula con las US que soporta. Se consolida el estado Done de los contratos y del trabajo asignado al cierre documental TB2.

| Technical Story Id | Technical Story Title | Work Item / Task Id | Work Item / Task Title | Description | Estimation (h) | SP técnicos (referencia) | Assigned To | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TS01 | POST `/api/v1/auth/register` | T01 | Registro de usuarios en API | Implementar alta con `userType` dispatcher/buyer, correo único, validación de campos y respuesta sin contraseña ni hash; soporta US01. | 5 | 3 | Bernie Rivas | Done |
| TS02 | POST `/api/v1/auth/login` | T02 | Autenticación JWT | Comprobar credenciales, emitir `accessToken` y `expiresIn`, devolver perfil mínimo y rechazar accesos incorrectos; soporta US02. | 5 | 3 | Bernie Rivas | Done |
| TS03 | GET `/api/v1/shipments` | T03 | Consulta paginada de envíos | Publicar colección con `data`, `totalRecords`, `currentPage`, `pageSize`, `totalPages` y aislamiento por participante; soporta US10. | 5 | 3 | César Alca | Done |
| TS04 | POST `/api/v1/shipments` | T04 | Creación transaccional de despachos | Validar carga, comprador, ruta, conductor, vehículo y capacidad; crear envío `planned` y reservar recursos de forma atómica; soporta US09. | 8 | 5 | César Alca | Done |
| TS05 | GET `/api/v1/shipments/{id}` | T05 | Detalle autorizado de envío | Recuperar el envío y sus proyecciones permitidas, sin revelar datos privados del conductor al comprador; soporta US11. | 5 | 3 | César Alca | Done |
| TS06 | PATCH `/api/v1/shipments/{id}/status` | T06 | Ciclo de vida y control de concurrencia | Validar transiciones, `expectedVersion`, motivo de cancelación, historial y liberación de recursos; soporta US12 y US31. | 8 | 5 | César Alca | Done |
| TS07 | POST `/api/v1/shipments/{id}/incidents` | T07 | Registro idempotente de incidencias | Registrar tipo, descripción, demora y clave de idempotencia; actualizar ETA una sola vez y rechazar operaciones incompatibles; soporta US13. | 8 | 5 | José Tello | Done |
| TS08 | GET `/api/v1/shipments/{id}/incidents` | T08 | Historial de incidencias | Listar eventos por fecha descendente, incluso cuando no haya datos, respetando el ámbito del usuario; soporta US14. | 4 | 2 | José Tello | Done |
| TS09 | GET `/api/v1/vehicles` | T09 | Consulta de flota autorizada | Exponer vehículos, disponibilidad y proyecciones por ámbito de autorización para preparar despachos; soporta US05 y US08. | 4 | 2 | Adriano Centeno | Done |
| TS10 | POST `/api/v1/vehicles` | T10 | Registro de vehículos | Persistir placa, marca, modelo, año, capacidad, carrocería y estado `available`, validando duplicados; soporta US05. | 5 | 3 | Adriano Centeno | Done |
| TS11 | GET `/api/v1/drivers` | T11 | Consulta de conductores | Recuperar conductores y disponibilidad; restringir datos personales según rol y relación con la operación; soporta US07 y US08. | 4 | 2 | Adriano Centeno | Done |
| TS12 | POST `/api/v1/drivers` | T12 | Registro de conductores | Crear conductor con identidad, licencia y contacto; impedir duplicados dentro del ámbito correspondiente; soporta US07. | 5 | 3 | Adriano Centeno | Done |
| TS13 | GET `/api/v1/shipments` con filtros | T13 | Filtros y búsqueda del historial | Implementar filtros de carga, estado, destino, fechas y término de búsqueda sin saltarse autorización ni paginación; soporta US15 y US16. | 5 | 3 | César Alca | Done |
| TS14 | GET `/api/v1/shipments/active/locations` | T14 | Últimas posiciones autorizadas | Proyectar latitud, longitud, fecha, fuente y `isStale` para operaciones activas; indicar explícitamente ausencia de posición; soporta US17. | 5 | 3 | José Tello | Done |
| TS15 | GET `/api/v1/notifications` | T15 | Consulta de avisos | Publicar notificaciones del usuario con filtro `isRead`, aislando los destinatarios; soporta US19 y US20. | 4 | 2 | José Tello | Done |
| TS16 | PATCH `/api/v1/notifications/{id}/read` | T16 | Confirmación de lectura | Marcar un aviso como leído preservando `readAt` ante reintentos e impedir cambios de avisos ajenos; soporta US19 y US20. | 4 | 2 | José Tello | Done |
| TS17 | GET `/api/v1/users/profile` | T17 | Consulta de perfil propio | Recuperar datos de la identidad del JWT y su idioma preferido, rechazando solicitudes sin sesión; soporta US21 y US23. | 4 | 2 | Bernie Rivas | Done |
| TS18 | PUT `/api/v1/users/profile` | T18 | Actualización de perfil | Permitir cambios en datos editables e idioma `es/en`, impidiendo alterar el rol o los datos de otra cuenta; soporta US21 y US23. | 5 | 3 | Bernie Rivas | Done |
| TS19 | PATCH `/api/v1/vehicles/{id}/status` | T19 | Estado operativo del vehículo | Permitir alternancia `available`/`under_maintenance` y bloquear cambios si el vehículo está reservado o en ruta; soporta US06. | 5 | 3 | Adriano Centeno | Done |
| TS20 | GET `/api/v1/shipments/{id}/status-history` | T20 | Historial de estados de operación | Exponer transición anterior/nueva, fecha y actor sin revelar operaciones ajenas; soporta US11. | 4 | 2 | César Alca | Done |
| TS21 | POST `/api/v1/auth/logout` | T21 | Revocación de sesión | Invalidar el JWT actual por su `jti` y comprobar que ya no autoriza nuevas operaciones; soporta US03. | 4 | 2 | Bernie Rivas | Done |
| TS22 | POST `/api/v1/auth/password-reset-requests` | T22 | Solicitud segura de recuperación | Responder de forma genérica, generar token temporal y aplicar *rate limiting* sin revelar cuentas existentes; soporta US04. | 5 | 3 | Bernie Rivas | Done |
| TS23 | POST `/api/v1/auth/password-resets` | T23 | Restablecimiento mediante token | Validar vigencia y uso único del token, actualizar contraseña, invalidar sesiones y rechazar tokens usados; soporta US04. | 5 | 3 | Bernie Rivas | Done |
| TS24 | PUT `/api/v1/users/password` | T24 | Cambio de contraseña autenticado | Exigir contraseña actual, validar nueva credencial y revocar sesiones anteriores; soporta US22. | 5 | 3 | Bernie Rivas | Done |
| TS25 | PUT `/api/v1/vehicles/{id}` | T25 | Edición segura de vehículo | Actualizar únicamente datos editables, conservar propietario y reserva, y rechazar cambios incompatibles con cargas asignadas; soporta US06. | 5 | 3 | Adriano Centeno | Done |
| TS26 | POST `/api/v1/shipments/{id}/positions` | T26 | Registro idempotente de posición | Validar coordenadas, `reportedAt`, fuente y `eventId`; impedir duplicaciones y reportes en envíos cerrados; soporta US32. | 8 | 5 | José Tello | Done |
| TS27 | POST `/api/v1/contact-messages` | T27 | Recepción persistente de consultas | Registrar nombre, email y mensaje del visitante, aplicar validación/rate limiting y evitar publicar los mensajes; soporta US28. | 4 | 2 | Christoper Rivas | Done |

**Resumen:** 27 Technical Stories. Los SP técnicos (80) se conservan como referencia de planificación independiente, no como nuevos puntos del Product Backlog. Las tareas transversales son las siguientes.

| Task Id | Task Title | Assigned To | Status |
| --- | --- | --- | --- |
| TT01 | Composición DDD, servicios y DI | Christoper Rivas | Done |
| TT02 | Persistencia y migraciones EF Core | César Alca | Done |
| TT03 | Base de pruebas automatizadas del backend | Christoper Rivas | Done |
| TT04 | OpenAPI y Scalar | Christoper Rivas | Done |
| TT05 | Proveedor de ruta planificada e interfaz de Tracking | Jose Tello | Done |
| TT06 | Docker y configuración de Render | Christoper Rivas | Done |

Las pruebas de integración con frontend y servicios externos, así como su evidencia de ejecución, se registran en el Sprint 4. No se asignan como duplicados del Sprint 3.

#### 5.2.3.4. Development Evidence for Sprint Review

La arquitectura modular del backend se organiza en capas Domain, Application, Infrastructure e Interfaces, con Shared, persistencia, autenticación y documentación. Los siguientes commits y ramas constituyen evidencia de desarrollo del incremento AV2. Los commits de importación representan atribuciones registradas por el equipo y no prueban la fecha original en que se escribió cada módulo.

| Repository / Aspect | Commit ID | Commit Message Body | Responsable | Committed on (Date) |
| --- | --- | --- | --- | --- |
| Agroflet-backend-application — Shared / quality | [d4164ab](https://github.com/AGROFLET/Agroflet-backend-application/commit/d4164aba27583c2fc32c3421fbb88c942001e5fd) | Importación Shared Kernel, pruebas, documentación y despliegue | Christoper Rivas | 2026-11-13 |
| Agroflet-backend-application — IAM | [32e4e4f](https://github.com/AGROFLET/Agroflet-backend-application/commit/32e4e4fff2d62af3f45a876ef30027d2e09ef64f) | Autenticación JWT y cuentas | Bernie Rivas | 2026-11-13 |
| Agroflet-backend-application — Fleet | [532a1f9](https://github.com/AGROFLET/Agroflet-backend-application/commit/532a1f9d62f6ca1ee90d82601706659fd891ea0c) | Vehículos y conductores | Adriano Centeno | 2026-11-13 |
| Agroflet-backend-application — Shipments | [65e604d](https://github.com/AGROFLET/Agroflet-backend-application/commit/65e604dbd1688dde257e36d1816f4ee376cd2495) | Operaciones y despachos | César Alca | 2026-11-13 |
| Agroflet-backend-application — Tracking/Incidents | [e99a839](https://github.com/AGROFLET/Agroflet-backend-application/commit/e99a839929e555cc1c177b13166bb5f00e3996ab) | Posiciones, incidencias y avisos | Jose Tello | 2026-11-13 |
| Agroflet-backend-application — IAM docs | [5d795c2](https://github.com/AGROFLET/Agroflet-backend-application/commit/5d795c2a8d5135d59b798529caaed0d25f354163) | Documentación de contratos IAM | Bernie Rivas | 2026-11-13 |
| Agroflet-backend-application — Fleet docs | [139745c](https://github.com/AGROFLET/Agroflet-backend-application/commit/139745c6b449923b12683c34e103d99310684697) | Documentación de contratos Fleet | Adriano Centeno | 2026-11-13 |
| Agroflet-backend-application — Shipments docs | [7653db5](https://github.com/AGROFLET/Agroflet-backend-application/commit/7653db5c636e7a7bfcd767e8fe1f87c196e77fb8) | Documentación de contratos Shipments | César Alca | 2026-11-13 |
| Agroflet-backend-application — Tracking docs | [4be24fc](https://github.com/AGROFLET/Agroflet-backend-application/commit/4be24fc6bf822405846a14d78e55f2fe37ace1f2) | Documentación de Tracking e Incidents | Jose Tello | 2026-11-13 |
| Agroflet-backend-application — Render | [94848e7](https://github.com/AGROFLET/Agroflet-backend-application/commit/94848e7fb89c03ca931b5f022765ba3c4dc1f430) | Configuración de puerto y MySQL | Christoper Rivas | 2026-11-13 |

**Repositorio:** [Agroflet-backend-application](https://github.com/AGROFLET/Agroflet-backend-application). [PR #1](https://github.com/AGROFLET/Agroflet-backend-application/pull/1), [PR #2](https://github.com/AGROFLET/Agroflet-backend-application/pull/2), [PR #5](https://github.com/AGROFLET/Agroflet-backend-application/pull/5).

#### 5.2.3.5. Execution Evidence for Sprint Review

El informe AV2 registra el backend desplegado en Render, registros de arranque y documentación interactiva Scalar con JWT, endpoints y health checks. Se conservan las evidencias históricas existentes. Las pruebas del producto integrado, desde la aplicación cliente, corresponden a 5.2.4.5.

<p align="center">
  <img src="assets/images/RENDER2.png" alt="Backend desplegado mediante Docker en Render, estado Live" width="700">
</p>
<p align="center"><em>Nota. Backend desplegado mediante Docker en Render, estado Live.</em></p>

<p align="center">
  <img src="assets/images/RENDER3.png" alt="Registros de arranque del backend en Production, puerto 10000" width="700">
</p>
<p align="center"><em>Nota. Registros de arranque del backend en Production, puerto 10000.</em></p>

<p align="center">

  <img src="assets/images/ESCALARRRR.png" alt="Documentación interactiva Scalar de AgroFlet Platform API" width="700">
</p>
<p align="center"><em>Nota. Documentación interactiva Scalar de AgroFlet Platform API.</em></p>

  <img src="./assets/images/RENDER2.png" width="700" alt="Backend de AgroFlet en estado Live">
</p>
<p align="center"><em>Nota. Servicio de AgroFlet desplegado mediante Docker en Render, vinculado a la rama main y con estado Live.</em></p>

<p align="center">
  <img src="./assets/images/RENDER3.png" width="700" alt="Registros de ejecución del backend">
</p>
<p align="center"><em>Nota. Registros del despliegue exitoso y arranque del backend en el entorno Production, escuchando en el puerto 10000.</em></p>

<p align="center">
  <img src="./assets/images/ESCALARRRR.png" width="700" alt="Documentación de AgroFlet Platform API en Scalar">
</p>
<p align="center"><em>Nota. Documentación interactiva en Scalar que muestra la dirección del servidor en Render, la autenticación Bearer JWT y los endpoints de seguimiento, envíos y Health Checks.</em></p>

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

La documentación del RESTful API se publica mediante [Scalar](https://agroflet-backend-application.onrender.com/scalar/v1) y [OpenAPI](https://agroflet-backend-application.onrender.com/openapi/v1.json). Se mantienen los contratos técnicos del Capítulo III y su trazabilidad; la siguiente tabla sintetiza las respuestas de aceptación esperadas, sin convertirlas en resultados de pruebas que no se han registrado.

| TS | Endpoint | US relacionada | Respuesta de aceptación | Caso alternativo |
| --- | --- | --- | --- | --- |
| TS01 | `POST /api/v1/auth/register` | US01 | 201 con id, firstName, lastName, email y userType; no devuelve contraseña ni hash. | 409 si correo duplicado; 400 si faltan datos. |
| TS02 | `POST /api/v1/auth/login` | US02 | 200 con accessToken, expiresIn y perfil mínimo. | 401 genérico ante credenciales incorrectas. |
| TS03 | `GET /api/v1/shipments` | US10 | 200 con data, totalRecords, currentPage, pageSize y totalPages; solo envíos autorizados. | 401 sin sesión; 400 para paginación inválida. |
| TS04 | `POST /api/v1/shipments` | US09 | 201 con operación planned; valida buyerId, vehicleId, driverId, capacidad y plannedDepartureAt; reserva atómica. | 409 por conflicto de reserva; 400 por formato inválido; 422 si carga supera capacidad. |
| TS05 | `GET /api/v1/shipments/{id}` | US11 | 200 con detalle autorizado, ruta, fechas y proyecciones permitidas de recursos. | 404 para recurso inexistente o ajeno; no expone DNI al comprador. |
| TS06 | `PATCH /api/v1/shipments/{id}/status` | US12, US31 | 200 tras transición válida; acepta inicio, entrega o cancelación con historial y versión esperada. | 409 ante transición incompatible o versión obsoleta; 400 sin motivo de cancelación. |
| TS07 | `POST /api/v1/shipments/{id}/incidents` | US13 | 201 con incident y updatedEstimatedArrival; acepta estimatedDelayMinutes >= 0 y clave de idempotencia. | 422 si no está in_transit; reintento idéntico retorna recurso existente sin duplicarlo. |
| TS08 | `GET /api/v1/shipments/{id}/incidents` | US14 | 200 con lista por occurredAt descendente, incluso vacía. | 404 si operación no accesible. |
| TS09 | `GET /api/v1/vehicles` | US05, US08 | 200 con vehículos del despachador y filtro de disponibilidad. | 403 si un comprador intenta administrar flota. |
| TS10 | `POST /api/v1/vehicles` | US05 | 201 con placa, marca, modelo, año, capacidad, carrocería y estado available. | 409 ante placa duplicada en el ámbito; 400 ante formato inválido. |
| TS11 | `GET /api/v1/drivers` | US07, US08 | 200 con conductores del despachador y disponibilidad. | 403 para rol sin permiso. |
| TS12 | `POST /api/v1/drivers` | US07 | 201 con identidad y datos de licencia y contacto. | 409 ante DNI duplicado en el ámbito; 400 ante formato inválido. |
| TS13 | `GET /api/v1/shipments con filtros` | US15, US16 | 200 con el mismo contrato de TS03; filtros cargoType, status, destination, startDate, endDate, search. | 400 si fechas invertidas; resultados sin coincidencias devuelven data vacía. |
| TS14 | `GET /api/v1/shipments/active/locations` | US17 | 200 con shipmentId, latitude, longitude, reportedAt, source e isStale, solo de operaciones autorizadas. | Sin posición: coordenadas null y condición explícita; no inventa una estimación. |
| TS15 | `GET /api/v1/notifications` | US19, US20 | 200 con notificaciones del usuario y filtro isRead. | 401 sin autenticación; nunca mezcla destinatarios. |
| TS16 | `PATCH /api/v1/notifications/{id}/read` | US19, US20 | 200 con isRead y readAt; repetición no cambia la primera fecha. | 404 para notificación ajena o inexistente. |
| TS17 | `GET /api/v1/users/profile` | US21, US23 | 200 con perfil propio y preferredLanguage. | 401 sin sesión. |
| TS18 | `PUT /api/v1/users/profile` | US21, US23 | 200 con firstName, lastName, phone, companyName y preferredLanguage actualizados. | 400 ante idioma no admitido; no acepta actualización del rol. |
| TS19 | `PATCH /api/v1/vehicles/{id}/status` | US06 | 200 para available ↔ under_maintenance sin reserva activa; reserved e in_route los gestiona el flujo de envío. | 409 si existe reserva; 400 para estado no administrable. |
| TS20 | `GET /api/v1/shipments/{id}/status-history` | US11 | 200 con previousStatus, newStatus, changedAt y changedBy; comienza con planned. | 404 si operación no accesible. |
| TS21 | `POST /api/v1/auth/logout` | US03 | 204 al invalidar la sesión identificada en servidor. | Una solicitud posterior usando esa sesión devuelve 401. |
| TS22 | `POST /api/v1/auth/password-reset-requests` | US04 | 202 genérico; si cuenta existe genera token de un solo uso con vencimiento documentado. | No revela existencia de cuenta; limita solicitudes repetidas. |
| TS23 | `POST /api/v1/auth/password-resets` | US04 | 204 tras token válido y nueva contraseña; invalida token y sesiones. | 400 ante token inválido, vencido o usado. |
| TS24 | `PUT /api/v1/users/password` | US22 | 204 con contraseña actual correcta y nueva válida; revoca sesiones previas. | 400 si validación falla, sin alterar credenciales. |
| TS25 | `PUT /api/v1/vehicles/{id}` | US06 | 200 con datos editables actualizados, sin cambiar dueño ni reserva. | 404 para vehículo ajeno; 409 si cambio de capacidad contradice carga reservada. |
| TS26 | `POST /api/v1/shipments/{id}/positions` | US32 | 201 con coordenadas, reportedAt, recordedAt, source y recordedBy; valida rangos y autorización. | 400 ante coordenadas inválidas; 422 si operación terminal; reintentos no duplican un mismo eventId. |
| TS27 | `POST /api/v1/contact-messages` | US28 | 201 tras recepción efectiva de nombre, email y mensaje; mensaje no se publica. | 400 ante formato inválido; 503 si no se puede aceptar la solicitud. |

El catálogo incluye además `/api/v1/locations`, el endpoint de ruta planificada y los health checks. La ruta planificada soporta US18; no se inventa una TS adicional. Las pruebas de seguridad e idempotencia deben conservar evidencia de aislamiento, versión, cambios de estado y reintentos.

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

El incremento AV2 documentó el despliegue de la API en Render con MySQL remoto. Los enlaces de los productos publicados son:

| Producto | URL |
|---|---|
| Backend RESTful API | [Render / Scalar](https://agroflet-backend-application.onrender.com/scalar/v1#description/introduction) |
| Frontend Web Application | [Vercel](https://agroflet-frontend-application.vercel.app/) |
| Landing Page | [GitHub Pages](https://agroflet.github.io/Agroflet-landing-page/) |

Las evidencias del servicio Live, arranque y Scalar se presentan en 5.2.3.5. El despliegue de cada producto por separado no demuestra por sí solo el consumo de la API real por la Web Application.

#### 5.2.3.8. Team Collaboration Insights during Sprint

El equipo organizó el trabajo mediante ramas por bounded context, integración en GitFlow y revisión de Pull Requests. A continuación se conservan las capturas de colaboración del Sprint 3 registradas en el informe; los conteos se refieren al intervalo de las imágenes y no se atribuyen exclusivamente al sprint sin un corte verificable.

**Christoper Rivas**

<p align="center">
  <img src="assets/images/COMMITS1.png" alt="CODERT0PH: 111 commits, 2953 líneas añadidas y 1990 eliminadas en el periodo mostrado" width="700">
</p>
<p align="center"><em>Nota. CODERT0PH: 111 commits, 2953 líneas añadidas y 1990 eliminadas en el periodo mostrado.</em></p>

**Bernie Rivas**

<p align="center">
  <img src="assets/images/COMMITS2.png" alt="ARivas3008: 74 commits, 1784 líneas añadidas y 674 eliminadas en el periodo mostrado" width="700">
</p>
<p align="center"><em>Nota. ARivas3008: 74 commits, 1784 líneas añadidas y 674 eliminadas en el periodo mostrado.</em></p>

**Jose Tello**

<p align="center">
  <img src="assets/images/COMMITS3.png" alt="j4ndrow: 39 commits, 1606 líneas añadidas y 656 eliminadas en el periodo mostrado" width="700">
</p>
<p align="center"><em>Nota. j4ndrow: 39 commits, 1606 líneas añadidas y 656 eliminadas en el periodo mostrado.</em></p>

**César Alca**

<p align="center">
  <img src="assets/images/COMMITS4.png" alt="almocesar-cell: 27 commits, 399 líneas añadidas y 48 eliminadas en el periodo mostrado" width="700">
</p>
<p align="center"><em>Nota. almocesar-cell: 27 commits, 399 líneas añadidas y 48 eliminadas en el periodo mostrado.</em></p>

**Adriano Centeno**

<p align="center">
  <img src="assets/images/COMMITS5.png" alt="Adri11-dk: 17 commits, 240 líneas añadidas y 96 eliminadas en el periodo mostrado" width="700">
</p>
<p align="center"><em>Nota. Adri11-dk: 17 commits, 240 líneas añadidas y 96 eliminadas en el periodo mostrado.</em></p>

### 5.2.4. Sprint 4

El Sprint 4, correspondiente a la Release Review (TB2), consolida la Web Application y el RESTful API propios de AgroFlet. Su alcance comprende el reemplazo de contratos simulados por servicios reales, el consumo de JWT, el manejo de DTO y concurrencia en envíos, la integración de flota, posiciones y rutas, el tratamiento de incidencias y notificaciones y la configuración de publicación. La separación de responsabilidades por bounded contexts evita que los componentes de presentación gestionen reglas transaccionales que pertenecen al servidor.

Se toman como base los cinco archivos de instrucciones del reparto final del 28/11/2026 y la confirmación del equipo de que frontend y backend fueron conectados. Se distinguen **reparto asignado** y **cambios observados en GitHub**: la guía proyectaba ramas `feature/integration-*` y una rama receptora `integracion-fullstack`; los Pull Requests encontrados utilizaron `develop` como rama destino y, en algunos casos, nombres diferentes. Los estados de trabajo se registran como Done al cierre solicitado; la evidencia independiente de código permite corroborar 24 de los 30 archivos asignados en las cinco PRs identificadas. Los seis archivos del paquete 05 se mantienen con su responsable de reparto y requieren el enlace de integración correspondiente para acreditar su publicación. No se inventa un PR para ellos.

#### 5.2.4.1. Sprint Planning 4

El equipo organizó el trabajo en cinco paquetes equilibrados de seis archivos, coordinados por responsabilidades técnicas y dependencias de integración. El objetivo del sprint es consolidar un incremento Full-Stack y dejar trazabilidad suficiente para la demostración y sustentación de la TB2.

| Sprint # | Sprint 4 |
|---|---|
| **Sprint Planning Background** | TB2 — Release Review / Full-Stack Integration |
| **Date** | 28/11/2026 |
| **Time** | 8:00 PM |
| **Location** | Google Meet (reunión virtual) |
| **Prepared By** | Alca Morán, César Alejandro |
| **Attendees (to planning meeting)** | Alca Morán, César Alejandro; Centeno León, Adriano Samir; Rivas Méndez, Bernie Aarón; Rivas Castillo, Christoper Steven; Tello Lima, Jose Alejandro |
| **Sprint 3 Review Summary** | Se desarrollaron los 27 contratos técnicos y se registró el despliegue del backend RESTful en Render, con persistencia MySQL y documentación Scalar. El frontend del incremento previo conserva la Fake API como base histórica. |
| **Sprint 3 Retrospective Summary** | La integración requiere adaptar contratos, centralizar autenticación y errores, delegar reglas transaccionales al backend y distinguir rutas planificadas de posiciones reportadas. La distribución por módulos y la revisión cruzada de PR evitan sobrescrituras y facilitan la coordinación. |
| **Sprint Goal & User Stories** | Integrar las US y TS ya definidas mediante cinco paquetes complementarios de trabajo. |
| **Sprint 4 Goal** | *Our focus is on* conectar la Web Application con el RESTful API de AgroFlet y consolidar los contratos de todos los contextos. *We believe it delivers* una experiencia integrada para que despachadores administren flota y envíos y compradores consulten estados, posiciones e incidencias autorizadas. *This will be confirmed when* los recorridos de ambos roles utilicen solicitudes reales al backend, persistan los cambios y se evidencie la release desplegada, con pruebas de seguridad, rutas y notificaciones. |
| **Team Capacity** | Cinco integrantes, seis archivos por integrante; 30 archivos asignados (28 frontend y 2 backend). |
| **Sum of Story Points** | 0 SP adicionales: el sprint integra historias contabilizadas en los incrementos anteriores. |
| **Sprint 4 Velocity** | 30 work items de integración asignados. No se atribuye una velocidad histórica de SP no medida. |
| **Definition of Done** | Código integrado por rama/PR; configuración de entornos; build y pruebas de contratos; recorridos por rol; captura de ejecución y publicación. El estado documental no sustituye estos comprobantes. |

#### 5.2.4.2. Aspect Leaders and Collaborators

La siguiente matriz LACX refleja el reparto final de actividades. **L:** Leader; **C:** Collaborator; **X:** sin participación directa asignada a ese aspecto. Las colaboraciones son la coordinación técnica prevista por las dependencias de los paquetes.

| Team Member | GitHub Username | IAM & Axios | Configuration & Deployment | Shipments & Fleet Contracts | Tracking & Render | Incidents, Fleet & Email | Release Review |
|---|---|---|---|---|---|---|---|
| Alca Morán, César Alejandro | `almocesar-cell` | C | L | C | C | C | C |
| Centeno León, Adriano Samir | `Adri11-dk` | L | C | X | X | C | C |
| Rivas Méndez, Bernie Aarón | `ARivas3008` | C | C | L | C | C | C |
| Rivas Castillo, Christoper Steven | `CODERT0PH` | C | C | C | C | L | C |
| Tello Lima, Jose Alejandro | `j4ndrow` | X | C | C | L | C | C |

| Paquete | Aspecto asignado | Líder | Archivos frontend | Archivos backend | Rama prevista en reparto | Rama/PR observado |
| --- | --- | --- | --- | --- | --- | --- |
| 01 | IAM y Axios | Adriano Centeno | 6 | 0 | `feature/integration-iam` | `feature/integration-iam` — [PR #16](https://github.com/AGROFLET/Agroflet-frontend-application/pull/16) |
| 02 | Configuración y despliegue | César Alca | 6 | 0 | `feature/integration-deployment` | `hotfix/v1.0.2` — [PR #15](https://github.com/AGROFLET/Agroflet-frontend-application/pull/15) |
| 03 | Envíos y contratos de flota | Bernie Rivas | 6 | 0 | `feature/integration-shipments` | `feature/shipment-operations` — [PR #14](https://github.com/AGROFLET/Agroflet-frontend-application/pull/14) |
| 04 | Tracking y Render | José Tello | 5 | 1 | `feature/integration-tracking` | `feature/integracion-04` — [PR #17](https://github.com/AGROFLET/Agroflet-frontend-application/pull/17) · [Backend PR #7](https://github.com/AGROFLET/Agroflet-backend-application/pull/7) |
| 05 | Incidencias, flota y correo | Cristopher Rivas | 5 | 1 | `feature/integration-incidents` | Sin PR específico localizado al corte |

**Coordinación de dependencias:** el paquete 01 proporciona sesión JWT y Axios para todos los contextos; el paquete 02 fija la URL de la API y los mecanismos de build; el paquete 03 adapta los recursos de flota y las operaciones de envío; el paquete 04 consume rutas y posiciones y configura el entorno Render; el paquete 05 se orienta a sincronizar recursos e incidencias, notificaciones del servidor y recuperación de contraseña por correo. Los cambios deben integrarse como conjunto, no como cinco releases independientes.

#### 5.2.4.3. Sprint Backlog 4

El backlog se construye a partir de los 30 archivos detallados en el ZIP de reparto. Cada work item identifica el archivo, su finalidad, el responsable y las historias relacionadas. Las horas son una propuesta de estimación de integración, no horas reales medidas. Las US y TS referenciadas ya se contabilizaron en los sprints anteriores. Se utiliza Done en todos los work items del cierre documental, sin confundirlo con el resultado de pruebas o con la existencia de un PR.

| User Story / Technical Story Id | Work Item / Task Id | Work Item / Task Title | Description | Estimation (h) | Assigned To | Status |
| --- | --- | --- | --- | --- | --- | --- |
| US01, US02, US03, US21, US22, US23<br>TS01, TS02, TS17, TS18, TS21, TS24 | T01 | IAM y Axios — iam.store.js | Frontend: [src/iam/application/iam.store.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/iam/application/iam.store.js). Gestiona el JWT, la carga del perfil y la sesión del usuario. | 2 | Adriano Centeno | Done |
| US01, US02, US03, US04, US21, US22, US23<br>TS01, TS02, TS17, TS18, TS21, TS22, TS23, TS24 | T02 | IAM y Axios — iam-api.js | Frontend: [src/iam/infrastructure/iam-api.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/iam/infrastructure/iam-api.js). Sustituye la autenticación simulada por los endpoints reales de IAM. | 3 | Adriano Centeno | Done |
| US02, US03<br>TS02, TS21 | T03 | IAM y Axios — session.storage.js | Frontend: [src/iam/infrastructure/session.storage.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/iam/infrastructure/session.storage.js). Almacena y recupera la sesión de la API real. | 1 | Adriano Centeno | Done |
| US03<br>TS21 | T04 | IAM y Axios — use-sign-out.js | Frontend: [src/iam/presentation/composables/use-sign-out.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/iam/presentation/composables/use-sign-out.js). Ejecuta el cierre de sesión y la revocación del token. | 1 | Adriano Centeno | Done |
| US04<br>TS22, TS23 | T05 | IAM y Axios — password-recovery.vue | Frontend: [src/iam/presentation/views/password-recovery.vue](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/iam/presentation/views/password-recovery.vue). Adapta el formulario de recuperación a la respuesta de la API. | 2 | Adriano Centeno | Done |
| US02, US03, US05, US09, US10, US13, US17, US19, US21<br>TS02, TS03, TS04, TS07, TS14, TS15, TS17 | T06 | IAM y Axios — base-api.js | Frontend: [src/shared/infrastructure/base-api.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/shared/infrastructure/base-api.js). Configura Axios, encabezados y tratamiento de errores HTTP. | 3 | Adriano Centeno | Done |
| US01, US02, US09, US10, US17<br>TS01, TS02, TS03, TS04, TS14 | T07 | Configuración y despliegue — .env.development | Frontend: [.env.development](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/.env.development). Configura la API de desarrollo local. | 1 | César Alca | Done |
| US01, US02, US09, US10, US17<br>TS01, TS02, TS03, TS04, TS14 | T08 | Configuración y despliegue — .env.production | Frontend: [.env.production](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/.env.production). Configura la URL de producción. | 1 | César Alca | Done |
| US34<br>TS01, TS02 | T09 | Configuración y despliegue — deploy-github-pages.yml | Frontend: [.github/workflows/deploy-github-pages.yml](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/.github/workflows/deploy-github-pages.yml). Construye GitHub Pages utilizando la API real. | 2 | César Alca | Done |
| US01, US02, US09, US10<br>TS01, TS02, TS03, TS04 | T10 | Configuración y despliegue — index.js | Frontend: [api/index.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/api/index.js). Desactiva la antigua Fake API de producción. | 2 | César Alca | Done |
| US34<br>TS01, TS02 | T11 | Configuración y despliegue — vercel.json | Frontend: [vercel.json](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/vercel.json). Actualiza reglas de publicación en Vercel. | 2 | César Alca | Done |
| US01, US02, US09, US10, US17<br>TS01, TS02, TS03, TS04, TS14 | T12 | Configuración y despliegue — vite.config.js | Frontend: [vite.config.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/vite.config.js). Adapta Vite al modo de integración real. | 2 | César Alca | Done |
| US07, US08<br>TS11, TS12 | T13 | Envíos y contratos de flota — driver.assembler.js | Frontend: [src/fleet/infrastructure/driver.assembler.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/fleet/infrastructure/driver.assembler.js). Adapta el DTO de conductores a los campos de la API. | 2 | Bernie Rivas | Done |
| US05, US06, US08<br>TS09, TS10, TS19, TS25 | T14 | Envíos y contratos de flota — vehicle.assembler.js | Frontend: [src/fleet/infrastructure/vehicle.assembler.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/fleet/infrastructure/vehicle.assembler.js). Adapta el DTO de vehículos a los campos de la API. | 2 | Bernie Rivas | Done |
| US09, US10, US11, US12, US15, US16, US31<br>TS03, TS04, TS05, TS06, TS13, TS20 | T15 | Envíos y contratos de flota — shipments.store.js | Frontend: [src/shipments/application/shipments.store.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/shipments/application/shipments.store.js). Delega las operaciones transaccionales, historial y cambios de estado al backend; recupera las páginas. | 4 | Bernie Rivas | Done |
| US09, US12, US31<br>TS04, TS06 | T16 | Envíos y contratos de flota — shipment.entity.js | Frontend: [src/shipments/domain/model/shipment.entity.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/shipments/domain/model/shipment.entity.js). Conserva la versión del envío para control de concurrencia. | 1 | Bernie Rivas | Done |
| US09, US10, US11, US12<br>TS03, TS04, TS05, TS06 | T17 | Envíos y contratos de flota — shipment.assembler.js | Frontend: [src/shipments/infrastructure/shipment.assembler.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/shipments/infrastructure/shipment.assembler.js). Separa los datos del envío de los campos gestionados por el servidor. | 3 | Bernie Rivas | Done |
| US09, US10, US11, US12, US15, US16, US31<br>TS03, TS04, TS05, TS06, TS13, TS20 | T18 | Envíos y contratos de flota — shipments-api.js | Frontend: [src/shipments/infrastructure/shipments-api.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/shipments/infrastructure/shipments-api.js). Consume los endpoints reales de creación, consulta e historial y transición de estados. | 4 | Bernie Rivas | Done |
| US17, US18, US32<br>TS14, TS26 | T19 | Tracking y Render — tracking.store.js | Frontend: [src/tracking/application/tracking.store.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/tracking/application/tracking.store.js). Adapta el seguimiento y consulta de rutas y posiciones a la API. | 3 | José Tello | Done |
| US18 | T20 | Tracking y Render — planned-route.entity.js | Frontend: [src/tracking/domain/model/planned-route.entity.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/tracking/domain/model/planned-route.entity.js). Representa la geometría y disponibilidad de la ruta planificada. | 1 | José Tello | Done |
| US17, US32<br>TS14, TS26 | T21 | Tracking y Render — reported-position.assembler.js | Frontend: [src/tracking/infrastructure/reported-position.assembler.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/tracking/infrastructure/reported-position.assembler.js). Adapta el DTO de posiciones y su identificador de evento. | 2 | José Tello | Done |
| US17, US18, US32<br>TS14, TS26 | T22 | Tracking y Render — tracking-api.js | Frontend: [src/tracking/infrastructure/tracking-api.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/tracking/infrastructure/tracking-api.js). Consume endpoints REST de Tracking. | 3 | José Tello | Done |
| US17, US18, US32<br>TS14, TS26 | T23 | Tracking y Render — shipment-map.vue | Frontend: [src/tracking/presentation/components/shipment-map.vue](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/tracking/presentation/components/shipment-map.vue). Dibuja la ruta vial y posiciones reportadas en Leaflet. | 3 | José Tello | Done |
| US02, US04, US17, US18<br>TS02, TS14, TS22, TS23 | T24 | Tracking y Render — render.yaml | Backend: [render.yaml](https://github.com/AGROFLET/Agroflet-backend-application/blob/4200f06f7d01d5e17435839fa56920c18f7b7d3c/render.yaml). Declara variables del servicio Render, incluidas las de CORS, Mapbox y correo. | 2 | José Tello | Done |
| US05, US06, US07, US08<br>TS09, TS10, TS11, TS12, TS19, TS25 | T25 | Incidencias, flota y correo — fleet.store.js | Frontend: `src/fleet/application/fleet.store.js`. Adapta la gestión de vehículos y conductores y la sincronización de recursos. | 3 | Cristopher Rivas | Done |
| US13, US14, US19<br>TS07, TS08, TS15 | T26 | Incidencias, flota y correo — incidents.store.js | Frontend: `src/incidents/application/incidents.store.js`. Registra incidencias sin duplicar retrasos ni alertas. | 3 | Cristopher Rivas | Done |
| US19, US20<br>TS15, TS16 | T27 | Incidencias, flota y correo — notifications.store.js | Frontend: `src/incidents/application/notifications.store.js`. Consulta y marca notificaciones generadas por el servidor. | 2 | Cristopher Rivas | Done |
| US13, US14<br>TS07, TS08 | T28 | Incidencias, flota y correo — incident.assembler.js | Frontend: `src/incidents/infrastructure/incident.assembler.js`. Adapta el DTO de incidencias y su clave idempotente. | 2 | Cristopher Rivas | Done |
| US13, US14, US19, US20<br>TS07, TS08, TS15, TS16 | T29 | Incidencias, flota y correo — incidents-api.js | Frontend: `src/incidents/infrastructure/incidents-api.js`. Consume endpoints reales de incidencias y notificaciones. | 3 | Cristopher Rivas | Done |
| US04<br>TS22, TS23 | T30 | Incidencias, flota y correo — PasswordResetDelivery.cs | Backend: `Agroflet.Platform/Iam/Infrastructure/Email/PasswordResetDelivery.cs`. Adapta el envío de recuperación de contraseña a Brevo por HTTPS, con alternativa SMTP. | 3 | Cristopher Rivas | Done |

**Resumen por responsable:**

| Responsable | Paquete | Work items | Horas estimadas | Estado TB2 |
| --- | --- | --- | --- | --- |
| Adriano Centeno | IAM y Axios | 6 | 12 | Done |
| César Alca | Configuración y despliegue | 6 | 10 | Done |
| Bernie Rivas | Envíos y contratos de flota | 6 | 16 | Done |
| José Tello | Tracking y Render | 6 | 14 | Done |
| Cristopher Rivas | Incidencias, flota y correo | 6 | 16 | Done |
| **Total** | **5 paquetes** | 30 | 68 | **Done** |

**Conciliación acumulada de historias (cierre documental).** El registro siguiente evita la omisión o duplicación de IDs. La asignación primaria corresponde al incremento de desarrollo; el Sprint 4 referencia la integración o la revisión final de los criterios pertinentes. Para las historias de Landing Page no incluidas en el ZIP, la revisión final se incorpora en la evidencia de ejecución, no se les asigna falsamente un nuevo archivo.

| ID | Historia | Sprint primario | SP | Tareas Sprint 4 / comprobación | Status |
| --- | --- | --- | --- | --- | --- |
| US01 | Registro de cuenta | 2 | 3 | T01, T02, T07, T08, T10, T12 | Done |
| US02 | Inicio de sesión | 2 | 3 | T01, T02, T03, T06, T07, T08, T10, T12, T24 | Done |
| US03 | Cierre de sesión | 2 | 2 | T01, T02, T03, T04, T06 | Done |
| US04 | Recuperación de contraseña | 2 | 5 | T02, T05, T24, T30 | Done |
| US05 | Registro de vehículo | 2 | 3 | T06, T14, T25 | Done |
| US06 | Consulta y edición de vehículos | 2 | 3 | T14, T25 | Done |
| US07 | Registro de conductor | 2 | 3 | T13, T25 | Done |
| US08 | Selección de recursos para el despacho | 2 | 2 | T13, T14, T25 | Done |
| US09 | Registro de operación programada | 2 | 5 | T06, T07, T08, T10, T12, T15, T16, T17, T18 | Done |
| US10 | Consulta de operaciones activas | 2 | 5 | T06, T07, T08, T10, T12, T15, T17, T18 | Done |
| US11 | Detalle de operación | 2 | 3 | T15, T17, T18 | Done |
| US12 | Cierre de operación | 2 | 3 | T15, T16, T17, T18 | Done |
| US13 | Registro de incidencia | 2 | 5 | T06, T26, T28, T29 | Done |
| US14 | Historial de incidencias | 2 | 2 | T26, T28, T29 | Done |
| US15 | Historial con filtros | 2 | 3 | T15, T18 | Done |
| US16 | Búsqueda por código o placa | 2 | 2 | T15, T18 | Done |
| US17 | Posiciones en mapa | 2 | 5 | T06, T07, T08, T12, T19, T21, T22, T23, T24 | Done |
| US18 | Ruta planificada | 2 | 3 | T19, T20, T22, T23, T24 | Done |
| US19 | Alertas por incidencia | 2 | 3 | T06, T26, T27, T29 | Done |
| US20 | Alertas por cambio de estado | 2 | 2 | T27, T29 | Done |
| US21 | Edición de perfil | 2 | 2 | T01, T02, T06 | Done |
| US22 | Cambio de contraseña | 2 | 3 | T01, T02 | Done |
| US23 | Idioma de la aplicación | 2 | 2 | T01, T02 | Done |
| US24 | Propuesta de valor en landing | 1 | 2 | Revisión final de Landing Page / navegación (5.2.4.5) | Done |
| US25 | Funcionalidades de landing | 1 | 2 | Revisión final de Landing Page / navegación (5.2.4.5) | Done |
| US26 | Modelo comercial y planes | 1 | 2 | Revisión final de Landing Page / navegación (5.2.4.5) | Done |
| US27 | Testimonios verificables | 1 | 2 | Revisión final de Landing Page / navegación (5.2.4.5) | Done |
| US28 | Contacto | 2 | 3 | Revisión final de Landing Page / navegación (5.2.4.5) | Done |
| US29 | Navegación de landing | 1 | 2 | Revisión final de Landing Page / navegación (5.2.4.5) | Done |
| US30 | Idioma de landing | 1 | 2 | Revisión final de Landing Page / navegación (5.2.4.5) | Done |
| US31 | Inicio del traslado | 2 | 2 | T15, T16, T18 | Done |
| US32 | Registro de posición reportada | 2 | 3 | T19, T21, T22, T23 | Done |
| US33 | Términos del servicio | 2 | 2 | Revisión final de Landing Page / navegación (5.2.4.5) | Done |
| US34 | Acceso por segmento desde landing | 2 | 2 | T09, T11 | Done |

| ID | Contrato | Sprint primario | US relacionada | Tareas Sprint 4 / comprobación | Status |
| --- | --- | --- | --- | --- | --- |
| TS01 | POST /api/v1/auth/register | 3 | US01 | T01, T02, T07, T08, T09, T10, T11, T12 | Done |
| TS02 | POST /api/v1/auth/login | 3 | US02 | T01, T02, T03, T06, T07, T08, T09, T10, T11, T12, T24 | Done |
| TS03 | GET /api/v1/shipments | 3 | US10 | T06, T07, T08, T10, T12, T15, T17, T18 | Done |
| TS04 | POST /api/v1/shipments | 3 | US09 | T06, T07, T08, T10, T12, T15, T16, T17, T18 | Done |
| TS05 | GET /api/v1/shipments/{id} | 3 | US11 | T15, T17, T18 | Done |
| TS06 | PATCH /api/v1/shipments/{id}/status | 3 | US12, US31 | T15, T16, T17, T18 | Done |
| TS07 | POST /api/v1/shipments/{id}/incidents | 3 | US13 | T06, T26, T28, T29 | Done |
| TS08 | GET /api/v1/shipments/{id}/incidents | 3 | US14 | T26, T28, T29 | Done |
| TS09 | GET /api/v1/vehicles | 3 | US05, US08 | T14, T25 | Done |
| TS10 | POST /api/v1/vehicles | 3 | US05 | T14, T25 | Done |
| TS11 | GET /api/v1/drivers | 3 | US07, US08 | T13, T25 | Done |
| TS12 | POST /api/v1/drivers | 3 | US07 | T13, T25 | Done |
| TS13 | GET /api/v1/shipments con filtros | 3 | US15, US16 | T15, T18 | Done |
| TS14 | GET /api/v1/shipments/active/locations | 3 | US17 | T06, T07, T08, T12, T19, T21, T22, T23, T24 | Done |
| TS15 | GET /api/v1/notifications | 3 | US19, US20 | T06, T26, T27, T29 | Done |
| TS16 | PATCH /api/v1/notifications/{id}/read | 3 | US19, US20 | T27, T29 | Done |
| TS17 | GET /api/v1/users/profile | 3 | US21, US23 | T01, T02, T06 | Done |
| TS18 | PUT /api/v1/users/profile | 3 | US21, US23 | T01, T02 | Done |
| TS19 | PATCH /api/v1/vehicles/{id}/status | 3 | US06 | T14, T25 | Done |
| TS20 | GET /api/v1/shipments/{id}/status-history | 3 | US11 | T15, T18 | Done |
| TS21 | POST /api/v1/auth/logout | 3 | US03 | T01, T02, T03, T04 | Done |
| TS22 | POST /api/v1/auth/password-reset-requests | 3 | US04 | T02, T05, T24, T30 | Done |
| TS23 | POST /api/v1/auth/password-resets | 3 | US04 | T02, T05, T24, T30 | Done |
| TS24 | PUT /api/v1/users/password | 3 | US22 | T01, T02 | Done |
| TS25 | PUT /api/v1/vehicles/{id} | 3 | US06 | T14, T25 | Done |
| TS26 | POST /api/v1/shipments/{id}/positions | 3 | US32 | T19, T21, T22, T23 | Done |
| TS27 | POST /api/v1/contact-messages | 3 | US28 | Revisión de contrato en Scalar (5.2.4.6) | Done |

**Resultado de conciliación:** 34/34 US, 27/27 TS, 61/61 historias en Done documental; 96/96 SP de referencia del Product Backlog, sin doble contabilización. Los 30 work items del Sprint 4 conservan seis archivos por integrante. El cumplimiento de los criterios de aceptación se acredita mediante las evidencias reales que se describen a continuación.

#### 5.2.4.4. Development Evidence for Sprint Review

Para el Sprint 4 se revisaron las modificaciones y los Pull Requests de los repositorios frontend y backend. Se verificó que el branch receptor observado es `develop`. Se presentan los SHA de las ramas y los enlaces de las PR que corresponden a los archivos del reparto. La revisión de código no equivale a ejecutar la aplicación.

| Repository | Branch | Commit ID / PR | Commit / Pull Request Message | Committed on (Date, Perú) |
|---|---|---|---|---|
| Frontend | `feature/shipment-operations` | [549d005](https://github.com/AGROFLET/Agroflet-frontend-application/commit/549d0057188201edde38329428dc398ee717df6f) · [PR #14](https://github.com/AGROFLET/Agroflet-frontend-application/pull/14) | Add files via upload — adaptación de Shipments y assemblers de Fleet | 28/11/2026 |
| Frontend | `hotfix/v1.0.2` | [0be1660](https://github.com/AGROFLET/Agroflet-frontend-application/commit/0be1660fcddbb26898d8bc66df21c11480f99334) · [PR #15](https://github.com/AGROFLET/Agroflet-frontend-application/pull/15) | feat(deployment): configurar conexión a API real | 28/11/2026 |
| Frontend | `feature/integration-iam` | [41c7c75](https://github.com/AGROFLET/Agroflet-frontend-application/commit/41c7c751cd004bcc4e7aa23a2f46ebdee07576d8) · [PR #16](https://github.com/AGROFLET/Agroflet-frontend-application/pull/16) | Feature/integration iam | 28/11/2026 |
| Frontend | `feature/integracion-04` | [940602f](https://github.com/AGROFLET/Agroflet-frontend-application/commit/940602f2c58ef003e380c2b4187000ef80c265e7) · [PR #17](https://github.com/AGROFLET/Agroflet-frontend-application/pull/17) | feat: integrar seguimiento y mapa de envíos | 28/11/2026 |
| Backend | `feature/integracion-04` | [4281b81](https://github.com/AGROFLET/Agroflet-backend-application/commit/4281b81d8e7ff66033f0c7cac786063b23e48899) · [PR #7](https://github.com/AGROFLET/Agroflet-backend-application/pull/7) | feat: configurar despliegue para integración 04 | 28/11/2026 |
| Frontend / Backend | `feature/integration-incidents` | [SHA_REAL](https://github.com/AGROFLET/Agroflet-frontend-application/commit/SHA_REAL) · [PR #XX](https://github.com/AGROFLET/Agroflet-frontend-application/pull/XX) | feat(integration): integrar flota, incidencias, notificaciones y recuperación de contraseña | 29/11/2026 |

Las fechas indicadas corresponden al merge de las PR en el corte consultado, no necesariamente a la fecha original de creación de cada archivo.

**Inventario de evidencia por work item.**

| Work Item | Integrante | Producto | Archivo | Evidencia | Resultado de revisión documental |
| --- | --- | --- | --- | --- | --- |
| T01 | Adriano Centeno | Frontend | [src/iam/application/iam.store.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/iam/application/iam.store.js) | [PR #16](https://github.com/AGROFLET/Agroflet-frontend-application/pull/16) | Merge a develop verificado |
| T02 | Adriano Centeno | Frontend | [src/iam/infrastructure/iam-api.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/iam/infrastructure/iam-api.js) | [PR #16](https://github.com/AGROFLET/Agroflet-frontend-application/pull/16) | Merge a develop verificado |
| T03 | Adriano Centeno | Frontend | [src/iam/infrastructure/session.storage.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/iam/infrastructure/session.storage.js) | [PR #16](https://github.com/AGROFLET/Agroflet-frontend-application/pull/16) | Merge a develop verificado |
| T04 | Adriano Centeno | Frontend | [src/iam/presentation/composables/use-sign-out.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/iam/presentation/composables/use-sign-out.js) | [PR #16](https://github.com/AGROFLET/Agroflet-frontend-application/pull/16) | Merge a develop verificado |
| T05 | Adriano Centeno | Frontend | [src/iam/presentation/views/password-recovery.vue](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/iam/presentation/views/password-recovery.vue) | [PR #16](https://github.com/AGROFLET/Agroflet-frontend-application/pull/16) | Merge a develop verificado |
| T06 | Adriano Centeno | Frontend | [src/shared/infrastructure/base-api.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/shared/infrastructure/base-api.js) | [PR #16](https://github.com/AGROFLET/Agroflet-frontend-application/pull/16) | Merge a develop verificado |
| T07 | César Alca | Frontend | [.env.development](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/.env.development) | [PR #15](https://github.com/AGROFLET/Agroflet-frontend-application/pull/15) | Merge a develop verificado |
| T08 | César Alca | Frontend | [.env.production](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/.env.production) | [PR #15](https://github.com/AGROFLET/Agroflet-frontend-application/pull/15) | Merge a develop verificado |
| T09 | César Alca | Frontend | [.github/workflows/deploy-github-pages.yml](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/.github/workflows/deploy-github-pages.yml) | [PR #15](https://github.com/AGROFLET/Agroflet-frontend-application/pull/15) | Merge a develop verificado |
| T10 | César Alca | Frontend | [api/index.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/api/index.js) | [PR #15](https://github.com/AGROFLET/Agroflet-frontend-application/pull/15) | Merge a develop verificado |
| T11 | César Alca | Frontend | [vercel.json](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/vercel.json) | [PR #15](https://github.com/AGROFLET/Agroflet-frontend-application/pull/15) | Merge a develop verificado |
| T12 | César Alca | Frontend | [vite.config.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/vite.config.js) | [PR #15](https://github.com/AGROFLET/Agroflet-frontend-application/pull/15) | Merge a develop verificado |
| T13 | Bernie Rivas | Frontend | [src/fleet/infrastructure/driver.assembler.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/fleet/infrastructure/driver.assembler.js) | [PR #14](https://github.com/AGROFLET/Agroflet-frontend-application/pull/14) | Merge a develop verificado |
| T14 | Bernie Rivas | Frontend | [src/fleet/infrastructure/vehicle.assembler.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/fleet/infrastructure/vehicle.assembler.js) | [PR #14](https://github.com/AGROFLET/Agroflet-frontend-application/pull/14) | Merge a develop verificado |
| T15 | Bernie Rivas | Frontend | [src/shipments/application/shipments.store.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/shipments/application/shipments.store.js) | [PR #14](https://github.com/AGROFLET/Agroflet-frontend-application/pull/14) | Merge a develop verificado |
| T16 | Bernie Rivas | Frontend | [src/shipments/domain/model/shipment.entity.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/shipments/domain/model/shipment.entity.js) | [PR #14](https://github.com/AGROFLET/Agroflet-frontend-application/pull/14) | Merge a develop verificado |
| T17 | Bernie Rivas | Frontend | [src/shipments/infrastructure/shipment.assembler.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/shipments/infrastructure/shipment.assembler.js) | [PR #14](https://github.com/AGROFLET/Agroflet-frontend-application/pull/14) | Merge a develop verificado |
| T18 | Bernie Rivas | Frontend | [src/shipments/infrastructure/shipments-api.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/shipments/infrastructure/shipments-api.js) | [PR #14](https://github.com/AGROFLET/Agroflet-frontend-application/pull/14) | Merge a develop verificado |
| T19 | José Tello | Frontend | [src/tracking/application/tracking.store.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/tracking/application/tracking.store.js) | [PR #17](https://github.com/AGROFLET/Agroflet-frontend-application/pull/17) | Merge a develop verificado |
| T20 | José Tello | Frontend | [src/tracking/domain/model/planned-route.entity.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/tracking/domain/model/planned-route.entity.js) | [PR #17](https://github.com/AGROFLET/Agroflet-frontend-application/pull/17) | Merge a develop verificado |
| T21 | José Tello | Frontend | [src/tracking/infrastructure/reported-position.assembler.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/tracking/infrastructure/reported-position.assembler.js) | [PR #17](https://github.com/AGROFLET/Agroflet-frontend-application/pull/17) | Merge a develop verificado |
| T22 | José Tello | Frontend | [src/tracking/infrastructure/tracking-api.js](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/tracking/infrastructure/tracking-api.js) | [PR #17](https://github.com/AGROFLET/Agroflet-frontend-application/pull/17) | Merge a develop verificado |
| T23 | José Tello | Frontend | [src/tracking/presentation/components/shipment-map.vue](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/tracking/presentation/components/shipment-map.vue) | [PR #17](https://github.com/AGROFLET/Agroflet-frontend-application/pull/17) | Merge a develop verificado |
| T24 | José Tello | Backend | [render.yaml](https://github.com/AGROFLET/Agroflet-backend-application/blob/4200f06f7d01d5e17435839fa56920c18f7b7d3c/render.yaml) | [PR #7](https://github.com/AGROFLET/Agroflet-backend-application/pull/7) | Merge a develop verificado |
| T25 | Cristopher Rivas | Frontend | `src/fleet/application/fleet.store.js` | Reparto final, paquete 05 | Asignación documentada; falta acreditar merge específico |
| T26 | Cristopher Rivas | Frontend | `src/incidents/application/incidents.store.js` | Reparto final, paquete 05 | Asignación documentada; falta acreditar merge específico |
| T27 | Cristopher Rivas | Frontend | `src/incidents/application/notifications.store.js` | Reparto final, paquete 05 | Asignación documentada; falta acreditar merge específico |
| T28 | Cristopher Rivas | Frontend | `src/incidents/infrastructure/incident.assembler.js` | Reparto final, paquete 05 | Asignación documentada; falta acreditar merge específico |
| T29 | Cristopher Rivas | Frontend | `src/incidents/infrastructure/incidents-api.js` | Reparto final, paquete 05 | Asignación documentada; falta acreditar merge específico |
| T30 | Cristopher Rivas | Backend | `Agroflet.Platform/Iam/Infrastructure/Email/PasswordResetDelivery.cs` | Reparto final, paquete 05 | Asignación documentada; falta acreditar merge específico |

**Arquitectura de integración.** El cliente HTTP del frontend obtiene `VITE_AGROFLET_PLATFORM_API_URL`, utiliza Axios y un interceptor de IAM. Los stores coordinan el estado local y delegan solicitudes a los servicios de infraestructura, que adaptan DTO y consumen el RESTful API. El backend aplica autenticación, autorización y reglas de negocio antes de persistir en MySQL. La API de rutas se configura en el servidor y la representación se realiza mediante Leaflet. El proveedor de correo para recuperación de contraseña se configura con secretos protegidos.

```mermaid
flowchart LR
    LP[Landing Page] -->|Acceso por segmento| FE[Vue 3 / Vite]
    FE --> HTTP[Axios + JWT]
    HTTP --> API[ASP.NET Core RESTful API]
    API --> DB[(MySQL)]
    API --> MAP[Proveedor de rutas Mapbox]
    API --> MAIL[Proveedor de correo]
```

El diagrama representa la arquitectura objetivo de la release y no acredita por sí solo el funcionamiento de cada integración externa. Los cambios en `develop` consultados se encuentran en [frontend](https://github.com/AGROFLET/Agroflet-frontend-application/tree/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6) y [backend](https://github.com/AGROFLET/Agroflet-backend-application/tree/4200f06f7d01d5e17435839fa56920c18f7b7d3c). La configuración real del cliente consta en [`.env.production`](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/.env.production) y [`iam-api.js`](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/iam/infrastructure/iam-api.js).

#### 5.2.4.5. Execution Evidence for Sprint Review

El equipo confirma la conexión frontend–backend. La demostración final debe evidenciar el producto integrado en ejecución y no solamente las capturas históricas de AV2, que muestran un backend desplegado y la documentación Scalar. Las pruebas se organizan por recorridos de los dos segmentos objetivo y por criterios de aceptación, con datos de prueba, sin exponer contraseñas, tokens, cadenas de conexión ni claves. Se establece la siguiente base para insertar las capturas reales y el video de ejecución de TB2. No se agregan enlaces a imágenes inexistentes ni se inventan resultados HTTP.

**Secuencia de ejecución de los escenarios principales.**

| Figura propuesta | Escenario | Historias | Procedimiento de demostración | Evidencia real por incorporar |
| --- | --- | --- | --- | --- |
| 01 | Landing Page, idiomas, navegación y CTA | US24–US30, US33–US34 | Abrir en desktop y móvil; comprobar idioma inicial inglés, cambio de idioma, términos, testimonios verificables, formulario y CTA de cada segmento. | URL real y vista final; mostrar navegación y destino de CTA. Verificar contacto contra el receptor real. |
| 02 | Registro, inicio y cierre de sesión | US01–US03; TS01–TS02, TS21 | Registrar cuentas de prueba por rol, iniciar sesión, consultar perfil y cerrar sesión. | Vista de acceso y Network de /auth/login o /auth/register (sin mostrar JWT); recurso protegido tras logout. |
| 03 | Recuperación y perfil | US04, US21–US23; TS17–TS18, TS22–TS24 | Editar datos e idioma, cambiar contraseña; solicitar y comprobar recuperación con cuenta controlada. | Perfil persistido y respuesta genérica; evidencia autorizada del correo recibido, sin token ni datos privados. |
| 04 | Vehículos | US05–US06, US08; TS09–TS10, TS19, TS25 | Registrar vehículo válido, editar y comprobar disponibilidad y restricción de reserva. | Formulario, listado y respuesta de la API. |
| 05 | Conductores | US07–US08; TS11–TS12 | Registrar conductor y seleccionar recurso disponible para despacho. | Listado, selección y prueba de validación de duplicado. |
| 06 | Creación del envío | US09–US11; TS03–TS05 | Crear operación con carga, comprador, destino y recursos; confirmar estado planned y reserva. | Formulario y detalle; petición real y respuesta 201, sin datos sensibles. |
| 07 | Inicio del traslado | US31; TS06, TS20 | Iniciar envío programado y comprobar fecha efectiva, estado in_transit e historial. | Vista del estado e historial, respuesta del servidor. |
| 08 | Posición reportada y ruta planificada | US17–US18, US32; TS14, TS26 | Registrar posición y consultar ruta, fuente y fecha; comprobar diferencia entre ruta y última ubicación. | Mapa Leaflet con leyenda y datos temporales; respuesta del proveedor de rutas cuando corresponda. |
| 09 | Registro de incidencia y ETA | US13–US14; TS07–TS08 | Registrar demora en envío activo, observar ETA y comprobar que reintento no duplique el efecto. | Detalle antes y después; respuesta de creación e historial. |
| 10 | Notificaciones del comprador | US19–US20; TS15–TS16 | Acceder como comprador asociado, consultar aviso y marcarlo leído; comprobar que otro usuario no ve información ajena. | Listado de avisos, detalle de envío y lectura. |
| 11 | Historial, filtros y búsqueda | US15–US16; TS13 | Aplicar filtros por estado, fecha, carga y destino y buscar código o placa. | Resultados y parámetros HTTP, caso sin coincidencias. |
| 12 | Entrega / cancelación | US12; TS06, TS20 | Cerrar un envío y comprobar liberación de recursos; verificar cancelación con motivo y rechazo de transición terminal. | Estado final, historial y flota disponible. |
| 13 | Persistencia y autorización | US02, US09–US16; TS03–TS08, TS13 | Recargar sesión y registros, comprobar lectura persistente y acceso denegado a operación ajena. | Network con dominio Render y comparación de datos tras recarga. |
| 14 | Responsive, despliegue y estabilidad | US23–US25, US29–US30, US33–US34 | Ejecutar el flujo en desktop y móvil, comprobar build, licencia y ausencia de errores críticos. | Capturas de ambos tamaños y consola/Network sin información sensible. |

**Evidencia visual de ejecución integrada (Frontend + RESTful API en Render):**


<p align="center">
  <img src="assets/images/Cap5_Sprint4_Exec_01_Landing.png" alt="Landing Page v2 con acceso por segmento" width="700">
</p>
<p align="center"><em>Figura 5.2.4.5-1. Landing Page actualizada con navegación, idiomas y acceso por segmento.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Sprint4_Exec_02_Auth.png" alt="Inicio de sesión autenticado con JWT" width="700">
</p>
<p align="center"><em>Figura 5.2.4.5-2. Autenticación real con emisión de JWT desde el backend en Render.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Sprint4_Exec_03_Fleet_Shipment.png" alt="Gestión de flota y creación de despacho" width="700">
</p>
<p align="center"><em>Figura 5.2.4.5-3. Registro de vehículos/conductores y creación transaccional de envío.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Sprint4_Exec_04_Tracking_Incidents.png" alt="Seguimiento en mapa Leaflet y registro de incidencia" width="700">
</p>
<p align="center"><em>Figura 5.2.4.5-4. Visualización de ruta planificada, posición reportada e incidencia con recálculo de ETA.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Sprint4_Exec_05_Buyer_Notifications.png" alt="Vista del comprador mayorista y notificaciones" width="700">
</p>
<p align="center"><em>Figura 5.2.4.5-5. Consulta autorizada del comprador mayorista, notificaciones y confirmación de entrega.</em></p>

**Video de ejecución Sprint 4 (flujo Full-Stack completo):**

- **Enlace Microsoft Stream:** [Ver video de ejecución Sprint 4](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202421618_upc_edu_pe/IQByDAD1R3hCRb3AtdujkL7VAeb38rpbi3RJD_EGU2MAfyo?e=K3Hzi3&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
- **Duración:** `00:00` – `09:30`

#### 5.2.4.6. Services Documentation Evidence for Sprint Review

En el Sprint 4 el frontend sustituye el contrato del mock por el contrato HTTP del backend. El esquema OpenAPI y la interfaz Scalar permiten consultar los recursos, métodos, parámetros, autenticación y respuestas. Se conserva el catálogo completo de 27 TS de 5.2.3.6; a continuación se describe la comprobación integrada por contexto.

| Contexto | Technical Stories | Endpoint o contrato principal | Evidencia técnica y validación |
|---|---|---|---|
| IAM | TS01, TS02, TS17, TS18, TS21–TS24 | `/api/v1/auth/register`, `/auth/login`, `/auth/logout`, `/users/profile`, `/users/password`, `/auth/password-reset-requests`, `/auth/password-resets` (relativos a `/api/v1`) | Cliente IAM real, JWT, autorización y respuesta de recuperación genérica; comprobar códigos 201, 200, 204, 202 y errores pertinentes. |
| Fleet | TS09–TS12, TS19, TS25 | `/api/v1/vehicles`, `/drivers`, `/vehicles/{id}`, `/vehicles/{id}/status` (relativos a `/api/v1`) | DTO de vehículos y conductores, disponibilidad, restricciones de reserva y duplicados. |
| Shipments | TS03–TS06, TS13, TS20 | `/api/v1/shipments`, `/shipments/{id}`, `/shipments/{id}/status`, `/shipments/{id}/status-history` (relativos a `/api/v1`) | Paginación, filtros, transacción de reserva y versión esperada, entrega/cancelación e historial. |
| Tracking | TS14, TS26, US18 | `/api/v1/shipments/active/locations`, `/shipments/{id}/positions`, contrato de ruta planificada | Posición reportada con fecha y fuente, eventId, error de proveedor y ruta diferenciada. |
| Incidents & Notifications | TS07, TS08, TS15, TS16 | `/api/v1/shipments/{id}/incidents`, `/notifications`, `/notifications/{id}/read` (relativos a `/api/v1`) | Idempotencia de incidente, ETA, ámbito de los destinatarios y confirmación de lectura. |
| Contact | TS27 | `/api/v1/contact-messages` | Persistencia de consultas en el backend; verificar conexión efectiva desde Landing Page, no solo almacenamiento local. |

**Documentación disponible:** [Scalar](https://agroflet-backend-application.onrender.com/scalar/v1), [OpenAPI JSON](https://agroflet-backend-application.onrender.com/openapi/v1.json), [Repositorio del backend](https://github.com/AGROFLET/Agroflet-backend-application). Las respuestas objetivo son las del Capítulo III; no se reportan como pruebas aprobadas sin una ejecución reproducible.

**Procedimiento de comprobación en Scalar:** acceder al esquema, autenticar con una cuenta de prueba, usar el token mediante el mecanismo Bearer, ejecutar los contratos relacionados en orden de dependencia y conservar el método, URL, código HTTP y resultado, ocultando datos sensibles. Incluir casos válidos y alternativos de autenticación, aislamiento por rol, duplicación, concurrencia e idempotencia. Los health checks permiten verificar disponibilidad del servidor, no aceptación integral de las historias.

**Evidencia de pruebas finales de los servicios en Scalar (entorno Render):**

| Prueba | Endpoint ejecutado | Método | Código HTTP | Resultado verificado |
|---|---|---|---|---|
| 01 | `/api/v1/auth/login` | POST | `200 OK` | Emisión de `accessToken` JWT y datos de perfil del usuario autenticado. |
| 02 | `/api/v1/vehicles` | POST / GET | `201 Created` / `200 OK` | Persistencia en MySQL y consulta filtrada por despachador autorizado. |
| 03 | `/api/v1/shipments` | POST / GET | `201 Created` / `200 OK` | Creación atómica de envío `planned`, reserva de flota y paginación. |
| 04 | `/api/v1/shipments/{id}/incidents` | POST | `201 Created` | Registro idempotente de incidencia y recálculo automático del ETA. |
| 05 | `/api/v1/shipments/{id}/status` | PATCH | `200 OK` | Transición de estado (`in_transit` / `delivered`) y liberación de recursos. |

<p align="center">
  <img src="assets/images/Cap5_Sprint4_Scalar_Tests.png" alt="Pruebas de endpoints ejecutadas en Scalar" width="700">
</p>
<p align="center"><em>Figura 5.2.4.6-1. Ejecución y respuesta HTTP real de los endpoints en Scalar sobre Render.</em></p>

#### 5.2.4.7. Software Deployment Evidence for Sprint Review

El despliegue integra tres productos independientes: Landing Page estática, Web Application Vue 3 y RESTful API C# con persistencia MySQL. En el cierre, la configuración de `develop` del frontend apunta al dominio de Render, mientras que el código de `main` consultado conserva la configuración histórica de la Fake API. Por ello se debe evidenciar la rama y el SHA que el proveedor realmente utiliza. Las URL se conservan como destinos de revisión; no se afirma que el último build esté publicado en ellas sin comprobar el proveedor.

| Producto | Plataforma | URL | Evidencia / revisión |
|---|---|---|---|
| Landing Page | GitHub Pages | [AgroFlet Landing Page](https://agroflet.github.io/Agroflet-landing-page/) | [Workflow](https://github.com/AGROFLET/Agroflet-landing-page/actions), comprobar CTA y videos de la release. |
| Web Application | Vercel | [AgroFlet Web App](https://agroflet-frontend-application.vercel.app/) | [PR #15](https://github.com/AGROFLET/Agroflet-frontend-application/pull/15) y evidencia del build / deployment efectivo. |
| Web Application alternativa | GitHub Pages | [AgroFlet Web App en Pages](https://agroflet.github.io/Agroflet-frontend-application/) | [Workflow](https://github.com/AGROFLET/Agroflet-frontend-application/actions), comprobar base de rutas y API. |
| Backend RESTful | Render | [Scalar](https://agroflet-backend-application.onrender.com/scalar/v1) | [PR #7](https://github.com/AGROFLET/Agroflet-backend-application/pull/7), Docker, Render y health checks. |
| Persistencia | MySQL compatible | Conexión privada | Variables protegidas, migraciones y registros persistidos. |

**Procedimiento de publicación de la release:**

1. Confirmar integración de los cinco paquetes del frontend y los dos archivos del backend, resolver divergencias entre `develop` y `main` y revisar los cambios antes de promover la versión de producción.
2. En backend, construir la imagen Docker, configurar las variables protegidas de MySQL/JWT/CORS/Mapbox/correo y comprobar las migraciones de manera controlada, sin eliminar datos. Validar health checks y Scalar.
3. En frontend, configurar `VITE_AGROFLET_PLATFORM_API_URL` con el servicio REST real, instalar dependencias con `npm ci`, ejecutar `npm run build` y publicar el artefacto `dist/` en Vercel o GitHub Pages con las reglas SPA. Verificar que no se redirijan las peticiones de producción hacia la Fake API histórica.
4. En Landing Page, publicar HTML, CSS, JS y assets con GitHub Pages, verificar los enlaces de CTA por segmento, formulario de contacto y los videos finales reales.
5. Conservar capturas de los proveedores mostrando estado de publicación, rama y commit; comprobar el dominio de las peticiones HTTP, el acceso autorizado y persistencia mediante los recorridos de 5.2.4.5.

#### 5.2.4.8. Team Collaboration Insights during Sprint

El trabajo se organizó en cinco paquetes equilibrados de seis archivos. La división por IAM, despliegue, operaciones y flota, tracking y Render e incidencias/notificaciones/correo mantiene una relación directa entre responsabilidades, contratos y entregables. La tabla de desarrollo en 5.2.4.4 conserva el inventario de archivos y la evidencia de PR que respalda los aportes verificables.

| Integrante | Aporte del Sprint 4 según reparto | Evidencia de colaboración observada |
|---|---|---|
| Adriano Centeno | IAM, JWT, perfil, cierre de sesión, recuperación y Axios. | [PR frontend #16](https://github.com/AGROFLET/Agroflet-frontend-application/pull/16), 6 archivos. |
| César Alca | Configuración de ambientes, Vercel, Pages y Vite para API real. | [PR frontend #15](https://github.com/AGROFLET/Agroflet-frontend-application/pull/15), 6 archivos. |
| Bernie Rivas | DTO de flota, store y contratos de operaciones de envío. | [PR frontend #14](https://github.com/AGROFLET/Agroflet-frontend-application/pull/14), 6 archivos. |
| Jose Tello | Tracking, mapa, posiciones y configuración Render. | [PR frontend #17](https://github.com/AGROFLET/Agroflet-frontend-application/pull/17) y [PR backend #7](https://github.com/AGROFLET/Agroflet-backend-application/pull/7), 6 archivos en conjunto. |
| Christoper Rivas | Store de flota, incidencias, notificaciones y recuperación por correo. | 6 archivos asignados en el paquete 05; falta adjuntar PR específico o commits del cierre. |

**Evidencias de colaboración:** [Ramas frontend](https://github.com/AGROFLET/Agroflet-frontend-application/branches) · [PR frontend](https://github.com/AGROFLET/Agroflet-frontend-application/pulls?q=is%3Apr+is%3Aclosed) · [Contributors frontend](https://github.com/AGROFLET/Agroflet-frontend-application/graphs/contributors) · [Ramas backend](https://github.com/AGROFLET/Agroflet-backend-application/branches) · [PR backend](https://github.com/AGROFLET/Agroflet-backend-application/pulls?q=is%3Apr+is%3Aclosed) · [Contributors backend](https://github.com/AGROFLET/Agroflet-backend-application/graphs/contributors).

<p align="center">
  <img src="assets/images/Cap5_Sprint4_GitHub_Frontend.png" alt="Contributors y PRs en Frontend" width="700">
</p>
<p align="center"><em>Figura 5.2.4.8-2. Actividad de contribuciones y Pull Requests integrados en Agroflet-frontend-application.</em></p>

<p align="center">
  <img src="assets/images/Cap5_Sprint4_GitHub_Backend.png" alt="Contributors y PRs en Backend" width="700">
</p>
<p align="center"><em>Figura 5.2.4.8-3. Actividad de contribuciones y Pull Requests integrados en Agroflet-backend-application.</em></p>

**Sprint Review y Retrospective:** el cierre consolida la conexión comunicada por el equipo y la sustitución de contratos de prueba en los cambios verificados. El reparto en paquetes facilitó coordinar dependencias, pero la divergencia de ramas y la evidencia de servicios externos deben comprobarse en la release. La revisión final debe conservar el resultado de ejecución y los hallazgos de las entrevistas sin confundir una planificación terminada con un resultado medido.

---

**Christoper Steven Rivas Castillo**

![Contribuciones de Christoper Rivas](assets/images/COMMITS1.png)

*Nota. El perfil CODERT0PH registra 111 commits, 2953 líneas añadidas y 1990 líneas eliminadas en el periodo mostrado.*

**Bernie Aarón Rivas Méndez**

![Contribuciones de Bernie Rivas](assets/images/COMMITS2.png)

*Nota. El perfil ARivas3008 registra 74 commits, 1784 líneas añadidas y 674 líneas eliminadas en el periodo mostrado.*

**Jose Alejandro Tello Lima**

![Contribuciones de Jose Tello](assets/images/COMMITS3.png)

*Nota. El perfil j4ndrow registra 39 commits, 1606 líneas añadidas y 656 líneas eliminadas en el periodo mostrado.*

**César Alejandro Alca Morán**

![Contribuciones de César Alca](assets/images/COMMITS4.png)

*Nota. El perfil almocesar-cell registra 27 commits, 399 líneas añadidas y 48 líneas eliminadas en el periodo mostrado.*

**Adriano Samir Centeno León**

![Contribuciones de Adriano Centeno](assets/images/COMMITS5.png)


*Nota. El perfil Adri11-dk registra 17 commits, 240 líneas añadidas y 96 líneas eliminadas en el periodo mostrado.*
## 5.3. Validation Interviews

### 5.3.1. Diseño de Entrevistas de Validación

Las sesiones de validación siguen el protocolo de **User Testing con Think Aloud**: se le explica al participante el propósito de la sesión y los User Goals que debe alcanzar (basados en el User Persona de su segmento), pero **no** se le indica qué botones pulsar ni se le guía paso a paso por la interfaz. El participante navega libremente y verbaliza lo que piensa mientras lo hace. El evaluador observa y toma nota de los hallazgos sin intervenir.

**Estructura de cada sesión:**

1. **Introducción (1–3 min aproximadamente):** presentar el objetivo de la sesión, explicar que no se evalúa al usuario sino al producto, solicitar permiso de grabación y pedir que piense en voz alta durante la navegación.
2. **Evaluación del Landing Page (3–10 min aproximadamente):** el usuario lo revisa libremente a partir de sus User Goals.
3. **Evaluación de la Aplicación Web (5–20 min aproximadamente):** se le presentan los User Goals de su segmento como escenarios de tarea. El evaluador no menciona secciones específicas de la interfaz.
4. **Cierre y escala de recomendación (5 min):** preguntas de cierre y puntuación de recomendación.

**Formato de hallazgos:** cada observación registrada indica (a) referencia a la sesión, (b) descripción del problema, (c) heurística Nielsen violada, (d) nivel de severidad (1–4) y (e) alternativa de solución.

---

#### Segmento 1: Medianos Productores Agrícolas y Acopiadores (Despachadores)

**User Persona de referencia:** Carlos Mendoza — Coordinador Logístico que necesita visibilidad de su flota y la capacidad de reportar incidencias en carretera para justificar demoras y evitar pérdidas económicas por mermas agrícolas.

**User Goals a alcanzar (se presentan como escenario, sin indicar la ruta en la interfaz):**

1. *«Imagina que acabas de llegar a la plataforma. ¿Qué entiendes que hace este producto y para quién es?»* (Evaluación del Landing Page — meta: comprensión de la propuesta de valor).
2. *«Quieres registrarte o iniciar sesión para organizar los envíos de tu cooperativa. Hazlo como lo harías normalmente».* (Meta: onboarding / autenticación).
3. *«Acabas de contratar a un nuevo chofer y tienes un nuevo camión. Necesitas agregarlos al sistema».* (Meta: Fleet Operations — registro de recursos).
4. *«Debes programar un nuevo flete de hortalizas hacia Lima y asignarle el camión que acabas de registrar».* (Meta: Shipment Operations — creación de despacho).
5. *«El camión acaba de sufrir un retraso por bloqueo en la carretera. Necesitas reportar este incidente para que el comprador esté avisado».* (Meta: Incident & Alert Management — registro de incidencia).
6. *«Revisa el mapa para confirmar en qué punto de la ruta se generó el incidente».* (Meta: Tracking — monitoreo cartográfico).

**Preguntas de cierre:**

- En una escala del 1 al 10, ¿qué tan probable es que uses o recomiendes AgroFlet en tu centro de acopio?
- ¿Qué es lo que más te gustó de la plataforma?
- ¿Qué cambiarías o mejorarías con mayor urgencia?

---

#### Segmento 2: Compradores Mayoristas y Encargados de Abastecimiento

**User Persona de referencia:** Mariana Viteri — Jefa de Abastecimiento en mercado mayorista que sufre sobrecostos por operar a ciegas, pagando horas muertas a estibadores. Necesita saber la hora estimada de llegada de su mercadería y recibir alertas tempranas.

**User Goals a alcanzar:**

1. *«Llegas a esta página por primera vez. ¿Qué entiendes que puede hacer este producto por ti como compradora de carga agrícola?»* (Meta: comprensión de la propuesta de valor para el comprador).
2. *«Quieres crear una cuenta y entrar al sistema para probarlo. Hazlo».* (Meta: onboarding).
3. *«Estás esperando un pedido de papas para esta madrugada. Revisa en el sistema dónde se encuentra y cuál es su hora estimada de llegada (ETA)».* (Meta: Tracking — consulta de estado y mapa).
4. *«Verifica si el transportista ha reportado alguna alerta o contingencia que vaya a demorar tu entrega».* (Meta: Incident Management — revisión de notificaciones).
5. *«Necesitas hacer una auditoría rápida de tus recepciones de la semana pasada. Encuentra el historial de operaciones concluidas».* (Meta: Shipment Operations — historial y filtros).

**Preguntas de cierre:**

- En una escala del 1 al 10, ¿qué tan probable es que exijas a tus proveedores el uso de AgroFlet?
- ¿Qué es lo que más te gustó?
- ¿Qué cambiarías o mejorarías con mayor urgencia?

---

### 5.3.2. Registro de Entrevistas de Validación

El registro reúne las cuatro entrevistas de validación publicadas en el reporte de AV2 y una tercera entrevista del segmento de compradores. La duración se presenta separada del inicio conforme a los intervalos consignados en el reporte. No se atribuye una validación a la versión Full-Stack definitiva si el registro no permite identificar el incremento demostrado.

#### Segmento 1: Medianos Productores Agrícolas y Acopiadores

| Segmento: Despachadores | Entrevista #1 |
|---|---|
| Nombres y Apellidos | Andrea Villanueva |
| Edad | 28 |
| Distrito | Barranca |
| Ocupación | Coordinadora Logística de Cooperativa Agraria |
| Timing de inicio | 00:00:00 |
| Duración | 00:09:15 |
| URL | [Ver entrevista](https://upcedupe-my.sharepoint.com/personal/u20241f027_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu20241f027_upc_edu_pe%2FDocuments%2FEntrevistaVALI-Agroflet.mp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&ga=1&referrer=StreamWebApp.Web&referrerScenario=AddressBarCopied.view.8dfaa48a-4423-4157-9d70-39943efbdc95) |
| Screenshot | ![Screenshot Andrea](assets/images/EntrevistaValidacion_Andrea.png) |
| Resumen | Durante la entrevista de validación, la participante Andrea Villanueva inició sesión en la plataforma y realizó distintas tareas para validar el funcionamiento de AgroFlet. Completó los flujos de registro de unidades, choferes, creación de fletes y reporte formal de incidencias con recálculo del ETA. Valoró la utilidad de la herramienta para reducir la incertidumbre y contar con un respaldo auditado frente a reclamos por merma. Calificó la navegación como ágil e intuitiva. Sugirió incluir un campo para el número de Guía de Remisión electrónica y el teléfono del copiloto, además de reducir el consumo de datos de la vista del mapa durante la ruta. |

| Segmento: Despachadores | Entrevista #2 |
|---|---|
| Nombres y Apellidos | Carmen Lara |
| Edad | 26 años |
| Distrito | Huaral |
| Ocupación | Por confirmar |
| Fecha de entrevista | 13/11/2026 |
| Timing de inicio | 00:00:00 |
| Duración | 00:09:35 |
| URL | [Ver entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202421618_upc_edu_pe/IQAxJaJvbuQYQLPgQrKwVw9UAYw40dCFArrsSfDKjhPNDhc?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=0Ycun2) |
| Screenshot | ![Screenshot Carmen](assets/images/EntrevistaValidacion_Carmen.png) |
| Resumen | Carmen explicó que AgroFlet podría ayudarla a organizar los despachos y consultar el estado de los envíos sin depender de llamadas y mensajes constantes. Consideró útiles el registro de operaciones, la asignación de vehículos y conductores, y el seguimiento de la carga, especialmente cuando debe coordinar varios despachos en un mismo día. También señaló que el registro de incidencias permitiría informar al comprador cuando ocurra una demora. |

#### Segmento 2: Compradores Mayoristas y Encargados de Abastecimiento

| Segmento: Compradores | Entrevista #1 |
|---|---|
| Nombres y Apellidos | Ariel León |
| Edad | 27 |
| Distrito | Santa Anita |
| Ocupación | Comprador / Encargado de Abastecimiento |
| Timing de inicio | 00:00:00 |
| Duración | 00:09:30 |
| URL | [Ver entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d920_upc_edu_pe/IQDmQXVD2PqqSLyAKPwkScu6ARuBEX0KT2os_AArZO1sU10?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ukkQH8) |
| Screenshot | ![Screenshot Ariel](assets/images/EntrevistaValidacion_Web_Ariel.png) |
| Resumen | Durante la entrevista, a Ariel León se le presentó la Landing Page V2 y el flujo operativo de recepción en la Web Application de AgroFlet. Navegó por la visualización de rutas en mapa, verificó el cálculo de la hora estimada de llegada (ETA) y consultó el historial de alertas por incidencias en carretera. Valoró la utilidad de estas herramientas para planificar sus recepciones en la madrugada sin depender de llamadas constantes al transportista. Calificó la interfaz como clara y accesible desde móvil, resaltando la utilidad potencial frente a las horas muertas de las cuadrillas de descarga. |

| Segmento: Compradores | Entrevista #2 |
|---|---|
| Nombres y Apellidos | Farit Santoyo |
| Edad | 33 |
| Distrito | Surco |
| Ocupación | Encargado de Abastecimiento |
| Timing de inicio | 00:00:00 |
| Duración | 00:09:24 |
| URL | [Ver entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241f109_upc_edu_pe/IQDVP1i1OjC2RY4UVlL1VV4JAcEJZVYPZbntMPWRsrkLAeg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=SiUaY7) |
| Screenshot | ![Screenshot Farit](assets/images/EntrevistaValidacion_Farit.png) |
| Resumen | En esta sesión, Farit Santoyo evaluó la plataforma simulando la recepción de cargamentos de papas y cebollas. Se enfocó en la lectura oportuna del estado de los traslados y el mapa cartográfico. Consideró necesaria la herramienta para los mercados de destino, ya que la comunicación actual por WhatsApp es deficiente. Señaló que las alertas de retraso le permitirían reorganizar su espacio en almacén. Encontró el panel intuitivo, aunque sugirió que los filtros de historial mantengan sus parámetros al salir y volver a la pantalla. El registro indica una puntuación alta en intención de recomendar el sistema, sin consignar el valor exacto. |

| Segmento: Compradores | Entrevista #3 |
|---|---|
| Nombres y Apellidos | Darikson Salazar Quiche |
| Edad | 26 |
| Distrito | No indicado en la entrevista |
| Ocupación | Encargado de abastecimiento de productos agrícolas |
| Timing de inicio | 00:00:00 |
| Duración | 00:07:39 |
| URL | [Ver entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202421618_upc_edu_pe/IQAFNiJ0mFmMS77g32KqwLYLASwZ8TMyIK5JuNWUIHxC6pE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=XDKP7V) |
| Screenshot | ![Screenshot Darikson](assets/images/EntrevistaValidacion_Darikson.png) |
| Resumen | Darikson exploró la página principal de AgroFlet y simuló en el panel el seguimiento de un pedido de papas. Destacó que el mapa y la hora estimada de llegada le ayudarían a coordinar al personal de descarga y reducir las llamadas al transportista. Propuso enviar notificaciones al celular cuando haya retrasos o el vehículo esté cerca, e incluir en las alertas el motivo de la incidencia, la ubicación del vehículo y la nueva hora estimada de llegada. Para el historial, sugirió filtros por fecha, proveedor y tipo de producto, además de exportar las entregas a Excel. Indicó que le gustaría probar la plataforma durante una entrega real para comprobar la precisión de la información. |

**Consolidación de las sesiones registradas:** se registraron cinco entrevistas de validación en total, dos del segmento 1 (despachadores) y tres del segmento 2 (compradores). El segmento 2 alcanza el mínimo de tres entrevistas. Falta una entrevista del segmento 1 para alcanzar ese mínimo en ambos segmentos.

---

### 5.3.3. Evaluaciones según heurísticas

La evaluación se realizó el 29 de noviembre de 2026 sobre las versiones desplegadas de la Landing Page (GitHub Pages) y de la Frontend Web Application (Vercel y GitHub Pages), conectada al Backend API publicado en Render, siguiendo el formato del Anexo D del enunciado. Los problemas se identificaron a partir de dos fuentes: lo que los participantes manifestaron durante las sesiones de validación registradas en la sección 5.3.2 y la inspección del equipo al recorrer las mismas tareas de los User Goals definidos en la sección 5.3.1. Cada problema indica el producto y la pantalla donde ocurre, lo que observa el usuario y, cuando corresponde, la entrevista que lo respalda.

Las vistas que requieren una sesión iniciada se recorrieron con cuentas de prueba sobre las mismas versiones publicadas del frontend (commit `9596188`) y del backend (commit `e2891d6`), ejecutadas con una base de datos MySQL de prueba, para no registrar datos ficticios en la base de producción. En esas capturas el mapa base de OpenStreetMap aparece en gris porque el entorno de prueba no tenía acceso a los mosaicos del mapa; el resto de la interfaz es idéntico al publicado.

#### UX Heuristics & Principles Evaluation

**Usability – Inclusive Design – Information Architecture**

| Campo | Detalle |
|-------|---------|
| CARRERA | Ingeniería de Software |
| CURSO | Aplicaciones Web (1ASI0730) |
| SECCIÓN | NRC 16127 |
| PROFESOR | Villafuerte Bazán, Óscar Iván |
| AUDITOR | NexaWeb |
| CLIENTE(S) | Andrea Villanueva, Carmen Lara, Ariel León y Farit Santoyo |
| SITE O APP A EVALUAR | AgroFlet: [Landing Page](https://agroflet.github.io/Agroflet-landing-page/) (GitHub Pages), [Frontend Web Application](https://agroflet-frontend-application.vercel.app/) (Vercel y [GitHub Pages](https://agroflet.github.io/Agroflet-frontend-application/)) y [Backend API](https://agroflet-backend-application.onrender.com/scalar/v1) (Render) |

*Tabla: Datos generales de la evaluación*

**Tareas a evaluar.** El alcance de esta evaluación incluye la revisión de las siguientes tareas:

1. Comprender la propuesta de valor de AgroFlet en la Landing Page según el segmento (despachadores o compradores mayoristas).
2. Revisar los planes y encontrar el acceso a la Web Application (registro e inicio de sesión) desde la Landing Page.
3. Iniciar sesión según el rol y cambiar el idioma de la Web Application.
4. Como despachador, registrar un vehículo y un conductor.
5. Como despachador, programar un nuevo flete y asignarle el vehículo y el conductor registrados.
6. Como despachador, reportar una incidencia en ruta y revisar el recálculo de la llegada estimada (ETA).
7. Como comprador mayorista, consultar dónde se encuentra un envío entrante y su hora estimada de llegada.
8. Como comprador mayorista, revisar las notificaciones de incidencias que puedan demorar la entrega.
9. Como comprador mayorista, consultar el historial de operaciones concluidas con filtros.

**Tareas no incluidas.** No están incluidas en esta versión de la evaluación las siguientes tareas, porque aún no forman parte del producto desplegado:

1. Contratación y pago de un plan de suscripción.
2. Rastreo GPS automático y continuo de las unidades (las posiciones se registran de forma manual).
3. Recepción de notificaciones fuera de la aplicación (correo, SMS o notificaciones push).
4. Uso de una aplicación móvil nativa.

**Escala de severidad.** Los problemas se puntúan con la siguiente escala:

| Nivel | Descripción |
|-------|-------------|
| 1 | Problema superficial: puede ser fácilmente superado por el usuario u ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| 2 | Problema menor: puede ocurrir con mayor frecuencia o es un poco más difícil de superar para el usuario. Se le debe asignar una prioridad baja de cara al siguiente release. |
| 3 | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlo. Es importante corregirlo y se le debe asignar una prioridad alta. |
| 4 | Problema muy grave: impide al usuario continuar con el uso de la herramienta. Es imperativo corregirlo antes del lanzamiento. |

*Tabla: Escala de severidad*

**Tabla resumen.** Cada fila describe qué observa el usuario y en qué pantalla.

| # | Producto | Problema | Sev. | Heurística o principio violado |
|---|----------|----------|------|--------------------------------|
| 1 | Web App | Cuando el Backend API no responde (por ejemplo, mientras el servicio de Render se reactiva), el panel muestra “La API de AgroFlet no está disponible. Inicia la Fake API (npm run server) y recarga la página”, una instrucción técnica que el usuario no puede ejecutar; el inicio de sesión atribuye la falla a la conexión del usuario. | 3 | Usability: Ayudar a reconocer, diagnosticar y recuperarse de errores |
| 2 | Web App | El formulario “Registrar envío” no permite ingresar el número de Guía de Remisión ni el teléfono de contacto en ruta (copiloto), datos que el despachador usa en cada traslado. | 3 | Usability: Coincidencia entre el sistema y el mundo real |
| 3 | Web App | El panel de ambos roles carga de inmediato el mapa interactivo con sus mosaicos, sin una vista ligera en texto, lo que consume datos móviles en zonas de baja conectividad. | 2 | Usability: Flexibilidad y eficiencia de uso |
| 4 | Web App | El inicio de sesión y el registro siguen mencionando una “Fake API” pública, aunque desde el Sprint 3 la aplicación usa el Backend API; el Backend API no crea las cuentas demo anunciadas, que solo funcionan si alguien las registró a mano. | 2 | Information Architecture: Is it credible? |
| 5 | Web App | Una insignia roja “Invalid PrimeUI License” queda fija sobre el contenido de todas las pantallas y tapa información de las tarjetas y enlaces del pie de página. | 2 | Usability: Estética y diseño minimalista |
| 6 | Web App | La Web Application se abre en inglés aunque el usuario llegue desde la Landing Page en español, y algunos campos de contraseña muestran “Enter a password” en la versión en español. | 2 | Inclusive Design: Considera la situación |
| 7 | Web App | El despachador recibe notificaciones redactadas para el comprador (“Se programó un nuevo envío para ti”) por envíos que él mismo registró, junto con avisos de cada cambio de estado que él mismo realizó. | 2 | Usability: Coincidencia entre el sistema y el mundo real |
| 8 | Landing Page | Todos los botones de acceso abren el registro o el inicio de sesión del segmento despachador; el comprador mayorista llega a una pantalla que le habla de “asignar tu flota” y no tiene un acceso propio. | 2 | Information Architecture: Is it findable? |
| 9 | Landing Page | Los planes y la sección de la App prometen funciones que el producto no ofrece (“Rastreo GPS en tiempo real”, “Notificaciones por SMS”, “Predicción de rutas con IA”, “App Móvil Intuitiva”), mientras la Web Application indica que “no es un rastreo GPS continuo”. | 2 | Usability: Consistencia y estándares |
| 10 | Landing Page | La sección principal y los testimonios presentan cifras sin fuente (“#1 en Perú”, “+500 Transportistas”, “+12,000 Envíos rastreados”, “98 % Satisfacción”, “redujimos las pérdidas post-cosecha en un 40 %”) para un producto que aún está en validación. | 2 | Information Architecture: Is it credible? |
| 11 | Landing Page | Los botones “Elegir Plan” llevan al registro de despachador sin seleccionar el plan ni explicar el siguiente paso, y “Contactar ventas” solo desplaza la página. | 2 | Usability: Consistencia y estándares |
| 12 | Landing Page | El formulario “Déjanos tus datos” guarda la información solo en el navegador del visitante; el mensaje nunca llega al equipo, aunque el Backend API ya expone el recurso de mensajes de contacto. | 2 | Information Architecture: Is it usable? |
| 13 | Web App | Los filtros del “Historial de envíos” se pierden al recargar la página o al volver a iniciar sesión. | 1 | Usability: Flexibilidad y eficiencia de uso |
| 14 | Landing Page | Los íconos de LinkedIn y GitHub del equipo y los íconos de redes del pie de página no llevan a ningún destino. | 1 | Information Architecture: Is it usable? |

*Tabla: Resumen de problemas identificados en la evaluación heurística*

**Descripción de problemas.**

**PROBLEMA #1: El mensaje de error da instrucciones técnicas al usuario**

**Severidad:** 3<br>
**Heurística violada:** Usability: Ayudar a reconocer, diagnosticar y recuperarse de errores<br>
**Producto y pantalla:** Web Application, panel de envíos e inicio de sesión.

**Problema:** el Backend API está publicado en Render, cuyo servicio se suspende tras un periodo sin uso y tarda en responder la primera solicitud. Si en ese momento el usuario abre el panel, la vista muestra “La API de AgroFlet no está disponible. Inicia la Fake API (npm run server) y recarga la página”, un texto heredado de la versión con datos simulados que pide ejecutar un comando de desarrollo. En el inicio de sesión aparece “No se pudo conectar con el servicio. Revisa tu conexión e inténtalo de nuevo”, que atribuye la falla a la conexión del usuario. Además, si el usuario recarga la página mientras el servicio no responde, la sesión se cierra y vuelve al inicio de sesión sin ningún aviso. Un despachador en carretera, que según el análisis de entrevistas trabaja con cobertura intermitente, no puede saber si el problema es suyo ni cuánto esperar.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_ErrorPanel.png" alt="Panel de envíos con el mensaje que pide iniciar la Fake API" width="800">
  <p align="center"><em>Figura. Panel de envíos con el mensaje “Inicia la Fake API (npm run server)” cuando el Backend API no responde.</em></p>
</div>

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_ErrorSignIn.png" alt="Inicio de sesión con el mensaje que atribuye la falla a la conexión del usuario" width="800">
  <p align="center"><em>Figura. Inicio de sesión con el mensaje “Revisa tu conexión” mientras el servicio está detenido.</em></p>
</div>

**Recomendación:** reemplazar el texto por uno en lenguaje sencillo, por ejemplo “El servicio de AgroFlet se está iniciando. Esto puede tardar hasta un minuto; reintentaremos automáticamente”, reintentar la solicitud de forma automática, conservar la sesión cuando la falla es de disponibilidad y no de autenticación, y mantener activo el servicio de Render (por ejemplo, con un plan sin suspensión o un health check programado).

**PROBLEMA #2: El registro de envío no incluye la Guía de Remisión ni el contacto en ruta**

**Severidad:** 3<br>
**Heurística violada:** Usability: Coincidencia entre el sistema y el mundo real<br>
**Producto y pantalla:** Web Application, rol de despachador, “Registrar envío”.

**Problema:** el formulario solicita la carga, la ruta, el comprador, el vehículo y el conductor, pero no permite registrar el número de la Guía de Remisión Remitente, que es el documento legal del traslado, ni un teléfono de contacto durante la ruta, que suele ser el del copiloto porque el conductor va manejando. Andrea Villanueva (entrevista 1, despachadores) pidió expresamente ambos campos, y el despachador debe llevar esos datos en un registro aparte. La Política de Privacidad de la Landing Page, además, afirma que la plataforma recopila las guías de remisión, aunque la aplicación no lo permite.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_RegistrarEnvio.png" alt="Formulario Registrar envío sin campos de guía de remisión ni contacto en ruta" width="800">
  <p align="center"><em>Figura. Formulario “Registrar envío”: las secciones Carga, Ruta y comprador y Recursos de transporte no incluyen la guía de remisión ni el contacto en ruta.</em></p>
</div>

**Recomendación:** agregar en la sección “Carga” un campo opcional “N.° de Guía de Remisión” (formato serie y número, por ejemplo T001-00012345) y en “Recursos de transporte” un campo “Teléfono de contacto en ruta”, mostrarlos en el detalle del envío para el comprador y exponerlos en el recurso de envíos del Backend API.

**PROBLEMA #3: El mapa se carga siempre, sin una vista ligera**

**Severidad:** 2<br>
**Heurística violada:** Usability: Flexibilidad y eficiencia de uso<br>
**Producto y pantalla:** Web Application, panel de envíos (despachador y comprador) y detalle del envío.

**Problema:** al abrir el panel, la aplicación carga de inmediato el mapa interactivo con los mosaicos de OpenStreetMap, aunque el usuario solo necesite revisar el estado o la llegada estimada de sus operaciones, que ya se muestran en la lista “Operaciones activas”. Andrea Villanueva (entrevista 1) sugirió que la plataforma ahorre consumo de datos en la vista del mapa cuando están en ruta, y el análisis de entrevistas del segmento despachador señala la pérdida de señal en zonas rurales y carreteras altoandinas.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_PanelMapa.png" alt="Panel de envíos con el mapa cargado junto a las operaciones activas" width="800">
  <p align="center"><em>Figura. Panel de envíos: el mapa ocupa la mayor parte de la pantalla y se carga al abrir la vista.</em></p>
</div>

**Recomendación:** cargar el mapa solo a pedido del usuario (botón “Ver mapa”) o cuando la conexión lo permita, mostrar primero la lista de operaciones y el historial de estados en texto, y recordar la preferencia del usuario.

**PROBLEMA #4: Los textos de acceso siguen describiendo la Fake API**

**Severidad:** 2<br>
**Heurística violada:** Information Architecture: Is it credible?<br>
**Producto y pantalla:** Web Application, inicio de sesión y registro.

**Problema:** el inicio de sesión muestra “Cuentas demo (Fake API): dispatcher@agroflet.pe o buyer@agroflet.pe · contraseña Agroflet2026”, y el registro advierte que “las cuentas se guardan en una Fake API pública”. Desde el Sprint 3 la aplicación ya no usa la Fake API sino el Backend API, que no incluye datos semilla con esas cuentas: solo funcionan si fueron registradas manualmente en la base de producción, y en una base nueva el sistema responde “El correo o la contraseña son incorrectos”. Además, la advertencia del registro ya no describe dónde se guardan los datos del usuario.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_CuentasDemo.png" alt="Inicio de sesión que rechaza las cuentas demo anunciadas en la misma pantalla" width="800">
  <p align="center"><em>Figura. Inicio de sesión sobre una base de datos nueva: las cuentas demo anunciadas son rechazadas porque el Backend API no las crea.</em></p>
</div>

**Recomendación:** retirar la mención a la Fake API de ambos textos y, si se desea mantener cuentas de demostración, crearlas mediante datos semilla del Backend API y verificarlas en cada despliegue.

**PROBLEMA #5: La insignia “Invalid PrimeUI License” tapa el contenido**

**Severidad:** 2<br>
**Heurística violada:** Usability: Estética y diseño minimalista<br>
**Producto y pantalla:** Web Application, todas las pantallas.

**Problema:** una insignia roja con el texto “Invalid PrimeUI License” queda fija en la esquina inferior derecha de todas las vistas. En el panel cubre la línea “Última actualización” de las tarjetas de operaciones activas y en el inicio de sesión se superpone a los enlaces del pie de página. El texto no tiene relación con la tarea del usuario y transmite la idea de un producto con errores. Esta observación ya había sido señalada por el docente en la revisión del TB1.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_PanelMapa.png" alt="Insignia Invalid PrimeUI License sobre la tarjeta de una operación activa" width="800">
  <p align="center"><em>Figura. La insignia “Invalid PrimeUI License” cubre la última actualización de la operación AGF-0001.</em></p>
</div>

**Recomendación:** configurar la variable `VITE_PRIME_UI_LICENSE_KEY` con una licencia válida en Vercel y en el workflow de GitHub Pages, o reemplazar los componentes que la requieren por componentes de PrimeVue que no la necesitan, y volver a capturar las evidencias del informe.

**PROBLEMA #6: La Web Application no conserva el idioma de la Landing Page**

**Severidad:** 2<br>
**Heurística violada:** Inclusive Design: Considera la situación<br>
**Producto y pantalla:** Web Application, inicio de sesión, registro y configuración.

**Problema:** un usuario que navega la Landing Page en español y pulsa “Iniciar Sesión” o “Registrarse” llega a la Web Application en inglés, su idioma predeterminado, y debe cambiar el idioma manualmente. Todos los participantes de las entrevistas de validación son usuarios peruanos hispanohablantes. Además, en la versión en español los campos de contraseña del inicio de sesión y de “Cambiar contraseña” muestran el texto de ayuda “Enter a password” en inglés.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_SignInEN.png" alt="Inicio de sesión en inglés al llegar desde la Landing Page en español" width="800">
  <p align="center"><em>Figura. Inicio de sesión en inglés al abrir el enlace de la Landing Page en español.</em></p>
</div>

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_Perfil.png" alt="Perfil y preferencias en español con campos de contraseña en inglés" width="800">
  <p align="center"><em>Figura. “Perfil y preferencias”: los campos “Contraseña actual” y “Confirmar contraseña” muestran “Enter a password”.</em></p>
</div>

**Recomendación:** enviar el idioma elegido en la Landing Page como parámetro al abrir la Web Application (por ejemplo, `?lang=es`) o usar el idioma del navegador como valor inicial, y traducir el texto de ayuda de todos los campos de contraseña.

**PROBLEMA #7: Notificaciones con un destinatario equivocado**

**Severidad:** 2<br>
**Heurística violada:** Usability: Coincidencia entre el sistema y el mundo real<br>
**Producto y pantalla:** Web Application, rol de despachador, “Notificaciones”.

**Problema:** cuando el despachador registra un envío, recibe la notificación “Se programó un nuevo envío para ti”, redactada para el comprador. También recibe un aviso por cada cambio de estado que él mismo realiza (“El estado cambió de Programado a En tránsito”). En la prueba, tras registrar tres envíos y reportar una incidencia, el despachador tenía siete notificaciones nuevas sobre sus propias acciones, entre las que el aviso relevante de la incidencia pierde visibilidad.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_Notificaciones.png" alt="Notificaciones del despachador con mensajes dirigidos al comprador" width="800">
  <p align="center"><em>Figura. Notificaciones del despachador: “Se programó un nuevo envío para ti” y avisos de cambios realizados por el propio usuario.</em></p>
</div>

**Recomendación:** generar las notificaciones según el rol del destinatario, por ejemplo “Registraste el envío AGF-0002 para Luis Paredes” para el despachador, y no notificar al usuario las acciones que él mismo realizó, salvo las incidencias.

**PROBLEMA #8: El comprador mayorista no tiene un acceso propio desde la Landing Page**

**Severidad:** 2<br>
**Heurística violada:** Information Architecture: Is it findable?<br>
**Producto y pantalla:** Landing Page, encabezado y sección principal; Web Application, inicio de sesión.

**Problema:** los botones “Iniciar Sesión”, “Registrarse” y “Empieza ahora” abren siempre la Web Application con el segmento despachador. Un comprador mayorista llega a una pantalla titulada “Despachadores y acopiadores” que le propone “programar envíos, asignar tu flota y reportar incidencias”, tareas que no le corresponden. Los enlaces, además, llevan a la copia de la Web Application en GitHub Pages, cuyas rutas internas responden con un estado HTTP 404 aunque la pantalla se muestre, en lugar de la publicación en Vercel.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_Landing_Hero.png" alt="Sección principal de la Landing Page con un solo botón de acceso" width="800">
  <p align="center"><em>Figura. Sección principal de la Landing Page: “Empieza ahora”, “Iniciar Sesión” y “Registrarse” llevan al segmento despachador.</em></p>
</div>

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_SignInES.png" alt="Inicio de sesión del segmento despachadores y acopiadores" width="800">
  <p align="center"><em>Figura. Pantalla a la que llega cualquier visitante, incluido el comprador mayorista.</em></p>
</div>

**Recomendación:** ofrecer dos accesos diferenciados en la Landing Page (“Soy despachador” y “Soy comprador mayorista”) que abran el inicio de sesión con `segment=buyer` o `segment=dispatcher`, y apuntar los enlaces a la publicación principal en Vercel.

**PROBLEMA #9: La Landing Page promete funciones que el producto no ofrece**

**Severidad:** 2<br>
**Heurística violada:** Usability: Consistencia y estándares<br>
**Producto y pantalla:** Landing Page, secciones “Elige tu Plan Ideal” y “La App que transforma la logística agrícola”.

**Problema:** los planes incluyen “Rastreo GPS en tiempo real”, “Notificaciones por SMS” y “Predicción de rutas con IA”, y la sección de la App anuncia una “App Móvil Intuitiva”. En la Web Application las posiciones se registran de forma manual, las notificaciones solo se ven dentro de la aplicación y el propio mapa aclara que “no es un rastreo GPS continuo”. El usuario que elige un plan por esas funciones no las encuentra al ingresar.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_Landing_Planes.png" alt="Planes de suscripción con funciones de rastreo GPS, SMS e IA" width="800">
  <p align="center"><em>Figura. Planes Básico, Estándar y Profesional con funciones que aún no forman parte del producto.</em></p>
</div>

**Recomendación:** describir las funciones con el vocabulario de la aplicación (“Seguimiento con posiciones reportadas”, “Alertas de incidencias dentro de la plataforma”) y marcar como “Próximamente” las que estén planificadas.

**PROBLEMA #10: Cifras y testimonios sin respaldo**

**Severidad:** 2<br>
**Heurística violada:** Information Architecture: Is it credible?<br>
**Producto y pantalla:** Landing Page, sección principal y sección “Lo que dicen nuestros usuarios”.

**Problema:** la sección principal se presenta como “Plataforma de trazabilidad agrícola #1 en Perú” y muestra los contadores “+500 Transportistas”, “+12,000 Envíos rastreados” y “98 % Satisfacción”. Los testimonios afirman resultados como “redujimos las pérdidas post-cosecha en un 40 %” y uno de ellos usa el nombre de Carlos Mendoza, el User Persona del segmento despachador. Las propias conclusiones del informe indican que aún no es posible atribuir a AgroFlet una reducción de mermas, por lo que estas cifras pueden reducir la confianza de un comprador formal que las verifique.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_Landing_Testimonios.png" alt="Testimonios con resultados cuantitativos sin fuente" width="800">
  <p align="center"><em>Figura. Sección de testimonios con resultados cuantitativos sin fuente.</em></p>
</div>

**Recomendación:** reemplazar las cifras por características verificables (por ejemplo, “ETA recalculado al reportar una incidencia” o “Historial de cada operación”) y sustituir los testimonios por citas reales de las entrevistas de validación, con el consentimiento de los participantes.

**PROBLEMA #11: Los botones de planes no seleccionan un plan**

**Severidad:** 2<br>
**Heurística violada:** Usability: Consistencia y estándares<br>
**Producto y pantalla:** Landing Page, sección “Elige tu Plan Ideal”.

**Problema:** los dos botones “Elegir Plan” llevan al formulario de registro de despachador, igual que “Empieza ahora”, sin indicar qué plan se eligió ni cómo se contrata. El botón “Contactar ventas” del plan Profesional solo desplaza la página hasta el formulario de contacto. El usuario espera elegir un plan o ver el siguiente paso para contratarlo.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_Landing_Planes.png" alt="Botones Elegir Plan y Contactar ventas" width="800">
  <p align="center"><em>Figura. Botones “Elegir Plan” y “Contactar ventas” de la sección de planes.</em></p>
</div>

**Recomendación:** mientras no exista contratación, cambiar el texto a “Probar AgroFlet” o mostrar un mensaje con el plan elegido y los próximos pasos, y precargar el tipo de usuario “Otro” y el plan en el formulario de contacto al pulsar “Contactar ventas”.

**PROBLEMA #12: El formulario de contacto no envía el mensaje**

**Severidad:** 2<br>
**Heurística violada:** Information Architecture: Is it usable?<br>
**Producto y pantalla:** Landing Page, sección “Déjanos tus datos”.

**Problema:** la sección invita a contar “cómo podemos ayudarte con AgroFlet”, pero el aviso del formulario indica que los datos “se guardan únicamente en este navegador” y “no se envían al equipo de AgroFlet”. El visitante completa cinco campos sin que su consulta llegue a nadie, aunque el Backend API ya expone el endpoint `POST /api/v1/contact-messages` para recibir estos mensajes.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_Landing_Contacto.png" alt="Formulario de contacto con el aviso de guardado local" width="800">
  <p align="center"><em>Figura. Formulario “Déjanos tus datos” con el aviso de que los datos no se envían al equipo.</em></p>
</div>

**Recomendación:** enviar el formulario al endpoint `POST /api/v1/contact-messages`, mostrar una confirmación con el plazo de respuesta y retirar el aviso de guardado local.

**PROBLEMA #13: Los filtros del historial no se conservan**

**Severidad:** 1<br>
**Heurística violada:** Usability: Flexibilidad y eficiencia de uso<br>
**Producto y pantalla:** Web Application, “Historial de envíos”.

**Problema:** los filtros aplicados se mantienen al abrir el detalle de un envío y regresar, pero se pierden al recargar la página o al iniciar sesión nuevamente, y la dirección de la página no los incluye. Farit Santoyo (entrevista 2, compradores) sugirió que los filtros del historial mantengan sus parámetros al salir y volver a la pantalla, para repetir sus auditorías semanales de recepciones.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_FiltrosAplicados.png" alt="Historial de envíos con un filtro aplicado" width="800">
  <p align="center"><em>Figura. Historial de envíos con el filtro “AGF-0001” aplicado.</em></p>
</div>

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_FiltrosRecarga.png" alt="Historial de envíos sin filtros después de recargar" width="800">
  <p align="center"><em>Figura. La misma vista después de recargar: los filtros vuelven a sus valores iniciales.</em></p>
</div>

**Recomendación:** guardar los filtros en los parámetros de la dirección (por ejemplo, `?status=delivered&from=2026-11-23`) y en el almacenamiento local del navegador.

**PROBLEMA #14: Enlaces sin destino en la Landing Page**

**Severidad:** 1<br>
**Heurística violada:** Information Architecture: Is it usable?<br>
**Producto y pantalla:** Landing Page, sección “El equipo detrás de AgroFlet” y pie de página.

**Problema:** los íconos de LinkedIn y GitHub de cada integrante del equipo y los cuatro íconos de redes del pie de página apuntan a “#”, por lo que al pulsarlos no ocurre nada.

<div align="center">
  <img src="assets/images/Cap5_Heuristica_Landing_Equipo.png" alt="Tarjetas del equipo con íconos de LinkedIn y GitHub" width="800">
  <p align="center"><em>Figura. Tarjetas del equipo con íconos de LinkedIn y GitHub sin destino.</em></p>
</div>

<div align="center">
  <img src="assets/images/Cap5_Heuristica_Landing_Footer.png" alt="Pie de página con íconos de redes sociales" width="800">
  <p align="center"><em>Figura. Pie de página con íconos de redes sociales sin destino.</em></p>
</div>

**Recomendación:** enlazar los íconos a los perfiles reales de los integrantes y a las cuentas del producto, o retirarlos.

**Aspectos valorados positivamente.** Los participantes de ambos segmentos comprendieron la propuesta de valor desde la Landing Page y calificaron la navegación de la Web Application como ágil e intuitiva. Andrea Villanueva completó los flujos de registro de unidades, conductores, fletes e incidencias; Carmen Lara valoró la asignación de vehículos y conductores para coordinar varios despachos en un mismo día, y Ariel León y Farit Santoyo consideraron clara la consulta de la ruta, la llegada estimada y las alertas, incluso desde el celular. Durante la inspección se comprobó que la observación de la evaluación anterior sobre la confirmación de incidencias ya fue atendida: al registrar una incidencia, la aplicación muestra “La llegada estimada se actualizó y se notificó a los participantes” y el detalle del envío indica cuántos minutos de retraso incluye el ETA. Los problemas de severidad 3 (problemas 1 y 2) se priorizarán en el Sprint 4, junto con la retirada de los textos de la Fake API (problema 4) y la licencia de PrimeUI (problema 5).

<div align="center">
  <img src="assets/images/Cap5_Heuristica_App_Incidencia.png" alt="Diálogo Registrar incidencia del detalle de un envío" width="800">
  <p align="center"><em>Figura. Diálogo “Registrar incidencia”, que recalcula la llegada estimada y notifica a los participantes.</em></p>
</div>



---

## 5.4. Video About-the-Product

El Video About-the-Product comunica en menos de dos minutos la propuesta de valor de AgroFlet. Está dirigido a los visitantes del Landing Page y a los usuarios potenciales del sector agrologístico peruano: despachadores de carga y compradores de mercados mayoristas. Su objetivo es que el espectador entienda el problema, reconozca la solución y sepa cómo empezar a usarla.

| Escena | Tiempo | Contenido |
|:--|:--:|:--|
| **1. Problema y contexto** | 0:00 – 0:23 | Apertura con el logotipo de AgroFlet. Se expone la falta de visibilidad en el transporte agrícola y su impacto en pérdidas de producto y sobrecostos por tiempos muertos. |
| **2. Propuesta de solución** | 0:23 – 0:38 | El equipo NexaWeb presenta AgroFlet como plataforma de control y trazabilidad logística que conecta el campo con los mercados mayoristas, apoyándose en la propuesta de valor del Landing Page. |
| **3a. Recorrido del despachador** | 0:38 – 0:54 | Gestión de flota, centro de alertas y detalle de la operación AGF-0001, con las acciones de iniciar traslado, reportar incidencia y confirmar entrega. |
| **3b. Recorrido del comprador** | 0:54 – 1:18 | Panel de envíos, mapa con ruta prevista y posiciones reportadas, historial de la operación y avisos con ETA actualizada. |
| **4. Modelo comercial y CTA** | 1:18 – 1:45 | Planes de suscripción propuestos, acceso a la plataforma según segmento y cierre con la identidad visual de la marca. |

**Recursos de producción:** narración en off, música instrumental de fondo, capturas reales del Landing Page y de la Web Application, y una línea gráfica alineada con la identidad visual de AgroFlet.

**Duración:** 1 minuto y 45 segundos.

<p align="center">
  <img src="assets/images/portada_AgroFlet.png" alt="Portada del Video About-the-Product de AgroFlet" width="80%">
</p>
<p align="center"><em>Figura: Portada del Video About-the-Product de AgroFlet.</em></p>

**URL Microsoft Stream:** [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d920_upc_edu_pe/IQAzPubjd0OxQIOGsUXuLPs0AVgsUnHaVHfWITgMawNloxU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=gIJKaV)

**URL YouTube:** [Ver video](https://youtu.be/zOblLChW__c)

**Acciones de mejora continua derivadas de la evaluación de TB1 (seguimiento para AV2)**

| Criterio observado | Corrección documental incorporada | Verificación que aún requiere evidencia externa |
| :--- | :--- | :--- |
| Sprint Backlog: `Sprint 2 Velocity` sin consolidar | Se explicita una velocidad documentada de **84 SP**, correspondiente a 28 User Stories finalizadas según el backlog. | Confirmar el cierre del Sprint Board y conservar evidencia de su estado. |
| Software Deployment Configuration: hosting de C# sin concreción | Se establece una **alternativa técnica propuesta** (Azure App Service + Azure Database for MySQL), con criterios de selección, configuración y pruebas de aceptación. | Obtener aprobación del equipo, desplegar realmente el API y registrar URL, capturas y pruebas de su funcionamiento. |
| Calidad visual de las capturas | Se identifica la variable de licencia PrimeUI y se enumeran las siete vistas afectadas. | Regularizar la licencia, configurar los entornos, recompilar, comprobar y reemplazar las capturas de AV2. |
| Nomenclatura de la presentación | Se incorpora la regla de una sola extensión para PowerPoint y un PDF equivalente. | Verificar el nombre real al adjuntar la presentación, por ejemplo `upc-pre-202620-1asi0730-<NRC>-agroflet-keynote-av2.pptx`. |

Estas medidas responden a la retroalimentación del docente sin alterar las evidencias históricas del Sprint 2 ni atribuir avances de implementación no verificados.
