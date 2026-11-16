# ADR-006: Usar redundancia activa en los microservicios

* **Estado:** Propuesto
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 1 · **Drivers:** QA-4, QA-5

## Contexto y problema

QA-4 permite como máximo 5 minutos por mes de caída (aproximadamente 99,99 %). Si cada microservicio corre en un solo servidor, cualquier falla de ese servidor o cualquier actualización deja al servicio sin atender hasta que se reinicia, y eso lleva varios minutos.

¿Cómo hacemos para que cada microservicio siga atendiendo cuando falla uno de sus servidores?

## Factores de decisión

* **QA-4 (Disponibilidad):** la caída de un servidor no debe cortar el servicio y el cambio tiene que ser casi instantáneo.
* **QA-5 (Escalabilidad):** lo que agreguemos para la disponibilidad también debería servir para atender más carga en los picos.

## Opciones consideradas

1. Redundancia pasiva.
2. Redundancia activa.
3. Spare.

## Decisión

Opción elegida: **Redundancia activa**, porque todas las instancias atienden al mismo tiempo: si una falla, las demás ya están trabajando y no hay tiempo de cambio. Cada microservicio corre con al menos 3 instancias.

## Consecuencias

* **Bueno:** La caída de una instancia no se nota para el usuario (QA-4).
* **Bueno:** Las mismas instancias reparten la carga y sirven para los picos (QA-5).
* **Malo:** Hay más costo: al menos 3 servidores por servicio, unas 3 veces el costo de uno solo.
* **Malo:** Los servicios no pueden guardar estado en memoria, porque cada solicitud puede ir a una instancia distinta.

## Pros y contras de las opciones

### Redundancia pasiva
* Bueno, porque la instancia de respaldo no atiende solicitudes y consume menos.
* Malo, porque el cambio a la instancia de respaldo tarda segundos o minutos.
* Malo, porque la instancia de respaldo no ayuda en los picos.

### Redundancia activa
* Bueno, porque no hay tiempo de cambio: las otras instancias ya están atendiendo.
* Bueno, porque permite actualizar las instancias de a una, sin cortar el servicio.
* Malo, porque todas las instancias están encendidas y cuestan.

### Spare
* Bueno, porque es la opción más barata: los servidores de repuesto están apagados.
* Malo, porque encender y configurar un servidor de repuesto lleva varios minutos, y con una sola falla ya se gasta casi todo el margen del mes.

## Más información

* Documentado en: [Iteración 1](Iteracion-1), táctica 1.
* Relacionado con: [ADR-001](ADR-001-Estilo-microservicios), [ADR-007](ADR-007-Tactica-ping-echo), [ADR-008](ADR-008-Tactica-balanceador-de-carga).
