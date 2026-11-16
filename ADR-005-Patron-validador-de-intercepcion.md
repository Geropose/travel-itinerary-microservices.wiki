# ADR-005: Usar Validador de Intercepción para la seguridad del sistema

* **Estado:** Aceptado
* **Fecha:** 2026-10-25
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 5 · **Drivers:** UC-2, QA-8, QA-9, QA-7

## Contexto y problema

Trotamundos procesa información personal: los correos de los usuarios y sus itinerarios. El sistema tiene que garantizar que solo se acceda a los correos con permiso del usuario y que un itinerario compartido solo lo vean las personas designadas. Hoy el API Gateway enruta las solicitudes, pero ningún componente verifica la identidad ni los permisos.

¿Cómo controlamos el acceso a la información personal en todos los servicios?

## Factores de decisión

* **QA-8 (Seguridad):** Acceso seguro y autorizado a los correos; el 100 % de los accesos no autorizados se bloquea y se registra.
* **QA-9 (Seguridad):** Solo las personas designadas ven un itinerario compartido; la verificación de permisos suma menos de 200 ms.
* **UC-2 (Filtros y whitelist):** Solo se procesan los correos de remitentes permitidos por el usuario.

## Opciones consideradas

1. Proxy.
2. Validador de Intercepción.
3. Gateway (control solo en el API Gateway).

## Decisión

Opción elegida: **Validador de Intercepción**, porque concentra las reglas de seguridad en un componente reutilizable que intercepta todas las solicitudes antes de llegar a los datos.

Se complementa con tres tácticas de diseño:
1. **Autenticación centralizada (JWT):** Un Servicio de Autenticación verifica la identidad y genera el JWT.
2. **Autorización:** Se verifican los permisos de cada usuario y el acceso al correo se hace con permiso OAuth de solo lectura.
3. **Validación de acceso en cada servicio:** El validador está en el API Gateway y también en cada microservicio (defensa en profundidad).

## Consecuencias

* **Bueno:** El 100 % de las solicitudes se valida en el gateway y en cada servicio antes de llegar a los datos; los intentos no autorizados se rechazan y se registran de forma asíncrona en milisegundos (< 1 s de QA-9).
* **Bueno:** Trotamundos nunca guarda la contraseña del correo del usuario (OAuth de solo lectura, QA-8).
* **Malo:** Validar el JWT sin usar la red (~1 ms por validador) y consultar el permiso (~20 ms) suma ~25 ms por solicitud (aun así muy por debajo del tope de 200 ms de QA-9).
* **Malo:** Los JWT duran 15 minutos para acotar el margen ante permisos revocados, y el Servicio de Autenticación es crítico (requiere réplicas activas).

## Pros y contras de las opciones

### Proxy
* Bueno, porque el servicio protegido no se modifica.
* Malo, porque hay que tener un proxy por cada servicio.
* Malo, porque la lógica de seguridad queda repartida y es difícil mantenerla igual en todos.

### Validador de Intercepción
* Bueno, porque las reglas de validación están en un solo componente que se reutiliza.
* Bueno, porque registra cada intento rechazado.
* Malo, porque si está mal configurado puede bloquear accesos válidos.

### Gateway
* Bueno, porque valida una sola vez y suma menos latencia.
* Malo, porque si alguien saltea el gateway, los datos quedan sin protección.
* Malo, porque no cumple con la defensa en profundidad.

## Más información

* Documentado en: [Iteración 5](Iteracion-5)
* Tácticas con ADR propio: [ADR-014](ADR-014-Tactica-autenticacion-centralizada-jwt), [ADR-015](ADR-015-Tactica-acceso-al-correo-con-oauth).