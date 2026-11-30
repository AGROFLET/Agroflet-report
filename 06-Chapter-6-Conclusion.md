# Conclusiones y recomendaciones

## Conclusiones

### AV1

1. **Comprensión del problema y de los usuarios.** Las entrevistas, el análisis competitivo y los artefactos de Needfinding permitieron identificar dificultades de comunicación y visibilidad entre los productores o acopiadores que despachan productos agrícolas y los compradores mayoristas que los reciben. Estos hallazgos orientaron la propuesta de AgroFlet hacia la consulta del estado de los envíos y el registro de información compartida. La investigación inicial sustenta la pertinencia del problema; la reducción de mermas y tiempos de espera deberá evaluarse mediante pruebas con usuarios y datos de operaciones reales.

2. **Relación entre requisitos y diseño.** Las User Stories, el Product Backlog, el Impact Mapping y los prototipos permitieron relacionar las necesidades identificadas con las funcionalidades previstas. El diseño de arquitectura mediante Domain-Driven Design, EventStorming y diagramas C4 estableció una separación de responsabilidades para identidad y acceso, recursos de transporte, operaciones, seguimiento e incidencias. Estos artefactos constituyen una guía para la implementación y deben actualizarse conforme evoluciona el producto.

3. **Primera implementación de la presencia web.** El Sprint 1 permitió publicar la primera Landing Page de AgroFlet y establecer el trabajo colaborativo mediante Git y GitHub. La página presentó la propuesta de valor, las funcionalidades, los planes, el equipo y los videos del producto, incorporando adaptación a distintos tamaños de pantalla e intercambio de idioma. Esta entrega proporcionó una base para comunicar el proyecto y continuar con el desarrollo de la aplicación.

### TB1

1. **Primera versión funcional de la Web Application.** Durante el Sprint 2, el equipo implementó una Single-Page Application con Vue, Vite y PrimeVue, organizada en módulos y componentes compartidos. Las evidencias de ejecución muestran recorridos de acceso, gestión de vehículos y conductores, consulta y registro de envíos, visualización de posiciones reportadas, incidencias y configuración de usuario. Esta versión permite demostrar los flujos previstos para despachadores y compradores, sin acreditar todavía su operación en condiciones reales de transporte agrícola.

2. **Integración con servicios simulados y límites del alcance.** La aplicación consume una Fake API basada en `json-server`, cuyo contrato se documentó con OpenAPI 3.0.3. Este recurso facilitó la integración y demostración del frontend antes de completar el backend definitivo. La autenticación demostrativa, las validaciones del cliente y las posiciones registradas permiten evaluar la interacción, pero no constituyen evidencia de autorización segura en el servidor, telemetría GPS continua o funcionamiento de un RESTful API productivo desarrollado con ASP.NET Core.

3. **Publicación y acceso a los entregables.** La Web Application se publicó en Vercel y GitHub Pages, mientras que la Landing Page V2 mantiene su publicación en GitHub Pages. Las evidencias de configuración, ejecución y despliegue permiten consultar los productos y reproducir sus recorridos. La actualización de la landing incorporó el formulario de contacto UH28 después de los videos. Su almacenamiento en el navegador permite demostrar el registro de datos, pero todavía requiere un servicio de recepción para atender solicitudes fuera del dispositivo del visitante.

4. **Colaboración y trazabilidad del Sprint 2.** La distribución de responsables, el Sprint Backlog 2, las ramas de trabajo y los commits permitieron relacionar los aportes de los cinco integrantes con los entregables. La documentación de desarrollo, ejecución, servicios y despliegue complementa el código y facilita la revisión del trabajo realizado. La integración de estos aportes permitió avanzar desde la landing inicial hacia una aplicación web demostrable, conservando las evidencias de AV1 y ampliando el informe para TB1.

5. **Validación pendiente del impacto del producto.** Los resultados de TB1 muestran avances de implementación y publicación, pero aún no permiten concluir que AgroFlet reduzca pérdidas económicas, mejore el ETA o disminuya los tiempos de espera en operaciones reales. La siguiente etapa debe contrastar los recorridos implementados con usuarios de ambos segmentos y medir resultados antes de atribuir beneficios operativos a la solución.

### AV2

1. **Transición efectiva hacia una arquitectura Full-Stack desplegada.** Durante el Sprint 3, el equipo concretó el desarrollo, integración y despliegue de la primera versión productiva de los Web Services RESTful en ASP.NET Core 8 (C#) con persistencia relacional en MySQL, superando la dependencia exclusiva de entornos simulados. La conexión efectiva entre la nueva versión de la Single-Page Application (Vue.js) y el servidor propio valida la coherencia del diseño modular basado en Domain-Driven Design (DDD), asegurando la aplicación real de reglas de negocio, autenticación JWT y control de acceso por roles en el servidor.

2. **Trazabilidad documental de servicios y despliegue continuo.** La elaboración de la especificación técnica de los Web Services (OpenAPI/Swagger), sumada a las evidencias de ejecución y despliegue continuo de las nuevas versiones de la Landing Page, la Web Application y el Backend API, establece un ecosistema accesible y reproducible. Este hito cierra la brecha entre los contratos arquitectónicos proyectados en etapas previas y el código ejecutándose en entornos en la nube.

3. **Retroalimentación empírica mediante validación con usuarios y heurísticas.** La ejecución de las entrevistas de validación sobre el producto desplegado con representantes de ambos segmentos objetivo (despachadores y compradores mayoristas), complementada con las evaluaciones de usabilidad basadas en principios heurísticos, aportó evidencia directa sobre la claridad de la navegación y la utilidad percibida del seguimiento de envíos e incidencias. Asimismo, estos ejercicios revelaron oportunidades de ajuste en la visualización de información móvil y formularios operativos, las cuales retroalimentan el backlog sin asumir aún métricas concluyentes de reducción de mermas a escala comercial.

4. **Comunicación integral del producto y cohesión del equipo.** La producción y publicación de las primeras versiones del *Video About-the-Product* y del *Video About-the-Team*, junto con el seguimiento del Sprint Backlog 3 y las métricas de colaboración en GitHub, consolidaron tanto la propuesta de valor comercial como la trazabilidad del desempeño individual y grupal. Esto garantiza un producto comprensible para evaluadores y potenciales usuarios, respaldado por un proceso de ingeniería ordenado.

### TB2

1. **Integración Full-Stack y eliminación de dependencias simuladas.** Durante el Sprint 4, el equipo sustituyó el consumo de la Fake API (`json-server`) por la integración directa entre la Web Application (Vue 3 / Vite) y el RESTful API propio (ASP.NET Core / MySQL) desplegado en Render. Mediante un cliente HTTP centralizado con Axios, interceptores JWT, adaptadores DTO (*assemblers*), control de concurrencia optimista e idempotencia en incidencias y posiciones, se consolidó una arquitectura distribuida coherente donde las reglas transaccionales y el aislamiento por roles se ejecutan en el servidor.

2. **Conciliación integral del backlog y trazabilidad de la release.** El cierre documental y técnico permitió conciliar las **34 User Stories (96 SP)** y **27 Technical Stories** del proyecto sin duplicar métricas de esfuerzo, organizando la integración final en cinco paquetes equilibrados de trabajo (30 archivos asignados entre frontend y backend). Asimismo, se incorporaron integraciones externas clave como el proveedor de rutas planificadas (Mapbox) y el servicio de entrega de recuperación de credenciales (Brevo/SMTP), manteniendo explícita la distinción entre el estado de integración en `develop` y la promoción verificada a `main`.

3. **Consolidación de la validación UX y hallazgos accionables.** Las sesiones de validación aplicadas bajo el protocolo *Think Aloud* con usuarios de ambos segmentos (despachadores y compradores mayoristas) y la evaluación heurística permitieron confirmar la utilidad del seguimiento de envíos y el recálculo dinámico del ETA, a la vez que identificaron oportunidades concretas de mejora: incorporación de campos operativos locales (Guía de Remisión y teléfono del copiloto), carga diferida (*Lazy Loading*) del mapa en redes móviles, mayor contraste visual entre ruta planificada y posición reportada, y notificaciones explícitas de confirmación al registrar incidencias.

4. **Madurez operativa y alcance hacia validación en campo.** Al finalizar la TB2, AgroFlet cuenta con sus tres productos desplegados en la nube (Landing Page en GitHub Pages, Web Application en Vercel/Pages y RESTful API en Render), respaldados por documentación OpenAPI/Scalar y artefactos audiovisuales del producto y del equipo. No obstante, los resultados obtenidos corresponden a entornos controlados y pruebas de aceptación; la cuantificación real del impacto en la reducción de mermas agrícolas y tiempos de espera en descarga requiere la ejecución de un piloto operativo en ruta real.

---

## Recomendaciones

1. **Culminar la promoción a producción y la regularización visual de la release.** Verificar la fusión completa de todos los paquetes de integración desde `develop` hacia `main` en ambos repositorios, asegurar que los entornos publicados en Vercel y Render apunten al SHA final de la release, comprobar la eliminación definitiva de la insignia de licencia de PrimeUI en las vistas compiladas y validar la inserción de las versiones finales de los videos institucionales en la Landing Page.

2. **Completar las sesiones de validación UX e implementar las mejoras heurísticas priorizadas.** Ejecutar las entrevistas restantes para alcanzar el mínimo de tres a cinco participantes por segmento y priorizar en el siguiente ciclo de mantenimiento las mejoras identificadas: agregar los campos opcionales de Guía de Remisión y contacto de copiloto, implementar carga diferida (*Lazy Loading*) del mapa Leaflet para entornos móviles de baja conectividad, diferenciar visualmente la ruta planificada de los reportes reales y mostrar confirmaciones explícitas (*toasts*) al notificar incidencias.

3. **Evolucionar la resiliencia ante conectividad intermitente en carretera (PWA / Offline-First).** Dado que el transporte terrestre interprovincial en el Perú atraviesa tramos sin cobertura celular estable, se recomienda incorporar almacenamiento local en caché y colas de sincronización diferida en la aplicación web para que transportistas y acopiadores puedan registrar posiciones e incidencias sin conexión y sincronizarlas automáticamente al recuperar señal.

4. **Ampliar la cobertura de pruebas automatizadas E2E y el endurecimiento de seguridad.** Complementar las pruebas del backend ASP.NET Core con una suite automatizada de pruebas *End-to-End* (por ejemplo, con Playwright o Cypress) que valide de forma continua los flujos críticos de autenticación JWT, revocación de sesiones, aislamiento de datos entre despachadores y compradores, manejo de conflictos de concurrencia (`expectedVersion`) y límites de tasa (*rate limiting*) en endpoints públicos.

5. **Ejecutar un piloto controlado en campo para medir indicadores reales de negocio.** Establecer una alianza con una cooperativa agraria o centro de acopio (como Barranca o el Valle del Mantaro) y un grupo de compradores mayoristas en Lima (Mercado Mayorista de Santa Anita) para ejecutar una prueba piloto con despachos reales durante un periodo acotado, recopilando métricas empíricas sobre cumplimiento de ETA, reducción de horas muertas de estibadores y disminución de mermas por demoras viales.

6. **Mantener la gobernanza documental y la sincronización continua de contratos.** Conservar el flujo de trabajo basado en GitFlow, Semantic Versioning y revisiones cruzadas mediante Pull Requests. Asegurar que toda modificación futura en los endpoints, variables de entorno o reglas de negocio se refleje simultáneamente en la especificación OpenAPI/Scalar, en los tableros de gestión (Jira) y en la documentación técnica del proyecto.

---

## Video About-the-Team 

**Nomenclatura del archivo:** `upc-pre-202620-1asi0730-16127-agroflet-about-the-team-sprint-4`

El video About-the-Team resume el proceso de trabajo realizado por el equipo NexaWeb durante el ciclo de vida del proyecto AgroFlet. El video se estructura con los testimonios individuales de cada integrante ante cámara describiendo sus actividades, logros y competencias desarrolladas.

El equipo adoptó Domain-Driven Design (DDD) como eje organizativo de la arquitectura, estructurando la solución en cinco Bounded Contexts (IAM, Fleet & Resource Management, Shipment & Dispatch Operations, Real-Time Tracking & Telemetry, y Incident, Alert & Audit Management), lo que permitió distribuir de forma equilibrada y modular el desarrollo tanto en el frontend (Vue.js 3 con Vite y PrimeVue) como en el backend (ASP.NET Core con persistencia en MySQL). La coordinación se ejecutó a lo largo de los sprints con objetivos definidos, matrices de liderazgo y colaboración, flujo GitFlow y comunicación continua mediante canales asincrónicos.

| Sección | Timing | Descripción |
| :--- | :---: | :--- |
| Testimonio — Christopher | `00:00 – 01:46` | Presentación del equipo AgroFlet. Organización inicial de prioridades, actividades y coordinaciones del equipo. Continuidad técnica, revisión de integración entre componentes, resolución de fallos y ajustes finales para el despliegue en línea. Oportunidad de mejora: mejor distribución de responsabilidades, revisiones más frecuentes, mayor transferencia de conocimiento y delegación con autonomía. |
| Testimonio — César Alca | `01:47 – 03:25` | Investigación cualitativa (*needfinding*) sobre mermas en el transporte agrícola y entrevistas al segmento 1. Modelado de dominio con EventStorming y arquitectura de software bajo el modelo C4. Desarrollo modular en Frontend con GitFlow (vistas y componentes de gestión operativa) y revisiones cruzadas en *pull requests*. Oportunidades de mejora: alinear estrictamente el alcance del documento con el código desplegado y realizar integraciones (*merges*) más tempranas antes del cierre del Sprint. |
| Testimonio — Adriano Centeno | `03:26 – 05:34` | Investigación del transporte agrícola en el Perú, entrevistas a productores mayoristas, User Personas y EventStorming. Liderazgo en *wireframes* y *mockups* de la Landing Page y la aplicación web; participación en Impact Mapping y User Stories. Desarrollo bajo GitFlow: sistema de internacionalización (i18n) con persistencia en navegador, *footer* y página legal en la Landing; módulos de configuración de perfil, cambio de contraseña, selector de idioma y términos de servicio en la app web, además de liderar la consolidación documental. Oportunidad de mejora: sincronizar mejor el reporte con producción para no documentar historias antes de desplegarlas. |
| Testimonio — Bernie Rivas | `05:35 – 06:40` | Diseño de entrevistas de validación, redacción de historias de usuario y apoyo en la documentación del proyecto y despliegue web dentro de los plazos establecidos. Oportunidad de mejora: mayor atención en la revisión de detalles formales y consistencia de la documentación preparada en GitHub. |
| Testimonio — Jose Tello | `06:41 – 08:34` | Investigación sobre transporte agrícola, identidad visual, diseño UX, *wireframes* y *mockups*. Sprint 1: implementación de las secciones de equipo y videos de la Landing Page y apoyo en su publicación. Sprint 2: API simulada con datos de prueba para gestión de flotas (registro y consulta de vehículos y conductores) y actualización de planificación, responsabilidades y *backlog*. Oportunidad de mejora: reuniones cortas durante el Sprint, revisiones más frecuentes, pruebas conjuntas y fechas internas de integración. |

<img src="assets/images/portada_team_agroflet.png" alt="portada_team_agroflet">

**URL Microsoft Stream:** [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d920_upc_edu_pe/IQA-3Obyc8iFT6drAe8XaTjRAaNqj2xve40Insdof1A2CXE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=2t6GAc)

**URL YouTube:** [Ver video](https://youtu.be/B1cmSLfMQEw)
