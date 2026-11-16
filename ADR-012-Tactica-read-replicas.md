# ADR-012: Usar read replicas en la base de datos de viajes

* **Estado:** Aceptado
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 4 · **Drivers:** QA-4, QA-5

## Contexto y problema

La base de datos de viajes recibe las escrituras (reservas nuevas, cambios, gestión manual) y las lecturas del panel que no están en la cache. Además, es un punto único de falla: si se cae, recuperarla desde un respaldo lleva más de 30 minutos y QA-4 permite solo 5 minutos por mes.

¿Cómo repartimos las lecturas y evitamos que la base sea un punto único de falla?

## Factores de decisión

* **QA-4 (Disponibilidad):** si falla la base principal, otra tiene que tomar su lugar en menos de 5 minutos.
* **QA-5 (Escalabilidad):** las 2.000 lecturas por segundo que no resuelve la cache no deben competir con las escrituras.

## Opciones consideradas

1. Una sola base de datos más potente (escalado vertical).
2. Read replicas.
3. Replicación con escritura en todas las copias.

## Decisión

Opción elegida: **Read replicas**, porque la base principal recibe solo las escrituras y las réplicas responden las lecturas. Hay una read replica en cada región. Si la base principal falla, una réplica pasa a ser la principal (failover) en alrededor de 1 minuto.

En la [Iteración 6](Iteracion-6) esta decisión se ajusta por la residencia de datos (CONST-6): cada región tiene su propia base principal y su read replica está en otro centro de datos de la misma región ([ADR-017](ADR-017-Tactica-separar-datos-por-region)).

## Consecuencias

* **Bueno:** Las lecturas se reparten entre las réplicas y no compiten con las escrituras (QA-5).
* **Bueno:** La caída de la base principal se resuelve en 1 minuto, dentro de los 5 minutos por mes (QA-4).
* **Malo:** Una réplica puede tardar alrededor de 1 segundo en recibir un cambio.
* **Malo:** Más bases de datos implican más costo.

## Pros y contras de las opciones

### Una sola base de datos más potente
* Bueno, porque los datos siempre son los últimos y no hay nada que sincronizar.
* Malo, porque sigue siendo un punto único de falla.
* Malo, porque tiene un límite de capacidad.

### Read replicas
* Bueno, porque la base de datos ya ofrece la replicación: no hay que programarla.
* Bueno, porque una réplica sirve como respaldo de la principal.
* Malo, porque las réplicas tienen un pequeño atraso.

### Replicación con escritura en todas las copias
* Bueno, porque cada región escribe en su propia copia, sin viajar a otra región.
* Malo, porque dos regiones pueden cambiar la misma reserva a la vez y hay que resolver los conflictos.
* Malo, porque es mucho más complejo de operar.

## Más información

* Documentado en: [Iteración 4](Iteracion-4), táctica 2.
* Relacionado con: [ADR-004](ADR-004-Patron-cqrs-liviano), [ADR-013](ADR-013-Tactica-redundancia-geografica), [ADR-017](ADR-017-Tactica-separar-datos-por-region).
