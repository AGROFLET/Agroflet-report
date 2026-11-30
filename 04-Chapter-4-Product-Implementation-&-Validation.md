# Capítulo IV: Product Design

## 4.1. Style Guidelines

El sistema de diseño de AgroFlet se fundamenta en principios de claridad, confianza y accesibilidad universal. Dado que la plataforma será utilizada por actores con diversos niveles de alfabetización digital, desde coordinadores logísticos en oficinas hasta usuarios en zonas rurales, la interfaz prioriza la legibilidad, la intuición y la consistencia visual en todos los puntos de contacto. El diseño comunica con precisión el estado de las operaciones, evitando presentar las estimaciones o posiciones reportadas como datos de seguimiento continuo.

### 4.1.1. General Style Guidelines

La identidad visual de AgroFlet se fundamenta en los elementos conceptuales del logotipo oficial, que fusiona un pin de geolocalización, una hoja representativa del sector agrícola y un circuito de ruta logística. El tono de comunicación es profesional, directo y resolutivo, diseñado para transmitir confianza B2B en el ecosistema logístico.

**4.1.1.1. Branding**

El branding se diseñó para transmitir confianza corporativa y eficiencia operativa en el sector de la logística agroalimentaria. Los tres elementos conceptuales del isotipo —pin de ubicación, hoja y carretera en forma de circuito— representan la trazabilidad, el origen agrícola de la carga y la digitalización del transporte terrestre. El verde representa la frescura de los alimentos perecibles y la sostenibilidad; el azul marino corporativo, la seguridad y formalidad B2B; los detalles naranjas dinamizan la ruta. El nombre del producto se divide cromáticamente en «Agro» y «Flet» para facilitar su lectura y asociación con el modelo de negocio.

<p align="center">
  <img src="assets/images/LogoOfi.png" alt="Logotipo oficial de AgroFlet" title="Logotipo oficial de AgroFlet" width="600">
</p>
<p align="center"><em>Identidad gráfica de AgroFlet.</em></p>

**4.1.1.2. Typography**

La tipografía de AgroFlet se define para mantener una interfaz clara, profesional y legible en contextos donde los usuarios consultan y gestionan información de transporte agrícola de manera rápida. La familia tipográfica principal es Inter, seleccionada por su legibilidad en interfaces digitales y su versatilidad para establecer niveles de jerarquía visual. Su uso se mantiene de manera consistente tanto en la Web Application como en los componentes informativos asociados a AgroFlet.

Se emplean diferentes pesos de Inter para distinguir títulos, encabezados, textos principales, información auxiliar y etiquetas, sin recurrir a una cantidad excesiva de estilos.

| Elemento | Familia y peso | Tamaño |
| :--- | :--- | :--- |
| Page Title / H1 | Inter Bold | 32 px |
| Section Heading / H2 | Inter SemiBold | 24 px |
| Subheading / H3 | Inter SemiBold | 20 px |
| Body Text | Inter Regular | 16 px |
| Small / Auxiliary Text | Inter Regular | 14 px |
| Labels / Caption | Inter Regular | 12 px |

El interlineado se establece aproximadamente entre 1.3 y 1.5 veces el tamaño de la fuente. Esta configuración permite separar títulos, datos de envíos, estados, formularios y mensajes del sistema. Por ejemplo, el título de una operación utiliza una jerarquía mayor, mientras que información complementaria como «Última actualización: 09:30» utiliza un tamaño menor sin perder legibilidad.

<p align="center">
  <img src="assets/images/Thypografía-Agroflet.jpeg" alt="Sistema tipográfico" title="Sistema tipográfico" width="1500">
</p>
<p align="center"><em>Nota. Sistema tipográfico utilizado en la identidad visual de AgroFlet.</em></p>

**4.1.1.3. Paleta de Colores**

La paleta combina colores de identidad con tonos estructurales, superficies neutras y colores semánticos que permiten distinguir acciones, estados e información. El Primary Green representa el sector agrícola y la sostenibilidad. El Action Green se utiliza en botones principales por su mayor contraste; el Navy transmite confianza, estabilidad y profesionalismo; el Accent Orange reserva el énfasis para situaciones que requieren atención sin representar necesariamente un error.

| Color | Código | Aplicación |
| :--- | :--- | :--- |
| Primary Green | `#27AE60` | Identidad de marca e iconografía destacada. |
| Action Green | `#176B3A` | Botones y acciones principales. |
| Navy | `#0B3B60` | Navegación, encabezados y estructura. |
| Accent Orange | `#F39C12` | Énfasis e indicadores. |
| White | `#FFFFFF` | Fondo principal. |
| Background Light | `#F8F9FA` | Superficies, tarjetas y formularios. |
| Blue Tint | `#EAF4FF` | Secciones informativas. |
| Success Green | `#059669` | Procesos completados. |
| Warning Orange | `#F59E0B` | Advertencias. |
| Error Red | `#D32F2F` | Errores, cancelaciones o incidencias críticas. |

El color no constituye el único mecanismo para comunicar un estado. Los indicadores se complementan con texto, iconografía y etiquetas, permitiendo interpretar su significado incluso cuando el usuario no distingue determinados colores. Por ejemplo, un envío en tránsito se identifica mediante icono y texto «En tránsito», no únicamente mediante un indicador verde. Se aplica el mismo criterio a las rutas del mapa, mensajes de error y notificaciones.

<p align="center">
  <img src="assets/images/cOLORS-Agroflet.jpeg" alt="Paleta de colores" title="Paleta de colores" width="1500">
</p>
<p align="center"><em>Nota. Sistema cromático utilizado en la identidad visual de AgroFlet.</em></p>

**4.1.1.4. Spacing**

El sistema de espaciado se basa en una cuadrícula de 4 píxeles, con valores derivados para mantener consistencia entre componentes. Esta escala facilita la organización de tarjetas de envíos, formularios de registro, información del vehículo y conductor, incidencias y estados de transporte.

| Espaciado | Uso |
| :--- | :--- |
| 4 px | Separación mínima, icono y etiqueta. |
| 8 px | Elementos estrechamente relacionados. |
| 12 px | Componentes pequeños. |
| 16 px | Separación interna de tarjetas y formularios. |
| 24 px | Tarjetas y subsecciones. |
| 32 px | Bloques principales. |

La aplicación de esta escala evita la saturación visual y facilita una experiencia predecible entre las diferentes vistas, especialmente cuando el usuario debe revisar una cantidad considerable de información operativa.

<p align="center">
  <img src="assets/images/spacing-Agroflet.jpeg" alt="Sistema de espaciado" title="Sistema de espaciado" width="1500">
</p>
<p align="center"><em>Nota. Sistema de espaciado utilizado en la interfaz de AgroFlet.</em></p>

**4.1.1.5. Iconography**

La iconografía sigue un estilo simple, lineal, reconocible y consistente. Los iconos sirven como apoyo visual a la navegación, acciones, formularios, estados y procesos relacionados con la coordinación del transporte agrícola. Se priorizan las funciones Dashboard, Envíos, Vehículos, Conductores, Notificaciones, Buscar, Registrar envío, Rutas, Configuración y Perfil.

Los iconos de acciones principales pueden utilizar los tonos verdes de AgroFlet, mientras que los secundarios emplean colores neutros o Navy (`#0B3B60`). Los estados críticos pueden utilizar Error Red (`#D32F2F`) y las advertencias Accent Orange (`#F39C12`). Las acciones que puedan resultar ambiguas incorporan una etiqueta descriptiva, por ejemplo «Registrar envío», «Notificaciones» o «Ver detalles». Los controles representados únicamente por iconos dispondrán de nombre accesible y estado de foco.

<p align="center">
  <img src="assets/images/Iconografíaaa-Agroflet.jpeg" alt="Sistema de iconografía" title="Sistema de iconografía" width="1200">
</p>
<p align="center"><em>Nota. Sistema de iconografía utilizado en la interfaz de AgroFlet.</em></p>

**4.1.1.6. Tone of Communication and Applied Language**

El tono de comunicación es claro, profesional, respetuoso y orientado a la acción, priorizando la precisión sobre la certeza absoluta. Se evitan tecnicismos innecesarios y expresiones absolutas cuando solo se cuenta con datos estimados o reportados previamente.

- Se utilizan términos precisos como «Ruta planificada», «Posición reportada» y «Llegada estimada».
- Los mensajes de error describen el problema y la acción posible, por ejemplo «Ubicación no disponible. Última actualización: 09:30».
- La interfaz se diseña en inglés (`en_US`, idioma inicial requerido) y español latinoamericano (`es_419`), conservando una terminología uniforme. El contenido escrito por el usuario no se traduce automáticamente.
- Las acciones «Registrar envío», «Iniciar traslado», «Registrar incidencia» y «Ver detalles» mantienen su significado en todos los recorridos.

El lenguaje evita afirmar que un comprador recibió una notificación si solamente se ha registrado una incidencia; el mensaje diferencia el resultado confirmado por el servicio de una entrega de aviso todavía no comprobada.

<p align="center">
  <img src="assets/images/Tono-Comunicacion-Agroflet.jpeg" alt="Tono de comunicación" title="Tono de comunicación" width="1500">
</p>
<p align="center"><em>Nota. Tono de comunicación y lenguaje aplicado en la interfaz de AgroFlet.</em></p>

### 4.1.2. Web Style Guidelines

AgroFlet adopta una línea gráfica moderna, profesional y funcional, centrada en la eficiencia operativa y la claridad de la información logística. La jerarquía visual combina Inter, tamaños diferenciados, colores de alto contraste y agrupación mediante tarjetas de bordes suaves y sombras sutiles. Los controles toman como referencia Material Design y los componentes implementados mediante Vue 3 y PrimeVue, conservando estados normal, hover, foco, activo y deshabilitado.

La interfaz se diseña de manera responsive: en escritorio, el mapa y el listado pueden compartir el área principal; en navegador móvil, el resumen de estado, ETA e incidencias precede al mapa para conservar la legibilidad. El diseño inclusivo exige etiquetas visibles en formularios, navegación por teclado, foco perceptible, errores asociados con los campos correspondientes y controles distinguibles sin depender del color. Los atributos ARIA y su comportamiento se comprueban en el producto implementado, no únicamente mediante imágenes de Figma. La adaptación corresponde a una Web Application responsive; no se presupone una aplicación móvil nativa ni una PWA con capacidad offline.

## 4.2. Information Architecture

### 4.2.1. Organization Systems

La plataforma utiliza una organización visual jerárquica con elementos secuenciales. Las categorías principales, como Dashboard, Flota, Historial de Operaciones y Configuración, agrupan contenidos y acciones relacionadas. En procesos como el registro de una unidad de transporte o de una incidencia, la información se organiza en secuencias orientadas a la tarea, permitiendo corregir datos antes de confirmar. La estructura se diferencia por rol de acuerdo con los User Personas y la User Task Matrix del Capítulo II.

<p align="center">
  <img src="assets/images/arquitectura de landing agroflett.jpeg" alt="Arquitectura de información de la Landing Page" title="Arquitectura de información de la Landing Page" width="600">
</p>
<p align="center"><em>Nota. Diagrama de organización de información de la Landing Page.</em></p>

**Acceso al diagrama de la Arquitectura de Información (Miro):** [Ver diagrama](https://miro.com/app/board/uXjVHpjtvic=/?share_link_id=251750996606)

### 4.2.2. Labeling Systems

El sistema de rotulación establece equivalencias entre inglés y español latinoamericano. El inglés se define como idioma inicial de diseño, mientras que la preferencia explícita del usuario se conserva. Esta decisión constituye un requisito de US23 y US30 y debe comprobarse en los productos publicados.

| Inglés (en_US) | Español latinoamericano (es_419) | Propósito |
| :--- | :--- | :--- |
| Home | Inicio | Presentar la propuesta de valor. |
| About Us | Nosotros | Describir el equipo, misión y visión. |
| Services / Features | Servicios / Funcionalidades | Explicar coordinación, gestión de flotas y seguimiento. |
| Shipments | Envíos | Consultar o gestionar operaciones autorizadas. |
| Fleet | Flota | Agrupar recursos de transporte. |
| Vehicles | Vehículos | Gestionar unidades, capacidad y disponibilidad. |
| Drivers | Conductores | Gestionar conductores y disponibilidad. |
| Plans | Planes | Presentar modalidades de uso y condiciones. |
| Dispatcher | Despachador | Identificar el segmento encargado de gestionar operaciones. |
| Buyer | Comprador | Identificar el segmento que consulta envíos asociados. |
| Contact Us | Contacto | Canales de contacto y consultas. |
| Sign Up | Registrarse | Crear una cuenta según el rol. |
| Sign In | Iniciar sesión | Acceder a una cuenta registrada. |
| Dashboard | Panel principal | Consultar operaciones y estados. |
| History | Historial | Buscar y filtrar operaciones. |
| Notifications | Notificaciones | Consultar y marcar avisos como leídos. |
| Settings | Configuración | Administrar perfil, contraseña e idioma. |
| Terms of Service | Términos del servicio | Consultar condiciones. |
| Planned Route | Ruta planificada | Recorrido previsto, no posición real. |
| Reported Position | Posición reportada | Última ubicación con fecha y fuente. |
| Estimated Arrival | Llegada estimada | Fecha y hora estimadas de recepción. |

La máquina de estados utiliza identificadores de dominio estables, independientes del idioma de la interfaz.

| Estado de dominio | en_US | es_419 |
| :--- | :--- | :--- |
| `planned` | Planned | Programado |
| `in_transit` | In transit | En tránsito |
| `delivered` | Delivered | Entregado |
| `cancelled` | Cancelled | Cancelado |
| `available` | Available | Disponible |
| `reserved` | Reserved | Reservado |
| `in_route` | On route | En ruta |
| `under_maintenance` | Under maintenance | En mantenimiento |

### 4.2.3. SEO Tags and Meta Tags

Los SEO Tags y Meta Tags se definen para describir correctamente las páginas públicas y proporcionar información clara al navegador y a los motores de búsqueda. En la Landing Page se priorizan términos relacionados con logística agrícola, transporte, coordinación de envíos y seguimiento de operaciones. Las vistas privadas requieren autenticación y no se orientan al posicionamiento público. La siguiente tabla conserva la propuesta de metadatos del diseño.

| Página | Title | Description | Keywords | Author |
| :--- | :--- | :--- | :--- | :--- |
| Landing Page | AgroFlet \| Coordinación de transporte agrícola | Coordina envíos agrícolas, consulta incidencias y revisa información de tus operaciones logísticas. | logística agrícola, transporte agrícola, envíos, AgroFlet | AgroFlet Development Team |
| Login / Registro | Accede a AgroFlet \| Iniciar sesión o registrarse | Inicia sesión o crea una cuenta para gestionar y consultar operaciones según tu rol. | AgroFlet, registro, despachador, comprador | AgroFlet Development Team |
| Dashboard | Dashboard \| AgroFlet | Consulta operaciones activas, estados, incidencias y últimas actualizaciones. | dashboard, envíos, seguimiento | AgroFlet Development Team |
| Envíos | Envíos \| AgroFlet | Consulta y administra las operaciones de transporte asociadas a tu cuenta. | envíos agrícolas, operaciones, logística | AgroFlet Development Team |
| Historial | Historial de envíos \| AgroFlet | Busca operaciones mediante filtros de fecha, estado, producto y destino. | historial de envíos, incidencias, logística | AgroFlet Development Team |
| Configuración | Configuración \| AgroFlet | Administra perfil, contraseña y preferencias de idioma. | perfil, configuración, AgroFlet | AgroFlet Development Team |

El atributo `lang` debe reflejar el idioma seleccionado (`en` o `es-419`) y `viewport` permite una presentación adaptable. Los títulos y descripciones públicas se localizan conforme al idioma. Para las vistas privadas se contempla evitar la indexación pública, sin sustituir la autenticación y autorización del servidor. Los metadatos anteriores son especificaciones de diseño; su presencia efectiva se verifica en la versión publicada.

### 4.2.4. Searching Systems

AgroFlet incorpora mecanismos de búsqueda y filtrado para localizar operaciones sin recorrer manualmente grandes cantidades de registros. Los criterios dependen del contexto y del rol; la búsqueda se limita a las operaciones autorizadas.

#### Searching System para operaciones

| Criterio | Descripción |
| :--- | :--- |
| Código de envío | Localiza una operación por su código o identificador. |
| Placa del vehículo | Localiza operaciones relacionadas con una unidad. |
| Destino | Se utiliza como criterio de filtrado por ubicación de destino. |

Los resultados muestran código, carga, origen, destino, estado, ETA y última actualización. Cuando no existen coincidencias, la interfaz presenta un estado vacío sin confundirlo con un error del servicio. No se ofrecen búsquedas globales por DNI para compradores.

#### Searching System mediante filtros

| Filtro | Descripción |
| :--- | :--- |
| Fecha | Rango inicial y final; una fecha inicial posterior a la final es inválida. |
| Estado | Programado, En tránsito, Entregado o Cancelado. |
| Producto / Tipo de carga | Limita los resultados a una categoría de carga. |
| Destino | Limita los resultados a una ubicación. |

Los filtros pueden combinarse para obtener operaciones autorizadas que satisfagan todos los criterios. Se muestran los filtros activos y la acción «Limpiar filtros». Al volver del detalle, se busca preservar los criterios aplicados; la persistencia de filtros se registra como oportunidad de mejora en la validación cuando no esté acreditada.

#### Searching System para el Despachador

El Despachador consulta operaciones dentro de su ámbito de gestión, revisa viajes anteriores y localiza envíos por código o placa, según US15 y US16.

#### Searching System para el Comprador

El Comprador utiliza los mecanismos de consulta únicamente sobre los envíos asociados a su cuenta. La separación de permisos no depende de ocultar elementos en la interfaz: el servicio RESTful debe autorizar las solicitudes.

### 4.2.5. Navigation Systems

El sistema de navegación se divide entre la Landing Page y la Web Application, con opciones diferenciadas según el rol.

#### Navigation System de la Landing Page

| Nombre | Descripción |
| :--- | :--- |
| Inicio / Home | Propuesta principal. |
| Funcionalidades / Features | Operaciones, incidencias, mapas, historial y avisos. |
| Planes / Plans | Modalidades de uso. |
| Videos | About-the-Product y About-the-Team. |
| Contacto / Contact | Formulario y canales de comunicación. |
| Términos / Terms | Alcance y condiciones del servicio. |
| Iniciar sesión / Sign In | Acceso a cuenta registrada. |
| Registrarse / Sign Up | Creación de cuenta. |

La Landing Page incorpora llamados a la acción diferenciados para Despachador y Comprador. El diseño de US34 dirige al flujo correspondiente en la Web Application; la selección orienta el acceso inicial, pero no concede permisos ni reemplaza la autenticación. La navegación y la recepción efectiva del formulario de contacto se comprueban en el Capítulo V.

#### Navigation System para el Despachador

| Nombre | Descripción |
| :--- | :--- |
| Dashboard | Resumen de operaciones y datos que requieren atención. |
| Envíos / Shipments | Registro, consulta y gestión de operaciones. |
| Vehículos / Vehicles | Registro, consulta y actualización de unidades. |
| Conductores / Drivers | Registro y consulta de disponibilidad. |
| Notificaciones / Notifications | Avisos asociados a operaciones. |
| Configuración / Settings | Perfil, contraseña e idioma. |

Dentro de cada operación se presentan acciones contextuales: Iniciar traslado, Registrar incidencia, Registrar posición, Marcar como entregada, Cancelar operación y Ver detalles. Su visibilidad depende del estado y de la autorización; no se ofrecen acciones de modificación sobre una operación terminal.

#### Navigation System para el Comprador

| Nombre | Descripción |
| :--- | :--- |
| Envíos por recibir / Incoming Shipments | Operaciones activas asociadas a su cuenta. |
| Detalle del envío / Shipment Details | Datos autorizados de la operación. |
| Historial / History | Operaciones anteriores y búsqueda. |
| Notificaciones / Notifications | Avisos por incidencias y cambios de estado. |
| Configuración / Settings | Perfil, contraseña e idioma. |

El comprador consulta estado, origen, destino, ETA, ruta planificada, posiciones reportadas, incidencias e historial. No registra vehículos, conductores, envíos, posiciones ni incidencias; tampoco modifica el estado logístico de una operación. Puede comprobar la entrega registrada por el despachador.

#### Navigation System del detalle de una operación

| Nombre | Descripción |
| :--- | :--- |
| Resumen / Summary | Datos de carga, estado, fechas, origen y destino. |
| Ruta planificada / Planned Route | Recorrido previsto. |
| Posiciones reportadas / Reported Positions | Fecha, fuente y coordenadas reportadas. |
| Incidencias / Incidents | Eventos asociados y efecto sobre la llegada estimada. |
| Historial de estados / Status History | Cambios de estado, orden cronológico. |

La navegación contextual mantiene una opción de retorno al listado o historial. Las posiciones reportadas no se confunden con telemetría GPS continua. Las rutas de referencia de la Web Application se documentan en el [router de Vue](https://github.com/AGROFLET/Agroflet-frontend-application/blob/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6/src/router.js): `/dashboard`, `/shipments`, `/fleet`, `/notifications`, `/iam`, `/terms` y `/about`. El guard de navegación y las reglas de autorización complementan la propuesta de arquitectura de información.

## 4.3. Landing Page UI Design

### 4.3.1. Landing Page Wireframe

El wireframe establece la estructura de la página en escala de grises. Se prioriza la propuesta de valor en la sección Hero, seguida de los beneficios, planes y formulario de contacto. Los diseños Desktop y Mobile elaborados en Figma permiten revisar jerarquía, navegación, adaptación y acceso a las acciones antes de definir el estilo visual. La cobertura de US24–US30, US33 y US34 se completa con la matriz de trazabilidad de la sección 4.4.1.

### Wireframes Desktop de la Landing Page

**Landing Wireframe Desktop 1**

![Landing Wireframe Desktop 1](assets/images/Landing_Desktop1.png)

**Landing Wireframe Desktop 2**

![Landing Wireframe Desktop 2](assets/images/Landing_Desktop2.png)

**Landing Wireframe Desktop 3**

![Landing Wireframe Desktop 3](assets/images/Landing_Desktop3.png)

**Landing Wireframe Desktop 4**

![Landing Wireframe Desktop 4](assets/images/Landing_Desktop4.png)

**Landing Wireframe Desktop 5**

![Landing Wireframe Desktop 5](assets/images/Landing_Desktop5.png)

**Landing Wireframe Desktop 6**

![Landing Wireframe Desktop 6](assets/images/Landing_Desktop6.png)

**Landing Wireframe Desktop 7**

![Landing Wireframe Desktop 7](assets/images/Landing_Desktop7.png)

### Wireframes Mobile de la Landing Page

**Landing Wireframe Mobile 1**

![Landing Wireframe Mobile 1](assets/images/Landing_MobileW1.png)

**Landing Wireframe Mobile 2**

![Landing Wireframe Mobile 2](assets/images/Landing_MobileW2.png)

**Landing Wireframe Mobile 3**

![Landing Wireframe Mobile 3](assets/images/Landing_MobileW3.png)

**Landing Wireframe Mobile 4**

![Landing Wireframe Mobile 4](assets/images/Landing_MobileW4.png)

**Landing Wireframe Mobile 5**

![Landing Wireframe Mobile 5](assets/images/Landing_MobileW5.png)

**Landing Wireframe Mobile 6**

![Landing Wireframe Mobile 6](assets/images/Landing_MobileW6.png)

**Landing Wireframe Mobile 7**

![Landing Wireframe Mobile 7](assets/images/Landing_MobileW7.png)

**Link de Figma:** [Ver en Figma](https://www.figma.com/design/gKyUHMHD9eKJ3KUjmugVd1/Landing-Page---AgroFlet?node-id=0-1&t=iTO54ThcvYOIGSXQ-1)

### 4.3.2. Landing Page Mock-up

El mock-up de alta fidelidad integra el isotipo, la paleta oficial, la tipografía Inter, los controles de navegación y el selector de idioma. La disposición Desktop y Mobile responde a la misma arquitectura de información. Los criterios de accesibilidad se especifican para la implementación mediante etiquetas, foco y atributos ARIA; una captura de Figma no certifica su funcionamiento. Se conservan las representaciones originales como evidencia del diseño y se vinculan las acciones y los estados esperados con los requisitos del Capítulo III.

### Mockups Desktop de la Landing Page

**Landing Mockup Desktop 1**

![Landing Mockup Desktop 1](assets/images/Landing_DesktopM1.png)

**Landing Mockup Desktop 2**

![Landing Mockup Desktop 2](assets/images/Landing_DesktopM2.png)

**Landing Mockup Desktop 3**

![Landing Mockup Desktop 3](assets/images/Landing_DesktopM3.png)

**Landing Mockup Desktop 4**

![Landing Mockup Desktop 4](assets/images/Landing_DesktopM4.png)

**Landing Mockup Desktop 5**

![Landing Mockup Desktop 5](assets/images/Landing_DesktopM5.png)

**Landing Mockup Desktop 6**

![Landing Mockup Desktop 6](assets/images/Landing_DesktopM6.png)

**Landing Mockup Desktop 7**

![Landing Mockup Desktop 7](assets/images/Landing_DesktopM7.png)

### Mockups Mobile de la Landing Page

**Landing Mockup Mobile 1**

![Landing Mockup Mobile 1](assets/images/Landing_MobileM1.png)

**Landing Mockup Mobile 2**

![Landing Mockup Mobile 2](assets/images/Landing_MobileM2.png)

**Landing Mockup Mobile 3**

![Landing Mockup Mobile 3](assets/images/Landing_MobileM3.png)

**Landing Mockup Mobile 4**

![Landing Mockup Mobile 4](assets/images/Landing_MobileM4.png)

**Landing Mockup Mobile 5**

![Landing Mockup Mobile 5](assets/images/Landing_MobileM5.png)

**Landing Mockup Mobile 6**

![Landing Mockup Mobile 6](assets/images/Landing_MobileM6.png)

**Landing Mockup Mobile 7**

![Landing Mockup Mobile 7](assets/images/Landing_MobileM7.png)

**Link de Figma:** [Ver en Figma](https://www.figma.com/design/gKyUHMHD9eKJ3KUjmugVd1/Landing-Page---AgroFlet?node-id=0-1&t=iTO54ThcvYOIGSXQ-1)

## 4.4. Web Applications UX/UI Design

El diseño de la aplicación web de AgroFlet organiza las experiencias de los dos roles principales: Despachador, encargado de coordinar las operaciones de transporte, y Comprador, orientado a consultar los envíos asociados a su recepción. La organización se deriva de los User Personas Carlos Mendoza (Coordinador Logístico) y Mariana Viteri (Jefa de Abastecimiento Mayorista), la User Task Matrix del Capítulo II y las 34 User Stories del Capítulo III.

Los artefactos originales de Figma se conservan como referencia visual. Para el cierre de TB2, la propuesta se complementa con un catálogo de pantallas y estados, wireflows por objetivo y user flows con condiciones explícitas. Los diagramas Mermaid son modelos de diseño complementarios, editables desde el informe; no se presentan como capturas nuevas ni como modificaciones realizadas en el archivo Figma. La validación de la ejecución corresponde a las evidencias del Capítulo V.

### 4.4.1. Web Applications Wireframes

Los wireframes establecen la distribución de contenidos y controles. El dashboard utiliza como referencia una composición de escritorio cercana a 70 % de espacio para mapa y 30 % para listado, que se reorganiza en navegador móvil. El encabezado de cada operación conserva el código, estado y ETA como información esencial; el detalle geográfico se presenta debajo en pantallas estrechas. Los formularios agrupan campos por propósito y ofrecen errores asociados al dato correspondiente, opciones de retorno y confirmación antes de cambios irreversibles.

#### Catálogo de vistas y estados de pantalla

| ID | Familia de vistas | Usuario | Historias relacionadas | Pantallas y variantes especificadas |
| :--- | :--- | :--- | :--- | :--- |
| WF01 | Acceso y registro | Visitante; ambos roles | US01–US02 | Formulario inicial; validación de campos; error de credenciales; acceso autorizado. |
| WF02 | Cierre y recuperación de cuenta | Ambos roles | US03–US04 | Sesión cerrada; solicitud de recuperación; confirmación genérica; token inválido o expirado. |
| WF03 | Vehículos | Despachador | US05–US06 | Listado; formulario de alta y edición; error de duplicado; disponibilidad. |
| WF04 | Conductores | Despachador | US07 | Listado; formulario; validación; conductor disponible. |
| WF05 | Selección y nueva operación | Despachador | US08–US09 | Formulario; selección provisional; resumen; conflicto; detalle programado. |
| WF06 | Dashboard y detalle | Ambos roles | US10–US11 | Listado autorizado; estado vacío; detalle; acceso no autorizado. |
| WF07 | Inicio, entrega y cancelación | Despachador; comprador consulta | US12, US31 | Programado; en tránsito; confirmación de entrega/cancelación; estado terminal. |
| WF08 | Incidencias | Despachador registra; ambos consultan | US13–US14 | Formulario; error; confirmación; ETA e historial actualizados. |
| WF09 | Historial y búsqueda | Ambos roles | US15–US16 | Filtros; resultados; sin coincidencias; detalle; retorno. |
| WF10 | Mapa, ruta y posición | Ambos roles; despachador registra | US17–US18, US32 | Ruta prevista; marcador con fecha/fuente; posición ausente; formulario y confirmación. |
| WF11 | Notificaciones | Ambos roles | US19–US20 | Listado; aviso no leído; leído; detalle autorizado. |
| WF12 | Configuración | Ambos roles | US21–US23 | Perfil; contraseña; idioma; confirmación y error. |
| WF13 | Propuesta y capacidades de Landing | Visitante | US24–US25 | Hero; beneficios; alcance de funcionalidades. |
| WF14 | Planes y testimonios | Visitante | US26–US27 | Planes informativos; experiencia autorizada o ausencia de testimonios. |
| WF15 | Contacto | Visitante | US28 | Formulario; validación; envío; confirmación o fallo. |
| WF16 | Navegación, idioma y términos | Visitante; ambos roles | US29–US30, US33 | Menú Desktop/Mobile; idioma EN/ES; términos; retorno. |
| WF17 | Acceso por segmento | Visitante | US34 | Selección de segmento; acceso/registro; sesión y rol validado. |

<p align="center">
  <img src="assets/images/Wireframes.png" alt="Wireframes originales de Web Application" title="Wireframes originales de Web Application" width="1500">
</p>
<p align="center"><em>Nota. Wireframes elaborados en Figma; la tabla anterior especifica la cobertura y las variantes requeridas.</em></p>

[Ver los Wireframes en Figma](https://www.figma.com/design/frzJ1y07RAQu9Yoaj2m7xy/AGROFLET-crivas?node-id=6-2&p=f&t=U1TOTmi4Vz5HUxHx-0)

#### Criterios de composición Desktop y Mobile

| Elemento | Desktop | Mobile Web Browser |
| :--- | :--- | :--- |
| Navegación | Barra o menú de acceso por contexto y rol. | Menú adaptable con acceso a las mismas funciones autorizadas. |
| Operaciones | Tarjetas/listado y mapa en paralelo cuando exista espacio. | Resumen, ETA y estados antes del mapa; controles apilados. |
| Formularios | Campos agrupados y acciones de confirmación/retorno. | Una columna, etiquetas visibles y acciones accesibles. |
| Alertas y errores | Mensaje próximo al control y resumen si corresponde. | Mensaje legible sin depender de hover ni color. |
| Estado de carga | Indicador de carga y transición al resultado. | Mantener datos esenciales y permitir reintento ante conectividad limitada. |
| Acceso por rol | Acciones de gestión para Despachador y consulta para Comprador. | Misma separación de capacidades; sin datos de terceros. |

La cobertura de diseño se verifica mediante los identificadores WF01–WF17 y sus recorridos de referencia. La matriz no declara que cada estado adicional se encuentre ya dibujado en Figma; especifica los estados que deberán mantener correspondencia con el prototipo.

### 4.4.2. Web Applications Wireflow Diagrams

Un wireflow relaciona las pantallas que recorre el usuario con las acciones que producen cada transición. Cada paso que modifica una pantalla se representa mediante un nodo diferenciado, con sus principales contenidos y controles, en lugar de utilizar una flecha sobre un único estado visual. Los siguientes wireflows complementan los diagramas originales con los User Goals de ambos segmentos; los objetivos comunes se documentan una sola vez y se aplican a los dos roles cuando corresponda.

<p align="center">
  <img src="assets/images/Wireflows.png" alt="Wireflow original" title="Wireflow original" width="1500">
</p>
<p align="center"><em>Nota. Artefacto original del diseño en Figma.</em></p>

<p align="center">
  <img src="assets/images/Wireflows 2.png" alt="Wireflow original" title="Wireflow original" width="1500">
</p>
<p align="center"><em>Nota. Artefacto original del diseño en Figma.</em></p>

<p align="center">
  <img src="assets/images/Wireflows 3.png" alt="Wireflow original" title="Wireflow original" width="1500">
</p>
<p align="center"><em>Nota. Artefacto original del diseño en Figma.</em></p>

#### Wireflow W-01 — Conocer AgroFlet y acceder por segmento

**User goal:** Conocer AgroFlet y acceder por segmento.  
**User Persona / rol:** Carlos y Mariana, como visitantes.  
**Historias:** US24–US27, US29–US30, US33–US34.  
**Vistas:** WF13, WF14, WF16, WF17.

```mermaid
flowchart TD
    S0["<b>1. Landing</b><br/>Hero, EN/ES y CTA"]
    S1["<b>2. Landing</b><br/>beneficios, planes, videos y términos"]
    S2["<b>3. Selección</b><br/>Despachador o Comprador"]
    S3["<b>4. Acceso</b><br/>registro o inicio de sesión"]
    S0 -->|Explorar contenido| S1
    S1 -->|Elegir segmento| S2
    S2 -->|Continuar a Web App| S3
    E["<b>Estado alternativo</b><br/>Mantener la Landing y permitir seleccionar nuevamente."]
    S2 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S1
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1,S2 screen;
    class S3 success;
    class E exception;
```

**Explicación del recorrido:** La selección orienta el recorrido, pero el rol efectivo solo se obtiene de la cuenta autenticada.

#### Wireflow W-02 — Crear cuenta y acceder de forma segura

**User goal:** Crear cuenta y acceder de forma segura.  
**User Persona / rol:** Carlos y Mariana.  
**Historias:** US01–US02.  
**Vistas:** WF01.

```mermaid
flowchart TD
    S0["<b>1. Acceso</b><br/>correo y contraseña / Crear cuenta"]
    S1["<b>2. Registro</b><br/>datos y rol"]
    S2["<b>3. Registro</b><br/>confirmación o errores de campos"]
    S3["<b>4. Acceso</b><br/>credenciales"]
    S4["<b>5. Dashboard</b><br/>vista autorizada por rol"]
    S0 -->|Crear cuenta| S1
    S1 -->|Enviar datos| S2
    S2 -->|Continuar al acceso| S3
    S3 -->|Iniciar sesión| S4
    E["<b>Estado alternativo</b><br/>Mostrar error genérico o campo inválido; regresar al formulario."]
    S3 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S2
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1,S2,S3 screen;
    class S4 success;
    class E exception;
```

**Explicación del recorrido:** La ruta de acceso existente también permite iniciar sesión directamente sin repetir el registro.

#### Wireflow W-03 — Cerrar sesión y recuperar acceso

**User goal:** Cerrar sesión y recuperar acceso.  
**User Persona / rol:** Carlos y Mariana.  
**Historias:** US03–US04.  
**Vistas:** WF02.

```mermaid
flowchart TD
    A["<b>Perfil</b><br/>Acción Cerrar sesión"] -->|Cerrar sesión| B["<b>Acceso</b><br/>Sesión cerrada"]
    C["<b>Acceso</b><br/>Olvidé mi contraseña"] -->|Solicitar recuperación| D["<b>Recuperación</b><br/>Correo electrónico"]
    D -->|Enviar| E["<b>Recuperación</b><br/>Confirmación genérica"]
    E -->|Abrir enlace recibido| F["<b>Nueva contraseña</b><br/>Token y confirmación"]
    F -->|Guardar correctamente| G["<b>Acceso</b><br/>Contraseña actualizada"]
    F -. Token inválido o vencido .-> H["<b>Error de recuperación</b><br/>Solicitar nuevo enlace"]
    H --> D
```

**Explicación del recorrido:** La recuperación no revela si la cuenta existe; la sesión cerrada no debe permitir recursos protegidos.

#### Wireflow W-04 — Registrar y gestionar vehículos

**User goal:** Registrar y gestionar vehículos.  
**User Persona / rol:** Carlos — Despachador.  
**Historias:** US05–US06.  
**Vistas:** WF03.

```mermaid
flowchart TD
    S0["<b>1. Flota</b><br/>lista de vehículos y disponibilidad"]
    S1["<b>2. Vehículo</b><br/>formulario de alta o edición"]
    S2["<b>3. Vehículo</b><br/>validación de placa y capacidad"]
    S3["<b>4. Flota</b><br/>lista actualizada y estado"]
    S0 -->|Nuevo / Editar| S1
    S1 -->|Completar datos| S2
    S2 -->|Guardar| S3
    E["<b>Estado alternativo</b><br/>Mostrar error de placa/capacidad o conflicto; conservar datos editables."]
    S2 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S1
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1,S2 screen;
    class S3 success;
    class E exception;
```

**Explicación del recorrido:** La disponibilidad de unidades reservadas o en ruta no puede cambiarse por una acción incompatible.

#### Wireflow W-05 — Registrar conductores y consultar disponibilidad

**User goal:** Registrar conductores y consultar disponibilidad.  
**User Persona / rol:** Carlos — Despachador.  
**Historias:** US07–US08.  
**Vistas:** WF04, WF05.

```mermaid
flowchart TD
    S0["<b>1. Flota</b><br/>listado de conductores"]
    S1["<b>2. Conductor</b><br/>identidad, licencia, contacto"]
    S2["<b>3. Conductor</b><br/>validación de datos"]
    S3["<b>4. Flota</b><br/>conductor registrado y disponible"]
    S0 -->|Nuevo conductor| S1
    S1 -->|Completar datos| S2
    S2 -->|Guardar| S3
    E["<b>Estado alternativo</b><br/>Informar duplicidad o campo inválido; permitir corregir."]
    S2 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S1
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1,S2 screen;
    class S3 success;
    class E exception;
```

**Explicación del recorrido:** La selección posterior para un envío es provisional hasta la creación válida de la operación.

#### Wireflow W-06 — Crear y programar un nuevo flete

**User goal:** Crear y programar un nuevo flete.  
**User Persona / rol:** Carlos — Despachador.  
**Historias:** US08–US09.  
**Vistas:** WF05.

```mermaid
flowchart TD
    S0["<b>1. Dashboard</b><br/>Nueva operación"]
    S1["<b>2. Envío</b><br/>carga, origen, destino, comprador y salida prevista"]
    S2["<b>3. Envío</b><br/>vehículo y conductor disponibles"]
    S3["<b>4. Envío</b><br/>resumen y confirmación"]
    S4["<b>5. Detalle</b><br/>Programado, recursos reservados"]
    S0 -->|Crear envío| S1
    S1 -->|Completar datos| S2
    S2 -->|Seleccionar recursos| S3
    S3 -->|Confirmar| S4
    E["<b>Estado alternativo</b><br/>Rechazar creación; informar conflicto o capacidad; permitir revisar sin reserva parcial."]
    S3 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S2
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1,S2,S3 screen;
    class S4 success;
    class E exception;
```

**Explicación del recorrido:** Los recursos se reservan al confirmar con éxito, no al seleccionar el vehículo o conductor.

#### Wireflow W-07 — Consultar operaciones, estado y ETA

**User goal:** Consultar operaciones, estado y ETA.  
**User Persona / rol:** Carlos y Mariana.  
**Historias:** US10–US11.  
**Vistas:** WF06.

```mermaid
flowchart TD
    S0["<b>1. Dashboard</b><br/>operaciones autorizadas"]
    S1["<b>2. Listado</b><br/>código, estado, carga y ETA"]
    S2["<b>3. Detalle</b><br/>resumen, ruta, incidencias e historial"]
    S0 -->|Consultar operaciones| S1
    S1 -->|Seleccionar envío| S2
    E["<b>Estado alternativo</b><br/>Mostrar estado vacío o recurso no disponible sin exponer datos de terceros."]
    S1 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S0
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1 screen;
    class S2 success;
    class E exception;
```

**Explicación del recorrido:** El comprador consulta exclusivamente operaciones asociadas; el despachador conserva sus permisos de gestión.

#### Wireflow W-08 — Iniciar el traslado y registrar la salida efectiva

**User goal:** Iniciar el traslado y registrar la salida efectiva.  
**User Persona / rol:** Carlos — Despachador.  
**Historias:** US31.  
**Vistas:** WF07.

```mermaid
flowchart TD
    S0["<b>1. Detalle</b><br/>Programado y recursos reservados"]
    S1["<b>2. Confirmación</b><br/>Iniciar traslado"]
    S2["<b>3. Detalle</b><br/>En tránsito, fecha efectiva e historial"]
    S0 -->|Iniciar traslado| S1
    S1 -->|Confirmar salida| S2
    E["<b>Estado alternativo</b><br/>Informar transición incompatible; conservar estado actual."]
    S1 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S0
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1 screen;
    class S2 success;
    class E exception;
```

**Explicación del recorrido:** El inicio no vuelve a reservar recursos ya comprometidos y distingue la salida efectiva de la fecha prevista.

#### Wireflow W-09 — Consultar ruta y posiciones reportadas

**User goal:** Consultar ruta y posiciones reportadas.  
**User Persona / rol:** Carlos y Mariana.  
**Historias:** US17–US18.  
**Vistas:** WF10.

```mermaid
flowchart TD
    S0["<b>1. Detalle</b><br/>estado y llegada estimada"]
    S1["<b>2. Mapa</b><br/>ruta planificada y origen/destino"]
    S2["<b>3. Mapa</b><br/>posición reportada con fecha, fuente y leyenda"]
    S0 -->|Consultar información geográfica| S1
    S1 -->|Consultar última posición| S2
    E["<b>Estado alternativo</b><br/>Mostrar ruta no disponible o última posición ausente/desactualizada, manteniendo el resumen."]
    S1 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S0
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1 screen;
    class S2 success;
    class E exception;
```

**Explicación del recorrido:** El mapa distingue el recorrido previsto de la referencia de ubicación; no inventa una posición actual.

#### Wireflow W-10 — Registrar una posición reportada

**User goal:** Registrar una posición reportada.  
**User Persona / rol:** Carlos — Despachador.  
**Historias:** US32.  
**Vistas:** WF10.

```mermaid
flowchart TD
    S0["<b>1. Detalle</b><br/>En tránsito"]
    S1["<b>2. Posición</b><br/>coordenadas, fecha y fuente"]
    S2["<b>3. Posición</b><br/>confirmación"]
    S3["<b>4. Mapa</b><br/>posición registrada con fecha y fuente"]
    S0 -->|Registrar posición| S1
    S1 -->|Completar datos| S2
    S2 -->|Guardar| S3
    E["<b>Estado alternativo</b><br/>Informar dato inválido, conflicto o estado terminal; permitir corregir."]
    S2 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S1
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1,S2 screen;
    class S3 success;
    class E exception;
```

**Explicación del recorrido:** El dato pertenece a la operación seleccionada y no equivale a GPS continuo del vehículo.

#### Wireflow W-11 — Registrar y revisar una incidencia con impacto en ETA

**User goal:** Registrar y revisar una incidencia con impacto en ETA.  
**User Persona / rol:** Carlos registra; Mariana consulta.  
**Historias:** US13–US14.  
**Vistas:** WF08.

```mermaid
flowchart TD
    S0["<b>1. Detalle</b><br/>En tránsito, ETA inicial"]
    S1["<b>2. Incidencia</b><br/>tipo, descripción e impacto"]
    S2["<b>3. Incidencia</b><br/>confirmación de registro"]
    S3["<b>4. Detalle</b><br/>ETA e historial actualizados"]
    S0 -->|Registrar incidencia| S1
    S1 -->|Completar datos| S2
    S2 -->|Confirmar| S3
    E["<b>Estado alternativo</b><br/>Mostrar error; permitir reintentar sin duplicar el efecto de una solicitud equivalente."]
    S2 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S1
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1,S2 screen;
    class S3 success;
    class E exception;
```

**Explicación del recorrido:** El comprador revisa el historial autorizado y la nueva estimación; no registra incidencias por cuenta del despachador.

#### Wireflow W-12 — Recibir y consultar alertas

**User goal:** Recibir y consultar alertas.  
**User Persona / rol:** Carlos y Mariana.  
**Historias:** US19–US20.  
**Vistas:** WF11.

```mermaid
flowchart TD
    S0["<b>1. Notificaciones</b><br/>listado con avisos no leídos"]
    S1["<b>2. Aviso</b><br/>incidencia o cambio de estado"]
    S2["<b>3. Notificaciones</b><br/>aviso marcado leído"]
    S3["<b>4. Detalle</b><br/>información del envío asociado"]
    S0 -->|Seleccionar aviso| S1
    S1 -->|Marcar como leído| S2
    S2 -->|Ver operación| S3
    E["<b>Estado alternativo</b><br/>No revelar notificación ajena; permitir regresar al listado."]
    S2 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S1
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1,S2 screen;
    class S3 success;
    class E exception;
```

**Explicación del recorrido:** El aviso se asocia al evento y destinatario correspondiente, evitando duplicidades.

#### Wireflow W-13 — Cerrar una operación y liberar recursos

**User goal:** Cerrar una operación y liberar recursos.  
**User Persona / rol:** Carlos registra; Mariana verifica.  
**Historias:** US12.  
**Vistas:** WF07.

```mermaid
flowchart TD
    A["<b>Detalle</b><br/>Programado"] -->|Cancelar| C["<b>Confirmación de cancelación</b><br/>Motivo obligatorio"]
    B["<b>Detalle</b><br/>En tránsito"] -->|Cancelar| C
    B -->|Entregar| D["<b>Confirmación de entrega</b><br/>Confirmar recepción registrada"]
    C -->|Confirmar y obtener respuesta| E["<b>Detalle</b><br/>Cancelado e historial actualizado"]
    D -->|Confirmar y obtener respuesta| F["<b>Detalle</b><br/>Entregado e historial actualizado"]
    C -. Validación o conflicto .-> G["<b>Error</b><br/>No se modifica el estado"]
    D -. Conflicto .-> G
    E --> H["<b>Flota / comprador</b><br/>Recursos liberados y estado terminal"]
    F --> H
```

**Explicación del recorrido:** La entrega se permite desde En tránsito; la cancelación desde Programado o En tránsito. No se reabren estados terminales.

#### Wireflow W-14 — Consultar historial, filtrar y auditar incidencias

**User goal:** Consultar historial, filtrar y auditar incidencias.  
**User Persona / rol:** Carlos y Mariana.  
**Historias:** US15–US16, US14.  
**Vistas:** WF09, WF08.

```mermaid
flowchart TD
    S0["<b>1. Historial</b><br/>filtros y campo de búsqueda"]
    S1["<b>2. Historial</b><br/>resultados autorizados"]
    S2["<b>3. Detalle</b><br/>estados, incidencias e impacto"]
    S3["<b>4. Historial</b><br/>retorno con criterios de búsqueda"]
    S0 -->|Aplicar filtros o buscar| S1
    S1 -->|Seleccionar operación| S2
    S2 -->|Regresar| S3
    E["<b>Estado alternativo</b><br/>Indicar fechas inválidas o lista vacía; permitir modificar o limpiar filtros."]
    S2 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S1
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1,S2 screen;
    class S3 success;
    class E exception;
```

**Explicación del recorrido:** La auditoría se limita a datos de las operaciones asociadas; no supone un módulo de ranking automatizado de proveedores.

#### Wireflow W-15 — Actualizar perfil, contraseña e idioma

**User goal:** Actualizar perfil, contraseña e idioma.  
**User Persona / rol:** Carlos y Mariana.  
**Historias:** US21–US23.  
**Vistas:** WF12.

```mermaid
flowchart TD
    S0["<b>1. Configuración</b><br/>perfil y preferencias"]
    S1["<b>2. Formulario</b><br/>datos / contraseña / idioma"]
    S2["<b>3. Configuración</b><br/>confirmación o mensaje de validación"]
    S3["<b>4. Vista</b><br/>preferencia aplicada o acceso tras cambio de contraseña"]
    S0 -->|Elegir opción| S1
    S1 -->|Guardar| S2
    S2 -->|Consultar resultado| S3
    E["<b>Estado alternativo</b><br/>Conservar datos previos, explicar validación y permitir reintentar."]
    S2 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S1
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1,S2 screen;
    class S3 success;
    class E exception;
```

**Explicación del recorrido:** El rol no se edita desde el perfil. El idioma persiste según la preferencia y no traduce contenido ingresado por usuarios.

#### Wireflow W-16 — Enviar una consulta de contacto

**User goal:** Enviar una consulta de contacto.  
**User Persona / rol:** Carlos y Mariana como visitantes.  
**Historias:** US28.  
**Vistas:** WF15.

```mermaid
flowchart TD
    S0["<b>1. Landing</b><br/>formulario Contacto"]
    S1["<b>2. Contacto</b><br/>nombre, correo y mensaje"]
    S2["<b>3. Contacto</b><br/>envío en proceso"]
    S3["<b>4. Contacto</b><br/>confirmación de recepción efectiva"]
    S0 -->|Completar formulario| S1
    S1 -->|Enviar| S2
    S2 -->|Recibir respuesta| S3
    E["<b>Estado alternativo</b><br/>Mostrar error de validación o recepción; conservar los datos y ofrecer reintento."]
    S2 -. Error o condición no satisfecha .-> E
    E -. Corregir o volver .-> S1
    classDef screen fill:#F8F9FA,stroke:#0B3B60,color:#0B3B60,stroke-width:1px;
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class S0,S1,S2 screen;
    class S3 success;
    class E exception;
```

**Explicación del recorrido:** El almacenamiento en navegador no sustituye la recepción por un servicio; este recorrido define el requisito de diseño.

### 4.4.3. Web Applications Mock-ups

Los mockups desarrollan las interfaces con mayor fidelidad visual, incorporando la distribución de contenidos, los controles, los estados de las operaciones y los elementos de navegación. Se toma como referencia Material Design y el sistema de componentes de la implementación Vue/PrimeVue, sin afirmar que los componentes se ejecuten dentro de Figma. Se conserva la evidencia de los mockups originales.

<p align="center">
  <img src="assets/images/Mockups.png" alt="Mockups originales de Web Application" title="Mockups originales de Web Application" width="1500">
</p>
<p align="center"><em>Nota. Mockups de alta fidelidad elaborados en Figma.</em></p>

#### Normalización visual y funcional de los mockups para TB2

| Vista o elemento | Criterio de diseño corregido | Historias |
| :--- | :--- | :--- |
| Acceso y registro | Usar rótulos equivalentes Sign In / Iniciar sesión y Sign Up / Registrarse; validación y foco visibles, sin mensajes de autenticación exitosa antes de recibir respuesta. | US01–US04 |
| Dashboard | Estado con texto, ETA y última actualización; separar listado de mapa. | US10, US17 |
| Flota | Disponibilidad con texto e icono, acciones de edición según permiso y reserva. | US05–US08 |
| Nueva operación | Campos de carga, comprador, origen, destino, salida prevista y recursos; resumen y confirmación. | US09 |
| Detalle del envío | Variantes visuales Programado, En tránsito, Entregado y Cancelado; ofrecer únicamente las acciones permitidas. | US11, US12, US31 |
| Incidencias | Mensaje de registro confirmado, historial y ETA actualizada; no afirmar aviso entregado sin confirmación del servicio. | US13–US14 |
| Historial | Campo de búsqueda, filtros activos, estado vacío, errores de fechas y retorno al listado. | US15–US16 |
| Mapa | Ruta prevista con trazo discontinuo y etiqueta; posición reportada con marcador diferenciado, fecha, fuente y condición de disponibilidad. | US17–US18, US32 |
| Notificaciones | Estado leído/no leído mediante texto y estilo, acceso solo a envíos autorizados. | US19–US20 |
| Configuración | Etiquetas de perfil, idioma y contraseña normalizadas; validaciones y mensajes coherentes. | US21–US23 |
| Landing Page | CTA por segmento, títulos y contenidos localizados, videos identificados y formulario con confirmación efectiva. | US24–US30, US33–US34 |

La diferenciación de acciones y estados se apoya en los colores de marca y en las etiquetas establecidas en 4.2.2. Los estados de error utilizan texto comprensible además de color; los estados de carga informan que la solicitud aún no finaliza. En la vista móvil, la información logística esencial se mantiene accesible sin depender del mapa. Estas especificaciones complementan la propuesta de alta fidelidad; para acreditar la corrección visual en Figma se deben aplicar allí los cambios que todavía no estén reflejados en los frames originales.

#### Relación con las evaluaciones heurísticas del Capítulo V

| Hallazgo | Respuesta de diseño | Alcance |
| :--- | :--- | :--- |
| Guía de Remisión y contacto de copiloto | Proponer campos opcionales con etiquetas del dominio local. | Mejora propuesta; su implementación requiere conciliar DTO y contrato. |
| Consumo inicial del mapa en móviles | Priorizar estado textual y acción Ver mapa; contemplar carga diferida. | Criterio responsive; comprobar en ejecución. |
| Bajo contraste entre ruta y posición | Usar trazos diferentes, marcador y leyenda explícita con fecha/fuente. | Criterio de diseño de US17–US18 y US32. |
| Falta confirmación del registro de incidencia | Mostrar confirmación accesible y ETA actualizada solo tras respuesta; confirmar aviso si el servicio lo acredita. | Criterio de diseño de US13 y US19. |

### 4.4.4. Web Applications User Flow Diagrams

Los User Flow Diagrams representan decisiones, condiciones de autorización, validaciones y rutas alternativas. A diferencia de los wireflows, se concentran en la lógica de interacción y en los resultados posibles. Cada objetivo se vincula con el wireflow de la sección 4.4.2 y con las historias del Capítulo III. Las alternativas permiten corregir, cancelar o regresar; no deben conceder permisos fuera del rol.

Las operaciones respetan las siguientes reglas de dominio: la selección provisional no reserva recursos; la creación válida registra un envío `planned` y reserva los recursos de manera transaccional; el inicio efectivo cambia a `in_transit`; la entrega a `delivered`; la cancelación se admite desde `planned` o `in_transit` con motivo válido; las operaciones terminales no se reabren por estos recorridos.

<p align="center">
  <img src="assets/images/Userflows.png" alt="User flows originales" title="User flows originales" width="1500">
</p>
<p align="center"><em>Nota. Representaciones originales de decisiones y recorridos de AgroFlet.</em></p>

<p align="center">
  <img src="assets/images/USER-WIREFLOWS.png" alt="Relación original de user flows y wireflows" title="Relación original de user flows y wireflows" width="1500">
</p>
<p align="center"><em>Nota. Artefacto original de Figma.</em></p>

[Ver los UserFlows en Figma](https://www.figma.com/design/frzJ1y07RAQu9Yoaj2m7xy/AGROFLET-crivas?node-id=30-2&p=f&t=U1TOTmi4Vz5HUxHx-0)

#### User Flow UF-01 — Conocer AgroFlet y acceder por segmento

**User goal:** Conocer AgroFlet y acceder por segmento.  
**Usuario:** Carlos y Mariana, como visitantes.  
**Wireflow asociado:** W-01.  
**Historias:** US24–US27, US29–US30, US33–US34.

```mermaid
flowchart TD
    A([Inicio])
    B["Landing: Hero, EN/ES y CTA"]
    A --> B
    P1["Landing: beneficios, planes, videos y términos"]
    P2["Selección: Despachador o Comprador"]
    B --> P1
    P1 --> P2
    P2 --> D{"¿Seleccionó un segmento válido?"}
    D -->|Sí| OK["Acceso: registro o inicio de sesión"]
    D -->|No| E["Mantener la Landing y permitir seleccionar nuevamente."]
    E --> R{"¿Reintentar o corregir?"}
    R -->|Sí| P1
    R -->|No| X([Regresar sin completar])
    OK --> F([Fin])
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class OK,F success;
    class E,X exception;
```

**Condiciones y resultado:** La selección orienta el recorrido, pero el rol efectivo solo se obtiene de la cuenta autenticada.

#### User Flow UF-02 — Crear cuenta y acceder de forma segura

**User goal:** Crear cuenta y acceder de forma segura.  
**Usuario:** Carlos y Mariana.  
**Wireflow asociado:** W-02.  
**Historias:** US01–US02.

```mermaid
flowchart TD
    A([Inicio]) --> B[Acceso]
    B --> C{¿Tiene cuenta?}
    C -->|No| D[Formulario de registro]
    D --> E{¿Datos válidos y correo nuevo?}
    E -->|No| F[Mostrar errores de registro]
    F --> D
    E -->|Sí| G[Cuenta creada]
    G --> H[Ingresar credenciales]
    C -->|Sí| H
    H --> I{¿Credenciales válidas?}
    I -->|No| J[Error genérico de acceso]
    J --> H
    I -->|Sí| K{¿Rol de la cuenta?}
    K -->|Despachador| L[Dashboard de gestión]
    K -->|Comprador| M[Consulta de envíos asociados]
    L --> N([Fin])
    M --> N
```

**Condiciones y resultado:** La ruta de acceso existente también permite iniciar sesión directamente sin repetir el registro.

#### User Flow UF-03 — Cerrar sesión y recuperar acceso

**User goal:** Cerrar sesión y recuperar acceso.  
**Usuario:** Carlos y Mariana.  
**Wireflow asociado:** W-03.  
**Historias:** US03–US04.

```mermaid
flowchart TD
    A([Inicio]) --> B{¿Objetivo de la cuenta?}
    B -->|Cerrar sesión| C[Solicitar cierre]
    C --> D{¿Cierre confirmado?}
    D -->|Sí| E[Invalidar sesión y volver al acceso]
    D -->|No| F[Informar error y permitir reintento]
    F --> C
    E --> Z([Fin])
    B -->|Recuperar contraseña| G[Ingresar correo]
    G --> H[Confirmación genérica de solicitud]
    H --> I{¿Dispone de enlace válido?}
    I -->|No| J[Solicitar nuevo enlace]
    J --> G
    I -->|Sí| K[Ingresar nueva contraseña]
    K --> L{¿Token vigente y contraseña válida?}
    L -->|No| M[Mostrar error sin cambiar credenciales]
    M --> J
    L -->|Sí| N[Actualizar contraseña e invalidar sesiones según política]
    N --> O[Volver a acceso]
    O --> Z
```

**Condiciones y resultado:** La recuperación no revela si la cuenta existe; la sesión cerrada no debe permitir recursos protegidos.

#### User Flow UF-04 — Registrar y gestionar vehículos

**User goal:** Registrar y gestionar vehículos.  
**Usuario:** Carlos — Despachador.  
**Wireflow asociado:** W-04.  
**Historias:** US05–US06.

```mermaid
flowchart TD
    A([Inicio])
    B["Flota: lista de vehículos y disponibilidad"]
    A --> B
    P1["Vehículo: formulario de alta o edición"]
    P2["Vehículo: validación de placa y capacidad"]
    B --> P1
    P1 --> P2
    P2 --> D{"¿Datos válidos y cambio compatible con reserva?"}
    D -->|Sí| OK["Flota: lista actualizada y estado"]
    D -->|No| E["Mostrar error de placa/capacidad o conflicto; conservar datos editables."]
    E --> R{"¿Reintentar o corregir?"}
    R -->|Sí| P1
    R -->|No| X([Regresar sin completar])
    OK --> F([Fin])
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class OK,F success;
    class E,X exception;
```

**Condiciones y resultado:** La disponibilidad de unidades reservadas o en ruta no puede cambiarse por una acción incompatible.

#### User Flow UF-05 — Registrar conductores y consultar disponibilidad

**User goal:** Registrar conductores y consultar disponibilidad.  
**Usuario:** Carlos — Despachador.  
**Wireflow asociado:** W-05.  
**Historias:** US07–US08.

```mermaid
flowchart TD
    A([Inicio])
    B["Flota: listado de conductores"]
    A --> B
    P1["Conductor: identidad, licencia, contacto"]
    P2["Conductor: validación de datos"]
    B --> P1
    P1 --> P2
    P2 --> D{"¿Identidad y datos válidos?"}
    D -->|Sí| OK["Flota: conductor registrado y disponible"]
    D -->|No| E["Informar duplicidad o campo inválido; permitir corregir."]
    E --> R{"¿Reintentar o corregir?"}
    R -->|Sí| P1
    R -->|No| X([Regresar sin completar])
    OK --> F([Fin])
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class OK,F success;
    class E,X exception;
```

**Condiciones y resultado:** La selección posterior para un envío es provisional hasta la creación válida de la operación.

#### User Flow UF-06 — Crear y programar un nuevo flete

**User goal:** Crear y programar un nuevo flete.  
**Usuario:** Carlos — Despachador.  
**Wireflow asociado:** W-06.  
**Historias:** US08–US09.

```mermaid
flowchart TD
    A([Inicio])
    B["Dashboard: Nueva operación"]
    A --> B
    P1["Envío: carga, origen, destino, comprador y salida prevista"]
    P2["Envío: vehículo y conductor disponibles"]
    P3["Envío: resumen y confirmación"]
    B --> P1
    P1 --> P2
    P2 --> P3
    P3 --> D{"¿Carga, comprador y recursos válidos al confirmar?"}
    D -->|Sí| OK["Detalle: Programado, recursos reservados"]
    D -->|No| E["Rechazar creación; informar conflicto o capacidad; permitir revisar sin reserva parcial."]
    E --> R{"¿Reintentar o corregir?"}
    R -->|Sí| P1
    R -->|No| X([Regresar sin completar])
    OK --> F([Fin])
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class OK,F success;
    class E,X exception;
```

**Condiciones y resultado:** Los recursos se reservan al confirmar con éxito, no al seleccionar el vehículo o conductor.

#### User Flow UF-07 — Consultar operaciones, estado y ETA

**User goal:** Consultar operaciones, estado y ETA.  
**Usuario:** Carlos y Mariana.  
**Wireflow asociado:** W-07.  
**Historias:** US10–US11.

```mermaid
flowchart TD
    A([Inicio]) --> B[Consultar operaciones autorizadas]
    B --> C{¿Consulta exitosa?}
    C -->|No| D[Mostrar error y ofrecer reintento]
    D --> B
    C -->|Sí| E{¿Existen operaciones?}
    E -->|No| F[Mostrar estado vacío]
    E -->|Sí| G[Seleccionar envío]
    G --> H{¿Operación accesible?}
    H -->|No| I[Informar que el recurso no está disponible]
    I --> B
    H -->|Sí| J[Mostrar estado, carga, ETA, ruta, incidencias e historial]
    F --> Z([Fin])
    J --> Z
```

**Condiciones y resultado:** El comprador consulta exclusivamente operaciones asociadas; el despachador conserva sus permisos de gestión.

#### User Flow UF-08 — Iniciar el traslado y registrar la salida efectiva

**User goal:** Iniciar el traslado y registrar la salida efectiva.  
**Usuario:** Carlos — Despachador.  
**Wireflow asociado:** W-08.  
**Historias:** US31.

```mermaid
flowchart TD
    A([Inicio])
    B["Detalle: Programado y recursos reservados"]
    A --> B
    P1["Confirmación: Iniciar traslado"]
    B --> P1
    P1 --> D{"¿Operación programada y recursos reservados?"}
    D -->|Sí| OK["Detalle: En tránsito, fecha efectiva e historial"]
    D -->|No| E["Informar transición incompatible; conservar estado actual."]
    E --> R{"¿Reintentar o corregir?"}
    R -->|Sí| P1
    R -->|No| X([Regresar sin completar])
    OK --> F([Fin])
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class OK,F success;
    class E,X exception;
```

**Condiciones y resultado:** El inicio no vuelve a reservar recursos ya comprometidos y distingue la salida efectiva de la fecha prevista.

#### User Flow UF-09 — Consultar ruta y posiciones reportadas

**User goal:** Consultar ruta y posiciones reportadas.  
**Usuario:** Carlos y Mariana.  
**Wireflow asociado:** W-09.  
**Historias:** US17–US18.

```mermaid
flowchart TD
    A([Inicio]) --> B[Consultar detalle autorizado]
    B --> C[Mostrar estado y ETA]
    C --> D{¿Ruta planificada disponible?}
    D -->|Sí| E[Mostrar ruta identificada como planificada]
    D -->|No| F[Mostrar aviso de ruta no disponible]
    E --> G{¿Existe posición reportada?}
    F --> G
    G -->|No| H[Indicar ausencia de posición sin inventar datos]
    G -->|Sí| I{¿Posición desactualizada?}
    I -->|Sí| J[Mostrar última referencia con advertencia y fecha]
    I -->|No| K[Mostrar marcador con fuente y fecha]
    H --> Z([Fin])
    J --> Z
    K --> Z
```

**Condiciones y resultado:** El mapa distingue el recorrido previsto de la referencia de ubicación; no inventa una posición actual.

#### User Flow UF-10 — Registrar una posición reportada

**User goal:** Registrar una posición reportada.  
**Usuario:** Carlos — Despachador.  
**Wireflow asociado:** W-10.  
**Historias:** US32.

```mermaid
flowchart TD
    A([Inicio])
    B["Detalle: En tránsito"]
    A --> B
    P1["Posición: coordenadas, fecha y fuente"]
    P2["Posición: confirmación"]
    B --> P1
    P1 --> P2
    P2 --> D{"¿Coordenadas, fuente y estado válidos?"}
    D -->|Sí| OK["Mapa: posición registrada con fecha y fuente"]
    D -->|No| E["Informar dato inválido, conflicto o estado terminal; permitir corregir."]
    E --> R{"¿Reintentar o corregir?"}
    R -->|Sí| P1
    R -->|No| X([Regresar sin completar])
    OK --> F([Fin])
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class OK,F success;
    class E,X exception;
```

**Condiciones y resultado:** El dato pertenece a la operación seleccionada y no equivale a GPS continuo del vehículo.

#### User Flow UF-11 — Registrar y revisar una incidencia con impacto en ETA

**User goal:** Registrar y revisar una incidencia con impacto en ETA.  
**Usuario:** Carlos registra; Mariana consulta.  
**Wireflow asociado:** W-11.  
**Historias:** US13–US14.

```mermaid
flowchart TD
    A([Inicio])
    B["Detalle: En tránsito, ETA inicial"]
    A --> B
    P1["Incidencia: tipo, descripción e impacto"]
    P2["Incidencia: confirmación de registro"]
    B --> P1
    P1 --> P2
    P2 --> D{"¿Operación en tránsito y datos válidos?"}
    D -->|Sí| OK["Detalle: ETA e historial actualizados"]
    D -->|No| E["Mostrar error; permitir reintentar sin duplicar el efecto de una solicitud equivalente."]
    E --> R{"¿Reintentar o corregir?"}
    R -->|Sí| P1
    R -->|No| X([Regresar sin completar])
    OK --> F([Fin])
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class OK,F success;
    class E,X exception;
```

**Condiciones y resultado:** El comprador revisa el historial autorizado y la nueva estimación; no registra incidencias por cuenta del despachador.

#### User Flow UF-12 — Recibir y consultar alertas

**User goal:** Recibir y consultar alertas.  
**Usuario:** Carlos y Mariana.  
**Wireflow asociado:** W-12.  
**Historias:** US19–US20.

```mermaid
flowchart TD
    A([Inicio])
    B["Notificaciones: listado con avisos no leídos"]
    A --> B
    P1["Aviso: incidencia o cambio de estado"]
    P2["Notificaciones: aviso marcado leído"]
    B --> P1
    P1 --> P2
    P2 --> D{"¿Aviso pertenece al usuario?"}
    D -->|Sí| OK["Detalle: información del envío asociado"]
    D -->|No| E["No revelar notificación ajena; permitir regresar al listado."]
    E --> R{"¿Reintentar o corregir?"}
    R -->|Sí| P1
    R -->|No| X([Regresar sin completar])
    OK --> F([Fin])
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class OK,F success;
    class E,X exception;
```

**Condiciones y resultado:** El aviso se asocia al evento y destinatario correspondiente, evitando duplicidades.

#### User Flow UF-13 — Cerrar una operación y liberar recursos

**User goal:** Cerrar una operación y liberar recursos.  
**Usuario:** Carlos registra; Mariana verifica.  
**Wireflow asociado:** W-13.  
**Historias:** US12.

```mermaid
flowchart TD
    A([Inicio]) --> B[Consultar operación como Despachador]
    B --> C{¿Estado actual?}
    C -->|Programado| D[Ofrecer cancelar con motivo]
    C -->|En tránsito| E{¿Entregar o cancelar?}
    C -->|Entregado o cancelado| F[Consultar sin modificar]
    E -->|Entregar| G[Confirmar entrega]
    E -->|Cancelar| D
    D --> H[Ingresar motivo y confirmar cancelación]
    H --> I{¿Motivo válido y transición permitida?}
    I -->|No| J[Informar error y conservar estado]
    J --> D
    I -->|Sí| K[Solicitar transición a Cancelado]
    G --> L[Solicitar transición a Entregado]
    K --> M{¿Servidor confirmó transición?}
    L --> M
    M -->|No| N[Mostrar conflicto y recargar estado]
    N --> B
    M -->|Sí| O[Mostrar estado terminal, historial y recursos liberados]
    O --> P[Comprador consulta estado final autorizado]
    F --> Z([Fin])
    P --> Z
```

**Condiciones y resultado:** La entrega se permite desde En tránsito; la cancelación desde Programado o En tránsito. No se reabren estados terminales.

#### User Flow UF-14 — Consultar historial, filtrar y auditar incidencias

**User goal:** Consultar historial, filtrar y auditar incidencias.  
**Usuario:** Carlos y Mariana.  
**Wireflow asociado:** W-14.  
**Historias:** US15–US16, US14.

```mermaid
flowchart TD
    A([Inicio])
    B["Historial: filtros y campo de búsqueda"]
    A --> B
    P1["Historial: resultados autorizados"]
    P2["Detalle: estados, incidencias e impacto"]
    B --> P1
    P1 --> P2
    P2 --> D{"¿Criterios válidos y con coincidencias?"}
    D -->|Sí| OK["Historial: retorno con criterios de búsqueda"]
    D -->|No| E["Indicar fechas inválidas o lista vacía; permitir modificar o limpiar filtros."]
    E --> R{"¿Reintentar o corregir?"}
    R -->|Sí| P1
    R -->|No| X([Regresar sin completar])
    OK --> F([Fin])
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class OK,F success;
    class E,X exception;
```

**Condiciones y resultado:** La auditoría se limita a datos de las operaciones asociadas; no supone un módulo de ranking automatizado de proveedores.

#### User Flow UF-15 — Actualizar perfil, contraseña e idioma

**User goal:** Actualizar perfil, contraseña e idioma.  
**Usuario:** Carlos y Mariana.  
**Wireflow asociado:** W-15.  
**Historias:** US21–US23.

```mermaid
flowchart TD
    A([Inicio]) --> B[Configuración]
    B --> C{¿Qué desea cambiar?}
    C -->|Perfil| D[Editar datos permitidos]
    D --> E{¿Datos válidos?}
    E -->|No| F[Mostrar errores y conservar datos]
    F --> D
    E -->|Sí| G[Guardar y mostrar perfil actualizado]
    C -->|Contraseña| H[Ingresar contraseña actual y nueva]
    H --> I{¿Contraseña actual y nueva válidas?}
    I -->|No| J[Mostrar error sin modificar credenciales]
    J --> H
    I -->|Sí| K[Actualizar y aplicar política de sesiones]
    C -->|Idioma| L[Seleccionar EN o ES]
    L --> M[Guardar preferencia y actualizar textos]
    G --> Z([Fin])
    K --> Z
    M --> Z
```

**Condiciones y resultado:** El rol no se edita desde el perfil. El idioma persiste según la preferencia y no traduce contenido ingresado por usuarios.

#### User Flow UF-16 — Enviar una consulta de contacto

**User goal:** Enviar una consulta de contacto.  
**Usuario:** Carlos y Mariana como visitantes.  
**Wireflow asociado:** W-16.  
**Historias:** US28.

```mermaid
flowchart TD
    A([Inicio])
    B["Landing: formulario Contacto"]
    A --> B
    P1["Contacto: nombre, correo y mensaje"]
    P2["Contacto: envío en proceso"]
    B --> P1
    P1 --> P2
    P2 --> D{"¿Servicio receptor confirmó recepción?"}
    D -->|Sí| OK["Contacto: confirmación de recepción efectiva"]
    D -->|No| E["Mostrar error de validación o recepción; conservar los datos y ofrecer reintento."]
    E --> R{"¿Reintentar o corregir?"}
    R -->|Sí| P1
    R -->|No| X([Regresar sin completar])
    OK --> F([Fin])
    classDef success fill:#EAF4FF,stroke:#176B3A,color:#0B3B60;
    classDef exception fill:#FFF3DE,stroke:#F39C12,color:#0B3B60;
    class OK,F success;
    class E,X exception;
```

**Condiciones y resultado:** El almacenamiento en navegador no sustituye la recepción por un servicio; este recorrido define el requisito de diseño.

#### Máquina de estados y acciones contextuales

```mermaid
stateDiagram-v2
    [*] --> planned: Creación válida y reserva
    planned --> in_transit: Iniciar traslado
    planned --> cancelled: Cancelar con motivo
    in_transit --> delivered: Confirmar entrega
    in_transit --> cancelled: Cancelar con motivo
    delivered --> [*]: Liberar recursos
    cancelled --> [*]: Liberar recursos
```

| Estado | Acciones del Despachador | Acciones del Comprador | Resultado esperado de recursos |
| :--- | :--- | :--- | :--- |
| Programado (`planned`) | Consultar, iniciar, cancelar con motivo. | Consultar estado y ETA. | Reservados. |
| En tránsito (`in_transit`) | Consultar, reportar posición/incidencia, entregar, cancelar con motivo. | Consultar ruta, última posición, ETA, incidencias y avisos. | En ruta. |
| Entregado (`delivered`) | Consultar historial. | Consultar entrega registrada. | Liberados. |
| Cancelado (`cancelled`) | Consultar historial y motivo. | Consultar cancelación autorizada. | Liberados. |

#### Trazabilidad con el Product Backlog

La propuesta de interacción contempla las 34 User Stories. Las Technical Stories del Capítulo III se relacionan con los recorridos en los que la interfaz consume el servicio correspondiente, sin sumar Story Points adicionales.

| Recorridos | Historias de usuario | Contratos técnicos relacionados |
| :--- | :--- | :--- |
| W-01, W-16 | US24–US30, US33–US34 | TS27 (contacto). |
| W-02, W-03 | US01–US04 | TS01, TS02, TS21–TS23. |
| W-04, W-05 | US05–US08 | TS09–TS12, TS19, TS25. |
| W-06, W-07, W-08, W-13 | US09–US12, US31 | TS03–TS06, TS20. |
| W-09, W-10 | US17–US18, US32 | TS14, TS26; proveedor de ruta planificada. |
| W-11, W-12 | US13–US14, US19–US20 | TS07, TS08, TS15, TS16. |
| W-14 | US15–US16, US14 | TS13, TS08. |
| W-15 | US21–US23 | TS17, TS18, TS24. |

La trazabilidad documenta el alcance de diseño. El estado Done del Product Backlog se mantiene como registro del equipo y no sustituye la comprobación de los criterios de aceptación mediante pruebas de ejecución.

## 4.5. Web Applications Prototyping

El prototipo reúne las interfaces y conexiones de navegación para explorar la experiencia antes de su implementación. Los modales y transiciones permiten simular cambios de pantalla. La propuesta se organiza por los User Flows UF-01–UF-16, preservando la navegación por segmento, los cambios de estado y las alternativas previstas. Para Desktop se priorizan la consulta paralela de operaciones y datos geográficos; para Mobile Web Browser se priorizan controles legibles, recorrido vertical, estados textuales y retorno al listado. En ambos casos, las decisiones de interacción preservan los permisos correspondientes a cada rol.

El prototipo no demuestra por sí mismo autenticación real, persistencia, transacciones, envío de correos ni integración con proveedores geográficos. La ejecución técnica se acredita en el Capítulo V.

<p align="center">
  <img src="assets/images/Prototypeeee.png" alt="Vista original de prototipado" title="Vista original de prototipado" width="1500">
</p>
<p align="center"><em>Nota. Vista del prototipo de AgroFlet elaborado en Figma; no es un fotograma de video.</em></p>

[Ver los prototipos en Figma](https://www.figma.com/design/frzJ1y07RAQu9Yoaj2m7xy/AGROFLET-crivas?node-id=6-3&p=f&t=U1TOTmi4Vz5HUxHx-0)

#### Secuencia de demostración del prototipo Desktop y Mobile Web Browser

| Bloque | Recorridos | Demostración del prototipo |
| :--- | :--- | :--- |
| 1. Introducción y acceso | UF-01, UF-02, UF-03 | Propuesta de valor, selección de segmento, registro, acceso y recuperación. |
| 2. Gestión del Despachador | UF-04, UF-05, UF-06 | Registro de vehículo y conductor, selección y creación de operación. |
| 3. Ciclo de vida y seguimiento | UF-07, UF-08, UF-09, UF-10, UF-11, UF-13 | Consulta, salida, ruta, posición, incidencia, ETA y cierre. |
| 4. Experiencia del Comprador | UF-07, UF-09, UF-12, UF-14 | Consulta de envíos asociados, alertas, historial y filtros. |
| 5. Preferencias y contacto | UF-15, UF-16 | Perfil, contraseña, cambio de idioma y formulario de contacto. |
| 6. Adaptación móvil | Recorridos principales de ambos roles | Mostrar los mismos objetivos en Mobile Web Browser, con retorno, validaciones y estados diferenciados. |

**Evidencia audiovisual de prototipado:** el enunciado requiere una captura de un fotograma y un enlace Microsoft Stream del video que demuestre los flujos de interacción de la aplicación para Desktop y Mobile Web Browser. El repositorio consultado contiene la vista de Figma anterior, pero no un enlace de video de prototipado específico. Este registro debe completarse con la grabación real y su captura; no se utiliza el video de producto ni una imagen del prototipo como sustituto automático.

## 4.6. Domain-Driven Software Architecture

AgroFlet adopta Domain-Driven Design (DDD) con el objetivo de estrechar la colaboración entre el equipo de desarrollo y los actores del sector agrologístico. La solución se estructura en cinco Bounded Contexts principales y el soporte transversal del Shared Kernel, para aislar responsabilidades, encapsular reglas de negocio y facilitar la mantenibilidad. La arquitectura de diseño se concilia con los incrementos implementados en el Capítulo V; se distinguen las integraciones previstas de las que cuentan con respaldo en el código.

| Bounded Context | Descripción |
| :--- | :--- |
| IAM (Identity & Access Management) | Autenticación, acceso por roles, credenciales y perfiles. |
| Fleet & Resource Management | Administración de vehículos, conductores y disponibilidad. |
| Shipment & Dispatch Operations | Core Domain: programación, tránsito, entrega y cancelación. |
| Real-Time Tracking & Telemetry | Registro y consulta de posiciones reportadas, diferenciadas de rutas planificadas. |
| Incident, Alert & Audit Management | Registro de contingencias, recálculo de ETA, avisos e historial. |

### 4.6.1. Design-Level EventStorming

Mediante EventStorming a nivel de diseño se identificaron comandos, agregados, políticas y eventos de dominio que permiten modelar la coordinación del transporte y el riesgo de merma. La matriz siguiente precisa las interdependencias y corrige la interpretación de la reserva de recursos y de la lectura de notificaciones.

| Origen / evento | Destino / comando o política | Descripción |
| :--- | :--- | :--- |
| Fleet & Resource: selección de recursos | Shipment Operations: Create Shipment Operation | La selección es provisional; la creación válida reserva vehículo y conductor en la misma transacción. |
| Shipment Operations: Shipment Created | Fleet & Resource: Reserve Resources | Los recursos quedan reservados para el envío programado. |
| Shipment Operations: Shipment Dispatched | Fleet & Resource: Update Resource State | El inicio cambia la operación y sus recursos al estado operativo en ruta; no genera una segunda reserva. |
| Shipment Operations: Shipment Dispatched | Real-Time Tracking: Record Reported Position | La salida permite registrar posiciones de la operación; no implica telemetría GPS continua. |
| Incident & Alert: Route Incident Logged | Incident & Alert: Recalculate Arrival Time | Recalcula la llegada estimada una vez por incidencia válida. |
| Incident & Alert: ETA Recalculated | Shipment Operations: Update Estimated Arrival | Actualiza la estimación asociada al envío. |
| Incident & Alert: Incident Notification Broadcasted | Incident & Alert: Mark Notification as Read | Se genera un aviso para el destinatario autorizado; la lectura se produce mediante una acción del usuario. |
| Shipment Operations: Shipment Marked Delivered / Cancelled | Fleet & Resource: Release Resources to Available | La transición terminal libera los recursos asociados. |

#### Diagrama General — Event Storming Design Level

El diagrama presenta la visión integral de los Bounded Contexts, los comandos, agregados, políticas, eventos y relaciones de integración. Se conserva el artefacto del diseño original; la matriz de reglas anterior establece la interpretación de los eventos conforme al backlog actualizado.

<p align="center">
  <img src="assets/images/00-general-event-storming.png" alt="Event Storming General" title="Event Storming General" width="1000">
</p>
<p align="center"><em>Nota. Diagrama general original del diseño de dominio.</em></p>

#### BC1 — IAM (Identity & Access Management)

El contexto gestiona el ciclo de vida de credenciales y perfiles. Los agregados UserAccount, AuthSession y UserProfile del modelo procesan comandos como `RegisterUser` y `ValidCredentials` y eventos como `UserRegistered`, `UserAuthenticated` y `ProfileUpdated`. Se consideran políticas de unicidad de correo, seguridad de credenciales y validación de contacto. Los permisos de Despachador y Comprador se determinan mediante la cuenta autenticada.

<p align="center">
  <img src="assets/images/01-iam-event-storming.png" alt="Event Storming IAM" title="Event Storming IAM" width="1000">
</p>
<p align="center"><em>Event Storming IAM</em></p>

#### BC2 — Fleet & Resource Management

Fleet & Resource Management administra unidades de transporte y personal de conducción. Los agregados Vehicle, Driver y FleetAllocation del diseño gestionan comandos como `RegisterVehicleUnit`, `RegisterDriverProfile`, `AllocateDriverToVehicle` y `ToggleMaintenanceState`. Las políticas verifican unicidad de placa e identidad dentro del ámbito correspondiente, capacidad positiva y disponibilidad. La reserva efectiva se coordina con la creación del envío.

<p align="center">
  <img src="assets/images/02-fleet-management-event-storming.png" alt="Event Storming Fleet Management" title="Event Storming Fleet Management" width="1000">
</p>
<p align="center"><em>Event Storming Fleet Management</em></p>

#### BC3 — Shipment & Dispatch Operations

Representa el Core Domain, encargado de centralizar la trazabilidad del transporte desde el centro de acopio hasta el mercado de abastos. El agregado Shipment procesa `CreateShipmentOperation`, `InitiateTransit`, `AcknowledgeDelivery` y `CancelActiveOperation`; emite eventos como `ShipmentDispatched`, `ShipmentMarkedDelivered` y `FleetResourcesReleased`. El ciclo de estados y su efecto sobre recursos se interpreta conforme a la máquina de estados de 4.4.4.

<p align="center">
  <img src="assets/images/03-shipment-operations-event-storming.png" alt="Event Storming Shipment Operations" title="Event Storming Shipment Operations" width="1000">
</p>
<p align="center"><em>Event Storming Shipment Operations</em></p>

#### BC4 — Real-Time Tracking & Route Telemetry

El contexto de diseño maneja información geográfica y visualización cartográfica. RouteTracking y GeospatialMarker representan el tratamiento de posiciones y rutas, con comandos como `IngestVehicleLocationData` e `InspectShipmentPlannedRoute` y eventos como `ReportedPositionRecorded` y `RouteMarkersRendered`. En el alcance actual se distinguen las posiciones reportadas con fecha y fuente de la ruta planificada; no se acredita una ingestión GPS continua por el solo hecho de mostrar marcadores.

<p align="center">
  <img src="assets/images/04-tracking-telemetry-event-storming.png" alt="Event Storming Tracking Telemetry" title="Event Storming Tracking Telemetry" width="1000">
</p>
<p align="center"><em>Event Storming Tracking Telemetry</em></p>

##### Detalle de Procesamiento: Telemetría, Evaluación de Ruta y Salud de Enlace

El artefacto original contempla un diseño ampliado de puntos de control en carretera, frescura de carga y estabilidad del enlace. Estas capacidades se conservan como referencia de evolución; la medición térmica, telemetría continua y evaluación automática de enlace no se presentan como funcionalidades verificadas de la release TB2.

<p align="center">
  <img src="assets/images/04-1-monitoring-telemetry-detail.png" alt="Event Storming Monitoring and Telemetry" title="Event Storming Monitoring and Telemetry" width="1000">
</p>
<p align="center"><em>Event Storming Monitoring and Telemetry</em></p>

#### BC5 — Incident, Alert & Audit Management

Este contexto documenta interrupciones del transporte y conserva información para revisar el desempeño de la operación. Incident, ArrivalSchedule, Notification y AuditReport representan en el modelo las responsabilidades de registro, recálculo de ETA, avisos e historial. Los comandos `ReportRouteIncident`, `MarkNotificationAsRead` y `FilterHistoryByCriteria` se relacionan con los eventos `IncidentLogged` y `ETARecalculated`. La emisión de avisos debe limitarse a participantes autorizados y evitar duplicados por evento.

<p align="center">
  <img src="assets/images/05-incident-alert-event-storming.png" alt="Event Storming Incident Alert" title="Event Storming Incident Alert" width="1000">
</p>
<p align="center"><em>Event Storming Incident Alert</em></p>

[Visualizar EventStorming en Miro](https://miro.com/app/board/uXjVHnj8GNg=/?share_link_id=526706011723)

### 4.6.2. Software Architecture Context Level Diagram

El Nivel 1 del Modelo C4 delimita el sistema AgroFlet y sus interacciones con actores y sistemas externos. El Despachador administra flota y programa envíos; el Comprador consulta estado, ETA, incidencias y entrega. El diseño inicial contempló Mapbox, Firebase Cloud Messaging, SendGrid y una pasarela de pagos; la revisión de TB2 distingue el alcance del diseño y el incremento implementado.

<p align="center">
  <img src="assets/images/SystemContext-Agroflet.png" alt="System Context Diagram - AgroFlet" title="System Context Diagram - AgroFlet" width="1000">
</p>
<p align="center"><em>Nota. Diagrama de contexto original elaborado con Structurizr aplicando el Modelo C4.</em></p>

| Sistema externo | Interpretación al cierre de TB2 |
| :--- | :--- |
| Mapbox | Proveedor de rutas planificadas; su uso efectivo requiere evidencia de ejecución. La vista cartográfica usa Leaflet. |
| Correo transaccional | El código de recuperación contempla entrega SMTP. La entrega efectiva depende de la configuración del proveedor y de las pruebas. SendGrid corresponde a una alternativa del diseño original. |
| Firebase Cloud Messaging (FCM) | Notificaciones push previstas en el diseño; no se acredita su integración por el centro de notificaciones interno. |
| Payment Gateway | Integración comercial proyectada; los planes de la landing son informativos y no constituyen cobros ni suscripciones activas. |

### 4.6.3. Software Architecture Container Level Diagrams

El Nivel 2 del Modelo C4 presenta las unidades de ejecución, responsabilidades y tecnologías. El diagrama original se conserva como referencia de diseño. La configuración de despliegue descrita en el Capítulo V distingue la Landing Page estática, la Single-Page Application y el RESTful API con persistencia relacional.

<p align="center">
  <img src="assets/images/Containers-Agroflet.png" alt="Container Diagram - AgroFlet" title="Container Diagram - AgroFlet" width="1000">
</p>
<p align="center"><em>Nota. Diagrama de contenedores original elaborado con Structurizr aplicando el Modelo C4.</em></p>

| Contenedor | Tecnología y responsabilidad |
| :--- | :--- |
| Landing Page | HTML, CSS y JavaScript; publicación estática en GitHub Pages. |
| Web Application (SPA) | Vue 3, Vite, PrimeVue y cliente Axios; aplicación adaptable a Desktop y Mobile Web Browser. Vercel y GitHub Pages como entornos de publicación documentados. |
| Backend RESTful API | ASP.NET Core 8, C#, autenticación JWT, módulos de dominio y persistencia mediante Entity Framework Core; despliegue documentado en Render. |
| Database | MySQL relacional; usuarios, flota, envíos, estados, posiciones e incidencias. |
| Servicios externos | Proveedor de rutas y entrega de correo según configuración; otras integraciones comerciales y push como evolución. |

El navegador móvil consume la misma Web Application responsive y el mismo RESTful API; no se identifica un segundo contenedor ejecutable de aplicación móvil nativa ni una PWA offline en el alcance demostrado. La publicación de la última revisión se acredita con la rama, commit y evidencias de ejecución del Capítulo V.

### 4.6.4. Software Architecture Component Level Diagrams

El Nivel 3 del Modelo C4 descompone internamente el Backend API mediante los Bounded Contexts identificados durante Needfinding y EventStorming. El Shared Kernel aporta abstracciones, manejo de errores y persistencia común.

<p align="center">
  <img src="assets/images/Components-Agroflet.png" alt="Component Diagram - AgroFlet Backend API" title="Component Diagram - AgroFlet Backend API" width="1000">
</p>
<p align="center"><em>Nota. Diagrama de componentes original elaborado con Structurizr y Domain-Driven Design.</em></p>

| Componente | Responsabilidad | Trazabilidad |
| :--- | :--- | :--- |
| IAM Module | Registro, JWT, autorización, perfil, contraseña y recuperación. | TS01, TS02, TS17, TS18, TS21–TS24. |
| Fleet & Resource Module | Vehículos, conductores y disponibilidad. | TS09–TS12, TS19, TS25. |
| Shipment Module | Creación, consulta, ciclo de vida, historial y filtros. | TS03–TS06, TS13, TS20. |
| Tracking & Telemetry Module | Posiciones reportadas, información de ruta y respuesta ante ausencia de dato. | TS14, TS26. |
| Incident & Alert Module | Incidencias, ETA y notificaciones autorizadas. | TS07, TS08, TS15, TS16. |
| Shared / Contact | Soporte transversal, persistencia, configuración y recepción de mensajes. | TS27 y soporte de los demás contratos. |

El cliente consume los contratos REST mediante su infraestructura HTTP; los adaptadores de datos convierten las respuestas a entidades y los stores coordinan el estado de presentación. La API aplica autorización y reglas de negocio antes de persistir. El diseño de arquitectura se relaciona con los repositorios de [Frontend](https://github.com/AGROFLET/Agroflet-frontend-application/tree/1af8d16f2ae7dde750a112a6a06c1c282f47ebd6) y [Backend](https://github.com/AGROFLET/Agroflet-backend-application/tree/4200f06f7d01d5e17435839fa56920c18f7b7d3c) revisados para TB2; la integración y publicación definitiva se documentan en el Capítulo V.

## 4.7. Software Object-Oriented Design

El diseño orientado a objetos encapsula el dominio logístico, protegiendo reglas de negocio mediante responsabilidades y comportamientos asociados a las entidades. La organización por contextos facilita diferenciar los modelos del dominio de los DTO de infraestructura y de los componentes de presentación.

### 4.7.1. Class Diagrams

El diagrama UML modela las entidades extraídas de las User Stories y Technical Stories. Incluye propiedades del diseño como CargoType, EstimatedDelayMinutes y PreferredLanguage, así como los comportamientos asociados con la máquina de estados (`StartTransit`, `Cancel`, `MarkAsDelivered`). Se conserva el diagrama original elaborado en PlantText. Su lectura se complementa con la regla de reserva atómica, la restricción de estados terminales y la diferenciación de posiciones reportadas y rutas planificadas, conforme al Capítulo III.

<p align="center">
  <img src="assets/images/Diagram-clases-uml.png" alt="Diagrama de clases UML" title="Diagrama de clases UML" width="1000">
</p>
<p align="center"><em>Nota. Diagrama de clases UML que modela los Bounded Contexts principales en PlantText.</em></p>

## 4.8. Database Design

El diseño de base de datos utiliza un modelo relacional MySQL para representar usuarios, recursos, operaciones, historial e incidencias. La integridad de datos y las restricciones de propiedad complementan las reglas del dominio.

### 4.8.1. Database Diagrams

El Diagrama Entidad-Relación documenta las tablas, columnas, tipos, claves primarias UUID (CHAR 36 en el diseño original) y claves foráneas. La asociación de posiciones e incidencias con su envío permite mantener trazabilidad. Los tipos y restricciones definitivos deben coincidir con las migraciones de Entity Framework Core del backend, cuya ejecución y persistencia se acreditan en el Capítulo V. El modelo de diseño no sustituye la comprobación del esquema desplegado.

<p align="center">
  <img src="assets/images/Diagrama Entidad-Relación5.png" alt="Diagrama Entidad-Relación de AgroFlet" title="Diagrama Entidad-Relación de AgroFlet" width="1000">
</p>
<p align="center"><em>Nota. Diagrama Entidad-Relación (ERD) original elaborado en PlantText.</em></p>
