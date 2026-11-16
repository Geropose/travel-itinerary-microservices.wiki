# ADR-010: Priorizar eventos y usar notificaciones push para examinar los buzones

* **Estado:** Propuesto
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 2 · **Drivers:** UC-1, QA-5, QA-7

## Contexto y problema

Para detectar reservas en los correos (UC-1), Trotamundos tiene que revisar los buzones de 15 millones de cuentas. Si se revisaran todos cada 5 minutos, serían 15.000.000 / 300 segundos = 50.000 consultas por segundo a los proveedores de correo, lo que es muy costoso y además los proveedores limitan la cantidad de consultas.

¿Cómo revisamos los buzones a esta escala?

## Factores de decisión

* **UC-1 (Procesamiento de correo):** las reservas nuevas tienen que llegar al itinerario sin que el usuario las cargue.
* **QA-5 (Escalabilidad):** revisar 15 millones de buzones sin un costo desmedido.
* **QA-7 (Interoperabilidad):** respetar los límites de consultas de cada proveedor de correo; los primeros correos de una cuenta nueva se procesan en menos de 5 minutos.

## Opciones consideradas

1. Consultar todos los buzones con la misma frecuencia.
2. Priorizar eventos (consultar más seguido a los usuarios con viajes próximos).
3. Notificaciones push del proveedor y priorizar eventos para el resto.

## Decisión

Opción elegida: **Notificaciones push del proveedor y priorizar eventos para el resto**, porque la mayoría de los buzones no se consulta nunca: el proveedor avisa cuando llega un correo nuevo.

* Los proveedores que avisan los correos nuevos (por ejemplo, Gmail y Outlook) cubren cerca del 80 % de los buzones: 12 millones. Esos buzones no se consultan; se procesan cuando llega el aviso.
* Quedan 3 millones de buzones para consultar. El 10 % tiene un viaje en los próximos 7 días o en curso: 300.000 buzones cada 5 minutos, es decir, 1.000 consultas por segundo.
* El resto, 2,7 millones, se consulta cada 60 minutos: 750 consultas por segundo.
* En total, unas 1.750 consultas por segundo en lugar de 50.000. Si cada procesador de correo revisa 25 buzones por segundo, alcanzan unos 70 procesadores.
* Una cuenta recién conectada tiene la prioridad máxima y se revisa en el primer minuto.

## Consecuencias

* **Bueno:** La cantidad de consultas baja casi 30 veces (QA-5).
* **Bueno:** Con aviso del proveedor, un correo nuevo se procesa en segundos.
* **Malo:** Un usuario sin viajes próximos y con un proveedor sin avisos puede ver su reserva nueva con hasta 60 minutos de demora.
* **Malo:** Hay que mantener actualizada la lista de usuarios con viajes próximos y suscribirse a los avisos de cada proveedor.

## Pros y contras de las opciones

### Consultar todos los buzones con la misma frecuencia
* Bueno, porque es lo más simple y todos los usuarios reciben el mismo trato.
* Malo, porque son 50.000 consultas por segundo y superan los límites de los proveedores.

### Priorizar eventos
* Bueno, porque las actualizaciones importantes llegan primero.
* Malo, porque igual hay que consultar los 15 millones de buzones: unas 8.750 consultas por segundo.

### Notificaciones push y priorizar eventos para el resto
* Bueno, porque solo se consulta el 20 % de los buzones.
* Bueno, porque con aviso del proveedor la demora es de segundos.
* Malo, porque hay que manejar dos formas de recibir los correos: avisos y consultas.

## Más información

* Documentado en: [Iteración 2](Iteracion-2), táctica 2, y en los adaptadores de correo de la [Iteración 3](Iteracion-3).
* Relacionado con: [ADR-002](ADR-002-Patron-publish-subscribe), [ADR-003](ADR-003-Patron-adapter).
