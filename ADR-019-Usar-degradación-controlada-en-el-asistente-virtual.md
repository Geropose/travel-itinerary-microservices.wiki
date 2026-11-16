# ADR-019: Usar degradación controlada en el asistente virtual

* **Estado:** Propuesto
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 7 · **Drivers:** QA-4, UC-8, UC-6

## Contexto y problema

El asistente virtual depende de otros servicios: el Servicio de Viajes para consultar el estado y el Servicio de Integraciones para reprogramar y derivar. Además, el asistente mismo puede fallar. QA-4 pide que el sistema siga accesible, y un usuario con un problema en su viaje no puede quedarse sin ninguna respuesta.

¿Qué hace el asistente cuando él o un servicio del que depende no responde?

## Factores de decisión

* **QA-4 (Disponibilidad):** una falla del asistente no puede afectar al resto del sistema.
* **UC-6 (Resolución de problemas):** el usuario siempre tiene que poder llegar a su agencia.
* **UC-8 (Asistente virtual):** el asistente tiene que seguir resolviendo lo que sí puede.

## Opciones consideradas

1. Mostrar un mensaje de error genérico.
2. Degradación controlada.
3. Derivar todo a la agencia mientras dure la falla.

## Decisión

Opción elegida: **Degradación controlada**, porque cada plug-in sabe qué hacer si el servicio que necesita no responde, y el resto del asistente sigue funcionando:

* Si un servicio no responde en 2 segundos, el plug-in le avisa al usuario que esa función no está disponible y le ofrece derivar el caso a la agencia.
* Los problemas menores se siguen respondiendo, porque sus respuestas están en la configuración del asistente.
* Si el asistente entero no responde, la aplicación oculta el chat y muestra el botón para contactar a la agencia.

## Consecuencias

* **Bueno:** Una falla en un servicio solo apaga la función que lo necesita (QA-4).
* **Bueno:** El usuario siempre tiene una salida: la agencia (UC-6).
* **Malo:** Hay que programar una respuesta alternativa para cada plug-in.
* **Malo:** Mientras dura la falla, llegan más casos a las agencias.

## Pros y contras de las opciones

### Mensaje de error genérico
* Bueno, porque es lo más simple.
* Malo, porque el usuario queda sin respuesta y sin saber qué hacer.

### Degradación controlada
* Bueno, porque sigue resolviendo lo que no depende del servicio caído.
* Bueno, porque siempre ofrece la derivación a la agencia.
* Malo, porque cada plug-in necesita su respuesta alternativa.

### Derivar todo a la agencia
* Bueno, porque el usuario siempre recibe atención.
* Malo, porque también se derivan consultas que el asistente podría resolver, y se sobrecarga a las agencias.

## Más información

* Documentado en: [Iteración 7](Iteracion-7), táctica 3.
* Relacionado con: [ADR-018](ADR-018-Patron-plug-in), [ADR-007](ADR-007-Tactica-ping-echo).
