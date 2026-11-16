# ADR-004: Usar CQRS liviano para el panel de viajes

* **Estado:** Aceptado
* **Fecha:** 2026-10-25
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 4 · **Drivers:** UC-4, QA-2, QA-3, QA-11, QA-5, QA-4

## Contexto y problema

El panel de viajes es lo que más consultan los usuarios. Tiene que responder en menos de 800 ms desde la web y mostrar el primer contenido en menos de 1,4 segundos en el móvil, incluso en los picos y para usuarios de todo el mundo. Hoy el Servicio de Viajes lee y escribe sobre una misma base de datos, que además es un punto único de falla.

¿Cómo hacemos para que el panel responda rápido y siga disponible aunque falle una base de datos o una región entera?

## Factores de decisión

* **QA-2 (Performance):** El panel web debe responder en menos de 800 ms.
* **QA-3 (Performance):** En el móvil el primer contenido debe aparecer en menos de 1,4 segundos.
* **QA-5 (Escalabilidad):** Los picos de consultas no deben saturar la base de datos.
* **QA-4 (Disponibilidad):** La caída de una base de datos o de una región no debe dejar sin servicio al usuario.

## Opciones consideradas

1. Cliente-servidor.
2. CQRS liviano.
3. Service Data Replication.

## Decisión

Opción elegida: **CQRS liviano**, porque separa las lecturas de las escrituras: el panel se lee de la cache y de las read replicas, y la base principal solo recibe escrituras.

Se complementa con tres tácticas de diseño:
1. **Caching en memoria distribuida:** El panel armado de cada usuario se guarda en una cache compartida por todas las instancias.
2. **Read Replicas:** Una base principal para escribir y réplicas de lectura para consultar.
3. **Redundancia geográfica:** El sistema se despliega en dos regiones y, si una cae, se hace failover a la otra.

## Consecuencias

* **Bueno:** Cerca del 90 % de las consultas del panel se responde desde la cache en ~150 ms (100 ms red + 20 ms gateway + 10 ms cache + margen) y el 10 % restante desde read replicas en ~300 ms, muy por debajo de los 800 ms de QA-2.
* **Bueno:** En el pico de 20.000 req/s, solo llegan 2.000 req/s a las read replicas repartidas entre regiones, evitando saturar la base principal (QA-5).
* **Bueno:** Si falla la base principal, una read replica toma su lugar en ~1 min, dentro del tope de 5 min/mes de QA-4.
* **Malo:** Hay más costo de infraestructura: cache distribuida, read replicas y despliegue en dos regiones.
* **Malo:** Después de un cambio, el panel puede mostrar el dato anterior por unos segundos hasta invalidar la cache y actualizar las réplicas.

## Pros y contras de las opciones

### Cliente-servidor
* Bueno, porque es simple y los datos que se leen siempre son los últimos.
* Malo, porque en los picos las consultas compiten con las escrituras sobre la misma base.
* Malo, porque la base de datos es un punto único de falla.

### CQRS liviano
* Bueno, porque las lecturas escalan independientemente de las escrituras.
* Bueno, porque cada parte se optimiza para su función.
* Malo, porque hay que mantener la cache y las réplicas actualizadas.

### Service Data Replication
* Bueno, porque el panel tiene su propia base, separada de la del Servicio de Viajes.
* Malo, porque agrega un servicio y una base más, y hay que sincronizarlos por eventos.
* Malo, porque cuesta más que las read replicas, que la base de datos ya ofrece.

## Más información

* Documentado en: [Iteración 4](Iteracion-4)
* Tácticas con ADR propio: [ADR-011](ADR-011-Tactica-caching-en-memoria-distribuida), [ADR-012](ADR-012-Tactica-read-replicas), [ADR-013](ADR-013-Tactica-redundancia-geografica).
* Ajustado en la [Iteración 6](Iteracion-6): por la residencia de datos, el respaldo de cada base está en la misma región ([ADR-017](ADR-017-Tactica-separar-datos-por-region)). Si cae una región entera, sus usuarios quedan sin servicio hasta que se recupere.