# ADR-013: Usar redundancia geográfica

* **Estado:** Propuesto
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 4 · **Drivers:** QA-4, QA-11, QA-2

## Contexto y problema

Trotamundos se usa en todo el mundo (QA-11) y tiene que soportar la caída de un centro de datos entero (QA-4). Si todo corre en un solo centro de datos, un corte de energía o de red deja a todos los usuarios sin servicio, y los usuarios lejanos tienen más latencia.

¿Dónde desplegamos el sistema para soportar la caída de un centro de datos y estar cerca de los usuarios?

## Factores de decisión

* **QA-4 (Disponibilidad):** la caída de un centro de datos no debe superar los 5 minutos por mes.
* **QA-11 (Usabilidad):** el sistema opera en el mercado internacional.
* **QA-2 (Performance):** usuarios de otros países también tienen que ver el panel en menos de 800 ms.

## Opciones consideradas

1. Una sola región.
2. Redundancia geográfica con las dos regiones atendiendo.
3. Segunda región en espera (redundancia pasiva).

## Decisión

Opción elegida: **Redundancia geográfica con las dos regiones atendiendo**, porque cada usuario usa la región más cercana y, si un centro de datos cae, el enrutador global lo detecta en unos 30 segundos y envía el tráfico a otro.

En la [Iteración 6](Iteracion-6) esta decisión se ajusta por la residencia de datos (CONST-6): los datos personales no se copian a otra región, así que cada región tiene dos centros de datos y la read replica de respaldo está en el otro centro de datos de la misma región ([ADR-017](ADR-017-Tactica-separar-datos-por-region)).

## Consecuencias

* **Bueno:** La caída de un centro de datos se resuelve en alrededor de 30 segundos (QA-4).
* **Bueno:** Los usuarios de otros países tienen menos latencia (QA-2, QA-11).
* **Malo:** Duplica la infraestructura y su costo.
* **Malo:** Hay que mantener las dos regiones con la misma versión del sistema.

## Pros y contras de las opciones

### Una sola región
* Bueno, porque es lo más simple y barato.
* Malo, porque la caída de esa región deja a todos sin servicio.
* Malo, porque los usuarios lejanos tienen 150 ms más de latencia en cada solicitud.

### Redundancia geográfica con las dos regiones atendiendo
* Bueno, porque las dos regiones trabajan siempre, así que se sabe que funcionan.
* Bueno, porque también reduce la latencia.
* Malo, porque cuesta el doble.

### Segunda región en espera
* Bueno, porque la región de espera puede tener menos servidores y cuesta menos.
* Malo, porque encender la región de espera lleva minutos y puede fallar justo cuando se la necesita.
* Malo, porque no reduce la latencia de los usuarios lejanos.

## Más información

* Documentado en: [Iteración 4](Iteracion-4), táctica 3.
* Relacionado con: [ADR-004](ADR-004-Patron-cqrs-liviano), [ADR-012](ADR-012-Tactica-read-replicas), [ADR-017](ADR-017-Tactica-separar-datos-por-region).
