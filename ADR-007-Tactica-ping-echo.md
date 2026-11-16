# ADR-007: Detectar fallas con Ping-echo

* **Estado:** Propuesto
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 1 · **Drivers:** QA-4

## Contexto y problema

Con la redundancia activa ([ADR-006](ADR-006-Tactica-redundancia-activa)) cada servicio tiene varias instancias, pero alguien tiene que darse cuenta de que una instancia dejó de responder para sacarla del balanceador y reiniciarla. Si la falla se descubre recién cuando los usuarios se quejan, pasan minutos con solicitudes que fallan.

¿Cómo detectamos rápido que una instancia dejó de funcionar?

## Factores de decisión

* **QA-4 (Disponibilidad):** la falla tiene que detectarse en segundos para que el tráfico vaya a las instancias sanas.
* **Simplicidad:** que no haya que programar la detección dentro de cada servicio.

## Opciones consideradas

1. Sin monitoreo (detectar la falla por los errores de los usuarios).
2. Heartbeat.
3. Ping-echo.

## Decisión

Opción elegida: **Ping-echo**, porque el monitor de salud pregunta y solo recibe respuesta si la instancia realmente puede atender. El monitor hace un ping cada 5 segundos. Si una instancia no responde 3 veces seguidas (15 segundos), la saca del balanceador y la reinicia.

## Consecuencias

* **Bueno:** Una instancia caída se detecta en 15 segundos y deja de recibir tráfico (QA-4).
* **Bueno:** Los servicios solo tienen que ofrecer una ruta que responda al ping; no programan nada más.
* **Malo:** Suma tráfico de control: un ping cada 5 segundos por instancia.
* **Malo:** Si la red se pone lenta, el monitor puede sacar una instancia sana (falso positivo).

## Pros y contras de las opciones

### Sin monitoreo
* Bueno, porque no agrega ningún componente.
* Malo, porque las fallas se descubren cuando los usuarios ya tienen errores, y eso puede llevar minutos.

### Heartbeat
* Bueno, porque el monitor no tiene que preguntar: cada instancia envía una señal periódica.
* Malo, porque una instancia colgada puede seguir enviando la señal y parecer sana.
* Malo, porque hay que programar el envío de la señal en cada servicio.

### Ping-echo
* Bueno, porque la respuesta indica que la instancia realmente atiende.
* Bueno, porque el control está en un solo lugar, el monitor de salud.
* Malo, porque suma tráfico de control y puede dar falsos positivos.

## Más información

* Documentado en: [Iteración 1](Iteracion-1), táctica 2.
* Relacionado con: [ADR-001](ADR-001-Estilo-microservicios), [ADR-006](ADR-006-Tactica-redundancia-activa).
