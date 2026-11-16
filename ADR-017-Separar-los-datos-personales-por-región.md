# ADR-017: Separar los datos personales por región

* **Estado:** Aceptado
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 6 · **Drivers:** CONST-6, QA-4, QA-2

## Contexto y problema

Trotamundos se usa en todo el mundo y las leyes de protección de datos de varios países (por ejemplo, GDPR en Europa o la Ley 25.326 en Argentina) restringen que los datos personales se copien fuera del país o de la región del usuario. Para no depender de cada ley, CONST-6 pide guardarlos siempre en la región del usuario. En la Iteración 4 la base principal estaba en una sola región y su read replica en la otra, así que los datos personales se copiaban entre regiones.

¿Dónde guardamos los datos personales de cada usuario?

## Factores de decisión

* **CONST-6 (Residencia de datos):** los datos personales no salen de la región de origen del usuario.
* **QA-4 (Disponibilidad):** la caída de un centro de datos no debe superar los 5 minutos por mes.
* **QA-2 (Performance):** el panel tiene que responder en menos de 800 ms, también para usuarios de viaje en otra región.

## Opciones consideradas

1. Una base global con todos los usuarios (como en la Iteración 4).
2. Separar los datos por región, con la read replica de respaldo en la otra región.
3. Separar los datos por región, con la read replica de respaldo en otro centro de datos de la misma región.

## Decisión

Opción elegida: **Separar los datos por región, con la read replica de respaldo en otro centro de datos de la misma región**. Cada usuario tiene una región de origen, la región donde se registró. Cada región tiene su propia base principal con sus usuarios, y una read replica en un segundo centro de datos de la misma región. La región de origen viaja dentro del JWT y el enrutador global envía a cada usuario a su región. Antes de iniciar sesión todavía no hay JWT: la aplicación recuerda la región del usuario y la envía al iniciar sesión. En un dispositivo nuevo, el inicio de sesión va a la región más cercana y, si la cuenta no está ahí, se reenvía a la otra región; los datos solo pasan, no se guardan.

## Consecuencias

* **Bueno:** Los datos personales nunca salen de su región (CONST-6).
* **Bueno:** La caída de un centro de datos se resuelve igual que antes: la read replica del otro centro de datos pasa a ser la principal en alrededor de 1 minuto (QA-4).
* **Malo:** Un usuario de viaje en otra región suma unos 150 ms por solicitud; su panel tarda como máximo 475 ms, todavía menos de 800 ms (QA-2).
* **Malo:** Si cae una región entera, con sus dos centros de datos, sus usuarios quedan sin servicio hasta que se recupere. Lo aceptamos porque es muy poco probable.

## Pros y contras de las opciones

### Una base global con todos los usuarios
* Bueno, porque es lo más simple y no hay que saber la región de cada usuario.
* Malo, porque no cumple CONST-6: los datos de todos los usuarios están en una sola región.

### Separar por región, respaldo en la otra región
* Bueno, porque soporta la caída de una región entera.
* Malo, porque no cumple CONST-6: la copia de respaldo saca los datos de la región.

### Separar por región, respaldo en la misma región
* Bueno, porque cumple CONST-6 y soporta la caída de un centro de datos.
* Malo, porque no soporta la caída de una región entera.

## Más información

* Documentado en: [Iteración 6](Iteracion-6), táctica 1.
* Ajusta a: [ADR-012](ADR-012-Tactica-read-replicas) y [ADR-013](ADR-013-Tactica-redundancia-geografica).
