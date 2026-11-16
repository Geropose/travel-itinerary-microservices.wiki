# Vista de componentes y conectores — Trotamundos

**Tipo de vista:** Componentes y conectores (C&C).  
**Alcance:** Arquitectura lógica consolidada después de las iteraciones 1 a 7 de ADD.  
**Responsable de la documentación:** Geronimo, Gonzalo, Facundo, Juan Pedro  
**Estado:** Diseño arquitectónico documentado; esta vista no certifica implementación.

## 1. Propósito

Esta vista documenta cómo se relacionan los componentes principales de Trotamundos, qué responsabilidades tienen y cómo intercambian información. Complementa las vistas de cada iteración ADD al reunirlas en una sola representación. Permite evaluar la relación entre disponibilidad, escalabilidad, rendimiento, interoperabilidad y seguridad.

## 2. Diagrama de componentes y conectores

<img width="3200" alt="vista-ccNueva" src="https://github.com/user-attachments/assets/f79f75e5-5d6c-4e26-acd9-5dba75482541" />

**Nota de interpretación:** es una vista lógica. La redundancia de instancias, el despliegue en dos regiones y la replicación de bases de datos se detallan en las iteraciones 1, 4 y 6. Las bases de datos separadas respetan la decisión de microservicios; el esquema de la figura agrupa réplicas de Viajes para facilitar la lectura. Las flechas resumen relaciones relevantes y no describen la totalidad de las solicitudes posibles.

## 3. Componentes y responsabilidades

| Componente | Responsabilidad principal |
|---|---|
| Aplicación web y aplicación móvil | Presentar el panel y permitir gestionar y consultar los viajes del usuario. |
| Enrutador global y balanceador de carga | Enviar a cada usuario a su región de origen y repartir las solicitudes entre las instancias disponibles; contribuir al escalado. |
| API Gateway | Proporcionar el punto de entrada a los servicios y aplicar un validador de intercepción. |
| Servicio de Autenticación | Autenticar usuarios y emitir JWT. |
| Servicio de Usuarios | Gestionar cuentas, permisos para compartir itinerarios y listas de remitentes permitidos. |
| Servicio de Correo | Examinar buzones autorizados, aplicar filtros, detectar reservas y emitir eventos. |
| Servicio de Integraciones | Integrar proveedores de transporte, alojamiento, agencias y redes sociales mediante adaptadores. |
| Broker de mensajes | Desacoplar productores y consumidores de eventos y amortiguar picos de procesamiento. |
| Servicio de Viajes | Gestionar reservas e itinerarios; consumir eventos, atender el panel y archivar viajes terminados. |
| Caché del panel | Agilizar las lecturas frecuentes del panel; invalidarse al cambiar los datos relevantes. |
| Servicio de Analítica | Procesar datos para consultas analíticas pesadas sin cargar las consultas operativas. |
| Servicio de Asistente Virtual | Resolver consultas de estado, reprogramaciones y problemas menores mediante plug-ins, y derivar casos complejos a la agencia preferida. |
| Bases de datos propias | Almacenar datos del dominio de cada servicio; otros servicios no acceden directamente a ellas. |
| Registro de accesos | Registrar intentos de acceso no autorizado, como parte del diseño de seguridad. |
| Monitor de salud | Revisar periódicamente el estado de cada instancia y reiniciar o sacar de servicio las que no responden. |

## 4. Conectores y mecanismos de comunicación

| Comunicación | Mecanismo | Justificación |
|---|---|---|
| Web/móvil → entrada del sistema | HTTPS y solicitudes síncronas | Consulta y gestión interactiva de viajes. |
| API Gateway → microservicios | HTTP/REST con validación de autenticación/autorización | Enrutamiento y control de acceso. |
| Servicio de Correo → broker | Evento `ReservaDetectada` | Evitar que el procesamiento dependa de una respuesta síncrona de Viajes. |
| Servicio de Integraciones → broker | Evento `ReservaActualizada` | Desacoplar actualizaciones y cancelaciones externas de su persistencia. |
| Servicio de Usuarios → broker → Servicio de Correo | Evento `FiltrosActualizados` | Propagar cambios de filtros de remitentes. |
| Broker → Servicio de Viajes | Entrega asíncrona de eventos | Absorber picos y procesar cambios de forma paralela e idempotente. |
| Servicio de Viajes → caché / BD de Viajes | Lecturas, escrituras e invalidación | Implementar CQRS liviano con caché y réplicas de lectura. |
| Correo / Integraciones → terceros | APIs externas a través de adaptadores | Aislar diferencias entre proveedores y facilitar incorporar otros nuevos. |
| Servicio de Viajes → broker → Analítica | Evento `ViajeActualizado`, anonimizado en cada región | Separar la carga analítica sin sacar datos personales de la región. |
| API Gateway → Servicio de Asistente Virtual | HTTP/REST con validación JWT (si demora más de 3 s, el chat consulta cada 2 s) | Atender consultas conversacionales manteniendo seguridad y tolerancia ante demoras externas. |
| Servicio de Asistente Virtual → Viajes / Integraciones | HTTP/REST propagando el JWT del usuario | Consultar estado y delegar reprogramaciones o derivaciones a terceros sin acoplarse a sus APIs. |

## 5. Decisiones arquitectónicas reflejadas

| Decisión | Manifestación en esta vista | Drivers destacados |
|---|---|---|
| [ADR-001](ADR-001-Estilo-microservicios) — Microservicios | Servicios separados, bases de datos propias y replicación | QA-4, QA-5 |
| [ADR-002](ADR-002-Patron-publish-subscribe) — Publish-Subscribe | Broker y publicación/consumo de eventos | QA-1, QA-5 |
| [ADR-003](ADR-003-Patron-adapter) — Adapter | Adaptadores para APIs de terceros y correo | QA-6, QA-7, QA-10 |
| [ADR-004](ADR-004-Patron-cqrs-liviano) — CQRS liviano | Caché, lecturas desacopladas y réplicas | QA-2, QA-3, QA-4 |
| [ADR-005](ADR-005-Patron-validador-de-intercepcion) — Validador de Intercepción | Autenticación y validadores en Gateway y servicios | QA-8, QA-9 |
| [ADR-016](ADR-016-Patron-service-data-replication) — Service Data Replication | Analítica alimentada por eventos anonimizados | UC-7, CONST-6 |
| [ADR-018](ADR-018-Patron-plug-in) — Plug-in | Asistente virtual con un plug-in por tipo de consulta | UC-8, QA-12 |

## 6. Consideraciones y límites de la vista

- **Seguridad:** la autorización debe comprobarse tanto en la entrada como en el servicio que accede a la información. Para consultar un itinerario compartido se verifican las personas designadas.
- **Consistencia:** los eventos pueden duplicarse; el Servicio de Viajes debe procesarlos de modo idempotente. Las lecturas desde caché y réplicas pueden tener demoras de propagación.
- **Disponibilidad:** las instancias redundantes y las read replicas en otro centro de datos de la misma región son decisiones de diseño cuya efectividad deberá validarse con pruebas. Si cae una región entera, sus usuarios quedan sin servicio hasta que se recupere (Iteración 6).
- **Atributos no visibles por completo:** internacionalización y funcionalidades avanzadas requieren vistas o especificaciones adicionales.
- **Iteraciones 6 y 7:** la analítica anonimizada (eventos `ViajeActualizado` sin datos personales) y el asistente virtual (plug-ins con degradación controlada) ya están incluidos tanto en el diagrama como en las tablas de esta vista.

## 7. Referencias internas
- [Análisis inicial](An%C3%A1lisis-inicial)
- [Iteración 1](Iteracion-1), [Iteración 2](Iteracion-2), [Iteración 3](Iteracion-3), [Iteración 4](Iteracion-4), [Iteración 5](Iteracion-5), [Iteración 6](Iteracion-6), [Iteración 7](Iteracion-7)
- [Diagramas de secuencia](Diagrama-de-secuencia)

