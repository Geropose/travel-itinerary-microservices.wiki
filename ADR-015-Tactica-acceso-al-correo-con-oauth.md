# ADR-015: Acceder al correo con OAuth de solo lectura

* **Estado:** Aceptado
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 5 · **Drivers:** QA-8, QA-7

## Contexto y problema

Para detectar reservas, Trotamundos tiene que leer los correos de sus usuarios. SEI 8 pide que el sistema lea el correo solo con permiso del usuario, en modo solo lectura, y que nunca guarde su contraseña.

¿Cómo accede Trotamundos al buzón de cada usuario?

## Factores de decisión

* **QA-8 (Seguridad):** ninguna contraseña de correo guardada y acceso solo con permiso del usuario.
* **QA-7 (Interoperabilidad):** la forma de acceso tiene que funcionar con los principales proveedores de correo.

## Opciones consideradas

1. Guardar el usuario y la contraseña del correo, encriptados.
2. Que el usuario reenvíe sus correos de viaje a una casilla de Trotamundos.
3. OAuth de solo lectura, con los tokens guardados encriptados.

## Decisión

Opción elegida: **OAuth de solo lectura**, porque el usuario le da permiso a Trotamundos desde la página de su proveedor de correo, sin compartir su contraseña. Trotamundos recibe un token que solo permite leer, lo guarda encriptado y el usuario puede quitar el permiso cuando quiera.

## Consecuencias

* **Bueno:** Trotamundos nunca conoce la contraseña del correo (QA-8); al conectar una cuenta nueva, el Examinador la revisa con prioridad máxima en el primer minuto y procesa los primeros correos en menos de 2 min (< 5 min de QA-7).
* **Bueno:** Si alguien roba un token, solo puede leer, no enviar ni borrar correos.
* **Malo:** Cada proveedor de correo tiene su propia forma de dar el permiso, así que cada adaptador de correo la implementa.
* **Malo:** Si el usuario quita el permiso, Trotamundos deja de recibir sus reservas hasta que lo vuelva a dar.

## Pros y contras de las opciones

### Guardar usuario y contraseña encriptados
* Bueno, porque funciona con cualquier proveedor.
* Malo, porque no cumple QA-8: se guarda la contraseña y da acceso total a la cuenta.

### Reenvío de correos a una casilla de Trotamundos
* Bueno, porque no hace falta ningún permiso sobre el buzón del usuario.
* Malo, porque el usuario tiene que reenviar cada correo o armar reglas, y se pierde la detección automática (UC-1).

### OAuth de solo lectura
* Bueno, porque es el estándar que ofrecen los principales proveedores de correo.
* Bueno, porque el permiso es limitado y el usuario lo puede quitar.
* Malo, porque hay que renovar los tokens cuando vencen.

## Más información

* Documentado en: [Iteración 5](Iteracion-5), táctica 2.
* Relacionado con: [ADR-005](ADR-005-Patron-validador-de-intercepcion), [ADR-003](ADR-003-Patron-adapter).
