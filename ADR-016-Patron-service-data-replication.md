# ADR-016: Usar Service Data Replication por eventos para la analítica

* **Estado:** Aceptado
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 6 · **Drivers:** UC-7, CONST-6, QA-2, QA-5

## Contexto y problema

El equipo de datos necesita ejecutar consultas pesadas sobre tendencias, destinos y cancelaciones de todos los viajes (UC-7). Desde la Iteración 1, el Servicio de Analítica tiene una copia periódica de los datos, pero nunca definimos de dónde los saca ni cómo hace para no afectar al panel. Además, los datos personales no pueden salir de la región de origen del usuario (CONST-6).

¿De dónde saca sus datos el Servicio de Analítica?

## Factores de decisión

* **UC-7 (Analítica):** consultas pesadas sobre el histórico de todos los viajes.
* **QA-2 (Performance):** el panel tiene que seguir respondiendo en menos de 800 ms mientras corren las consultas.
* **CONST-6 (Residencia de datos):** los datos personales no salen de la región de origen.
* **QA-5 (Escalabilidad):** las consultas recorren los datos de 15 millones de cuentas.

## Opciones consideradas

1. Shared database.
2. Copia periódica (ETL).
3. Service Data Replication por eventos.

## Decisión

Opción elegida: **Service Data Replication por eventos**, porque el Servicio de Analítica arma su propia base con el evento "ViajeActualizado", que el Servicio de Viajes publica en el broker cada vez que guarda un cambio, sin tocar las bases de los demás servicios.

Se complementa con tres tácticas de diseño:
1. **Separar los datos por región:** los datos personales quedan en la región de origen del usuario ([ADR-017](ADR-017-Tactica-separar-datos-por-region)).
2. **Anonimizar los datos:** un anonimizador en cada región quita los datos personales y reemplaza el número de reserva por un código antes de enviarlos a la base de analítica.
3. **Map-Reduce:** las consultas pesadas se dividen y se ejecutan en paralelo.

## Consecuencias

* **Bueno:** Las consultas pesadas no le suman carga al panel, que sigue respondiendo en 175 a 325 ms (< 800 ms de QA-2); sobre un histórico estimado de 180 millones de reservas (15 M cuentas × 4 reservas/año × 3 años), 50 procesadores Map-Reduce a 1 M/min terminan una consulta en ~4 minutos.
* **Bueno:** Los datos de analítica llegan con minutos de atraso y no tienen información personal (CONST-6).
* **Malo:** La base de analítica guarda todo el histórico y crece mucho.
* **Malo:** Un dato puede tardar unos minutos en aparecer en analítica.

## Pros y contras de las opciones

### Shared database
* Bueno, porque no hay que copiar datos y siempre son los últimos.
* Malo, porque las consultas pesadas compiten con el panel por las mismas bases.
* Malo, porque analítica vería datos personales de todas las regiones.

### Copia periódica (ETL)
* Bueno, porque es simple y corre de noche.
* Malo, porque los datos tienen hasta 24 horas de atraso.
* Malo, porque lee todas las bases de golpe.

### Service Data Replication por eventos
* Bueno, porque reutiliza el broker: solo se suma un evento.
* Bueno, porque no toca las bases de los demás servicios.
* Malo, porque hay consistencia eventual entre los servicios y analítica.

## Más información

* Documentado en: [Iteración 6](Iteracion-6).
* Relacionado con: [ADR-002](ADR-002-Patron-publish-subscribe), [ADR-017](ADR-017-Tactica-separar-datos-por-region).
