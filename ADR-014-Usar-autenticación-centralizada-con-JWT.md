# ADR-014: Usar autenticación centralizada con JWT

* **Estado:** Aceptado
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 5 · **Drivers:** QA-8, QA-9

## Contexto y problema

Cada solicitud que llega a Trotamundos tiene que indicar quién es el usuario, para que el Validador de Intercepción ([ADR-005](ADR-005-Patron-validador-de-intercepcion)) pueda revisar sus permisos en el gateway y en cada servicio. QA-9 pide que esa verificación sume menos de 200 ms.

¿Cómo sabe cada servicio quién es el usuario de una solicitud?

## Factores de decisión

* **QA-8 (Seguridad):** solo los usuarios autenticados acceden a sus datos y a sus correos.
* **QA-9 (Seguridad):** la verificación tiene que sumar menos de 200 ms.
* **Escalabilidad:** la verificación no puede depender de una consulta a un servidor central en cada solicitud.

## Opciones consideradas

1. Sesiones guardadas en el servidor.
2. Cada servicio autentica por su cuenta.
3. Servicio de Autenticación que genera un JWT.

## Decisión

Opción elegida: **Servicio de Autenticación que genera un JWT**, porque el usuario inicia sesión una sola vez y recibe un token firmado que envía en cada solicitud. Cada validador comprueba la firma del token sin consultar a nadie, en alrededor de 1 ms. El token dura 15 minutos y se renueva solo mientras el usuario sigue usando la aplicación.

## Consecuencias

* **Bueno:** Validar el token no usa la red: la verificación completa suma unos 25 ms (QA-9).
* **Bueno:** Las contraseñas de Trotamundos están en un solo servicio, guardadas con hash: ni el propio sistema puede leerlas (QA-8).
* **Malo:** Si el Servicio de Autenticación se cae, nadie puede iniciar sesión, así que también se replica.
* **Malo:** Si se le quita un permiso a un usuario, su token sigue sirviendo hasta que vence (como máximo 15 minutos).

## Pros y contras de las opciones

### Sesiones guardadas en el servidor
* Bueno, porque una sesión se puede cerrar al instante.
* Malo, porque cada servicio tiene que consultar el almacén de sesiones en cada solicitud, lo que suma latencia y carga.

### Cada servicio autentica por su cuenta
* Bueno, porque no depende de un servicio central.
* Malo, porque las contraseñas quedarían repartidas en varios servicios.
* Malo, porque el usuario tendría que identificarse ante cada servicio.

### Servicio de Autenticación con JWT
* Bueno, porque se valida en cada servicio sin consultar a nadie.
* Bueno, porque concentra el manejo de contraseñas en un solo lugar.
* Malo, porque un token no se puede anular antes de que venza.

## Más información

* Documentado en: [Iteración 5](Iteracion-5), táctica 1.
* Relacionado con: [ADR-005](ADR-005-Patron-validador-de-intercepcion).
