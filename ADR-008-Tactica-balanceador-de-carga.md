# ADR-008: Usar un balanceador de carga con escalado horizontal

* **Estado:** Aceptado
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 1 · **Drivers:** QA-5, QA-4

## Contexto y problema

Trotamundos tiene 2 millones de usuarios activos por semana. Ante un evento disruptivo, como una tormenta que cancela vuelos, muchos usuarios entran al mismo tiempo. Suponemos que en el pico hay 200.000 usuarios a la vez, con una solicitud cada 10 segundos: unas 20.000 solicitudes por segundo.

¿Cómo repartimos esas solicitudes y cómo crecemos en los picos?

## Factores de decisión

* **QA-5 (Escalabilidad):** atender el pico de 20.000 solicitudes por segundo sin dejar de cumplir QA-2.
* **QA-4 (Disponibilidad):** no enviar solicitudes a instancias caídas.

## Opciones consideradas

1. Escalado vertical (servidores más grandes).
2. Balanceador de carga con escalado horizontal.
3. Sin balanceador (cada aplicación elige a qué instancia llamar).

## Decisión

Opción elegida: **Balanceador de carga con escalado horizontal**, porque reparte las solicitudes entre las instancias y permite agregar instancias en los picos. Si una instancia atiende 500 solicitudes por segundo, el servicio más cargado necesita 40 instancias en el pico. El escalado automático agrega instancias cuando el uso de procesador supera el 70 % y las saca cuando baja; el balanceador les empieza a enviar solicitudes apenas están listas. El balanceador también está replicado.

## Consecuencias

* **Bueno:** En un pico se agregan instancias en 2 o 3 minutos, sin intervención manual (QA-5).
* **Bueno:** Usa la información del monitor de salud para no enviar tráfico a instancias caídas (QA-4).
* **Malo:** Los servicios no pueden guardar estado en memoria.
* **Malo:** Mientras se agregan instancias (2 o 3 minutos), las que ya están pueden responder más lento.

## Pros y contras de las opciones

### Escalado vertical
* Bueno, porque no hay que repartir la carga: un solo servidor más potente.
* Malo, porque tiene un límite: no existe un servidor que atienda 20.000 solicitudes por segundo de forma confiable.
* Malo, porque un solo servidor es un punto único de falla.

### Balanceador de carga con escalado horizontal
* Bueno, porque crece agregando instancias, sin límite práctico.
* Bueno, porque se combina con la redundancia activa y el monitor de salud.
* Malo, porque el balanceador tiene que replicarse para no ser un punto único de falla.

### Sin balanceador
* Bueno, porque no agrega ningún componente.
* Malo, porque las aplicaciones tienen que conocer todas las instancias y enterarse cuando una cae.
* Malo, porque la carga no se reparte de forma pareja.

## Más información

* Documentado en: [Iteración 1](Iteracion-1), táctica 3.
* Relacionado con: [ADR-001](ADR-001-Estilo-microservicios), [ADR-006](ADR-006-Tactica-redundancia-activa).
