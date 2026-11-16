# ADR-002: Usar Publish-Subscribe para las actualizaciones de reservas

* **Estado:** Aceptado
* **Fecha:** 2026-10-25
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 2 · **Drivers:** UC-1, UC-5, QA-1, QA-5

## Contexto y problema

En la Iteración 1 el Servicio de Correo y el Servicio de Integraciones le envían las reservas al Servicio de Viajes con llamadas síncronas. Si el Servicio de Viajes está lento o caído, los otros servicios se frenan o pierden la reserva, y en un pico todas las llamadas llegan juntas y lo pueden saturar.

¿Cómo hacemos llegar las reservas y sus cambios al Servicio de Viajes para que se vean en la aplicación dentro de los 5 minutos?

## Factores de decisión

* **QA-1 (Performance):** Las actualizaciones deben verse en la aplicación dentro de los 5 minutos posteriores a su generación.
* **QA-5 (Escalabilidad):** Los picos de actualizaciones no deben saturar al Servicio de Viajes.
* **UC-1 (Procesamiento de correo):** Las reservas detectadas en los correos no se pueden perder.
* **UC-5 (Ciclo de vida del viaje):** Las reservas tienen que llegar al Servicio de Viajes para agruparse por viaje.

## Opciones consideradas

1. Cliente-Servidor (llamada síncrona).
2. Publish-Subscribe (con broker de mensajes).
3. Shared data (base de datos compartida).

## Decisión

Opción elegida: **Publish-Subscribe**, porque desacopla a quien detecta la reserva de quien la guarda y permite absorber los picos encolando los eventos en el broker.

Se complementa con tres tácticas de diseño:
1. **Introducir concurrencia:** Varios procesadores de correo y varios consumidores de eventos trabajan en paralelo.
2. **Priorizar eventos:** Los buzones de usuarios con viajes próximos se examinan más seguido.
3. **Planificar recursos:** El archivado de viajes terminados es una tarea programada nocturna.

## Consecuencias

* **Bueno:** Si el Servicio de Viajes se cae, los eventos esperan en el broker y no se pierden.
* **Bueno:** Los picos quedan encolados y se procesan agregando consumidores.
* **Malo:** Se agrega un componente nuevo, el broker, que hay que operar y replicar.
* **Malo:** La reserva tarda unos segundos en aparecer y un evento puede llegar dos veces, así que hay que ignorar los repetidos.

## Pros y contras de las opciones

### Cliente-Servidor
* Bueno, porque es simple de entender y de programar.
* Bueno, porque el que llama sabe enseguida si la reserva se guardó.
* Malo, porque si el Servicio de Viajes falla, el que llama se frena o pierde la reserva.
* Malo, porque en un pico todas las llamadas llegan juntas al Servicio de Viajes.

### Publish-Subscribe
* Bueno, porque los servicios no dependen entre sí y los eventos no se pierden.
* Bueno, porque permite sumar nuevos consumidores sin modificar a quien publica.
* Malo, porque agrega el broker y una pequeña demora hasta que se consume el evento.

### Shared data
* Bueno, porque la reserva se guarda al instante, sin broker ni llamadas entre servicios.
* Malo, porque rompe la regla de que cada microservicio tiene su propia base de datos.
* Malo, porque un cambio en la base obliga a modificar tres servicios.

## Más información

* Documentado en: [Iteración 2](Iteracion-2)
* Tácticas con ADR propio: [[ADR-009](https://github.com/facubelmonte/Trabajo-especial-trotamundos/wiki/ADR-002-Patron-publish-subscribe/ADR-009-Tactica-introducir-concurrencia)](ADR-009-Tactica-introducir-concurrencia), [[ADR-010](https://github.com/facubelmonte/Trabajo-especial-trotamundos/wiki/ADR-002-Patron-publish-subscribe/ADR-010-Tactica-priorizar-eventos-y-notificaciones-push)](ADR-010-Tactica-priorizar-eventos-y-notificaciones-push).