# ADR-011: Usar caching en memoria distribuida para el panel

* **Estado:** Propuesto
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 4 · **Drivers:** QA-2, QA-5

## Contexto y problema

El panel de viajes es lo más consultado del sistema. En el pico llegan unas 20.000 solicitudes por segundo, y QA-2 pide que el panel responda en menos de 800 ms. Si cada consulta arma el panel leyendo la base de datos, la base se convierte en el cuello de botella.

¿Cómo respondemos el panel sin ir a la base de datos en cada consulta?

## Factores de decisión

* **QA-2 (Performance):** el panel tiene que responder en menos de 800 ms.
* **QA-5 (Escalabilidad):** en el pico, la base de datos no puede recibir las 20.000 consultas por segundo.
* **Consistencia:** después de un cambio, el panel no puede quedar desactualizado por mucho tiempo.

## Opciones consideradas

1. Sin cache.
2. Cache local en cada instancia del Servicio de Viajes.
3. Caching en memoria distribuida.

## Decisión

Opción elegida: **Caching en memoria distribuida**, porque todas las instancias del Servicio de Viajes comparten la misma cache: el panel que armó una instancia lo aprovechan las demás. Se complementa con la **invalidación inmediata de cache**: cuando cambia un viaje, se borra el panel de ese usuario y la siguiente consulta lo vuelve a armar.

Estimamos que cerca del 90 % de las consultas se responde desde la cache: el panel tarda unos 150 ms y a las read replicas llegan solo 2.000 consultas por segundo.

## Consecuencias

* **Bueno:** El panel responde en unos 150 ms, muy por debajo de los 800 ms (QA-2).
* **Bueno:** La carga sobre la base de datos baja a la décima parte (QA-5).
* **Malo:** La cache es un componente más que hay que operar y replicar.
* **Malo:** La primera consulta de cada usuario no está en la cache y tarda más (unos 300 ms).

## Pros y contras de las opciones

### Sin cache
* Bueno, porque los datos siempre son los últimos y no hay nada más que operar.
* Malo, porque todas las consultas llegan a la base de datos y en el pico la saturan.

### Cache local en cada instancia
* Bueno, porque es la opción más rápida: la cache está en la misma memoria del servicio.
* Malo, porque cada instancia tiene su propia copia: con 40 instancias, el mismo panel se arma hasta 40 veces.
* Malo, porque al cambiar un viaje hay que invalidar la cache en todas las instancias.

### Caching en memoria distribuida
* Bueno, porque todas las instancias comparten la cache y se invalida en un solo lugar.
* Malo, porque cada consulta a la cache pasa por la red (unos pocos milisegundos).

## Más información

* Documentado en: [Iteración 4](Iteracion-4), táctica 1.
* Relacionado con: [ADR-004](ADR-004-Patron-cqrs-liviano), [ADR-012](ADR-012-Tactica-read-replicas).
