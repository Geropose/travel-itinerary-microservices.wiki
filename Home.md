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

El módulo avanzado (UC-8) queda para la 2.ª entrega.

## Decisiones de arquitectura (ADRs)

| ADR | Decisión | Iteración |
|---|---|---|
| [ADR-001](ADR-001-Estilo-microservicios) | Usar microservicios como estilo arquitectónico | 1 |
| [ADR-002](ADR-002-Patron-publish-subscribe) | Usar Publish-Subscribe para las actualizaciones de reservas | 2 |
| [ADR-003](ADR-003-Patron-adapter) | Usar Adapter para las integraciones con terceros | 3 |
| [ADR-004](ADR-004-Patron-cqrs-liviano) | Usar CQRS liviano para el panel de viajes | 4 |
| [ADR-005](ADR-005-Patron-validador-de-intercepcion) | Usar Validador de Intercepción para la seguridad del sistema | 5 |

## Vistas arquitectónicas

| Vista | Página |
|---|---|
| Contexto | [Análisis inicial](An%C3%A1lisis-inicial) |
| Componentes y conectores | [Vista de componentes y conectores](Vista-de-componentes-y-conectores) (y el Paso 6 de cada iteración) |
| Secuencia | [Diagramas de secuencia](Diagrama-de-secuencia) |
| Módulos | [Vista de módulos](Vista-de-modulos) |
| Despliegue | [Vista de despliegue](Vista-de-despliegue) |
