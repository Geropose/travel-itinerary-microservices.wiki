# ADR-009: Introducir concurrencia en el procesamiento de correos y eventos

* **Estado:** Propuesto
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 2 · **Drivers:** QA-1, QA-5

## Contexto y problema

Ante un evento disruptivo llegan muchas actualizaciones juntas. Si una tormenta cancela 50.000 vuelos y cada vuelo afecta a 10 reservas de Trotamundos, hay que procesar unas 500.000 actualizaciones. QA-1 pide que cada cambio se vea en menos de 5 minutos.

¿Cómo procesamos esa cantidad de correos y eventos a tiempo?

## Factores de decisión

* **QA-1 (Performance):** cada actualización tiene que verse en menos de 5 minutos.
* **QA-5 (Escalabilidad):** absorber los picos de actualizaciones por eventos disruptivos.

## Opciones consideradas

1. Procesamiento secuencial (un solo proceso, uno detrás de otro).
2. Introducir concurrencia (varios procesos en paralelo).
3. Escalado vertical (un solo proceso en un servidor más potente).

## Decisión

Opción elegida: **Introducir concurrencia**, porque varios procesadores de correo y varios consumidores de eventos trabajan en paralelo. Si cada consumidor procesa 100 eventos por segundo, con 50 consumidores (5.000 por segundo) las 500.000 actualizaciones se procesan en 100 segundos.

## Consecuencias

* **Bueno:** El pico de la tormenta se procesa en menos de 2 minutos, dentro de los 5 que pide QA-1.
* **Bueno:** En un pico más grande se agregan más consumidores sin cambiar el diseño (QA-5).
* **Malo:** Dos consumidores no pueden trabajar sobre la misma reserva al mismo tiempo: los eventos de una misma reserva van siempre al mismo consumidor.
* **Malo:** Más procesos implican más consumo de recursos durante el pico.

## Pros y contras de las opciones

### Procesamiento secuencial
* Bueno, porque es lo más simple y no hay problemas de concurrencia.
* Malo, porque con 100 eventos por segundo las 500.000 actualizaciones tardan 83 minutos.

### Introducir concurrencia
* Bueno, porque el tiempo baja casi en proporción a la cantidad de procesos.
* Bueno, porque se adapta a la carga agregando o sacando procesos.
* Malo, porque hay que ordenar los eventos de una misma reserva.

### Escalado vertical
* Bueno, porque no hay que repartir el trabajo.
* Malo, porque un solo proceso tiene un límite y no alcanza para el pico.
* Malo, porque si ese proceso falla, se frena todo.

## Más información

* Documentado en: [Iteración 2](Iteracion-2), táctica 1.
* Relacionado con: [ADR-002](ADR-002-Patron-publish-subscribe).
