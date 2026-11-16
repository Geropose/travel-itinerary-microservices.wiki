# Trotamundos — TPE Diseño de Sistemas de Software

Diseño de la arquitectura del sistema **Trotamundos** aplicando el método **ADD** (Attribute-Driven
Design). Las decisiones se registran como **ADRs en formato MADR**.

## Integrantes

| Integrante |
|---|
| Belmonte Facundo |
| Pose Geronimo |
| Hobiague Juan Pedro |
| De caseres Gonzalo |

## Análisis inicial

[Análisis inicial](An%C3%A1lisis-inicial): diagrama de contexto, requerimientos (UC), atributos de calidad (QA),
restricciones, escenarios SEI y árbol de utilidad.

## Iteraciones de ADD

| Iteración | Tema | Drivers | Decisión | Estado |
|---|---|---|---|---|
| [Iteración 1](Iteracion-1) | Estructura general del sistema | CRN-1, QA-4, QA-5, CONST-1 | [ADR-001](ADR-001-Estilo-microservicios) | Terminada |
| [Iteración 2](Iteracion-2) | Actualización automática de viajes | UC-1, UC-5, QA-1, QA-5 | [ADR-002](ADR-002-Patron-publish-subscribe) | Terminada |
| [Iteración 3](Iteracion-3) | Integraciones con terceros | UC-3, UC-6, QA-6, QA-7, QA-10, QA-1 | [ADR-003](ADR-003-Patron-adapter) | Terminada |
| [Iteración 4](Iteracion-4) | Panel web y móvil | UC-4, QA-2, QA-3, QA-11, QA-5, QA-4 | [ADR-004](ADR-004-Patron-cqrs-liviano) | Terminada |
| [Iteración 5](Iteracion-5) | Seguridad y privacidad | UC-2, QA-8, QA-9, QA-7 | [ADR-005](ADR-005-Patron-validador-de-intercepcion) | Terminada |
| [Iteración 6](Iteracion-6) | Analítica y residencia de datos | UC-7, CONST-6, QA-2, QA-5, QA-4 | [ADR-016](ADR-016-Patron-service-data-replication) | Terminada |
| [Iteración 7](Iteracion-7) | Asistente virtual | UC-8, UC-6, QA-12, QA-4, QA-9 | [ADR-018](ADR-018-Patron-plug-in) | Terminada |


## Decisiones de arquitectura (ADRs)

| ADR | Decisión | Iteración |
|---|---|---|
| [ADR-001](ADR-001-Estilo-microservicios) | Usar microservicios como estilo arquitectónico | 1 |
| [ADR-002](ADR-002-Patron-publish-subscribe) | Usar Publish-Subscribe para las actualizaciones de reservas | 2 |
| [ADR-003](ADR-003-Patron-adapter) | Usar Adapter para las integraciones con terceros | 3 |
| [ADR-004](ADR-004-Patron-cqrs-liviano) | Usar CQRS liviano para el panel de viajes | 4 |
| [ADR-005](ADR-005-Patron-validador-de-intercepcion) | Usar Validador de Intercepción para la seguridad del sistema | 5 |
| [ADR-006](ADR-006-Tactica-redundancia-activa) | Usar redundancia activa en los microservicios | 1 |
| [ADR-007](ADR-007-Tactica-ping-echo) | Detectar fallas con Ping-echo | 1 |
| [ADR-008](ADR-008-Tactica-balanceador-de-carga) | Usar un balanceador de carga con escalado horizontal | 1 |
| [ADR-009](ADR-009-Tactica-introducir-concurrencia) | Introducir concurrencia en el procesamiento de correos y eventos | 2 |
| [ADR-010](ADR-010-Tactica-priorizar-eventos-y-notificaciones-push) | Priorizar eventos y usar notificaciones push para examinar los buzones | 2 |
| [ADR-011](ADR-011-Tactica-caching-en-memoria-distribuida) | Usar caching en memoria distribuida para el panel | 4 |
| [ADR-012](ADR-012-Tactica-read-replicas) | Usar read replicas en la base de datos de viajes | 4 |
| [ADR-013](ADR-013-Tactica-redundancia-geografica) | Usar redundancia geográfica | 4 |
| [ADR-014](ADR-014-Tactica-autenticacion-centralizada-jwt) | Usar autenticación centralizada con JWT | 5 |
| [ADR-015](ADR-015-Tactica-acceso-al-correo-con-oauth) | Acceder al correo con OAuth de solo lectura | 5 |
| [ADR-016](ADR-016-Patron-service-data-replication) | Usar Service Data Replication por eventos para la analítica | 6 |
| [ADR-017](ADR-017-Tactica-separar-datos-por-region) | Separar los datos personales por región | 6 |
| [ADR-018](ADR-018-Patron-plug-in) | Usar Plug-in para el asistente virtual | 7 |
| [ADR-019](ADR-019-Tactica-degradacion-controlada) | Usar degradación controlada en el asistente virtual | 7 |

## Vistas arquitectónicas

| Vista | Página |
|---|---|
| Contexto | [Análisis inicial](An%C3%A1lisis-inicial) |
| Componentes y conectores | [Vista de componentes y conectores](Vista-de-componentes-y-conectores) (y el Paso 6 de cada iteración) |
| Secuencia | [Diagramas de secuencia](Diagrama-de-secuencia) |
| Módulos | [Vista de módulos](Vista-de-modulos) |
| Despliegue | [Vista de despliegue](Vista-de-despliegue) |
