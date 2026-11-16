# ADR-003: Usar Adapter para las integraciones con terceros

* **Estado:** Aceptado
* **Fecha:** 2026-10-25
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 3 · **Drivers:** UC-3, UC-6, QA-6, QA-7, QA-10, QA-1

## Contexto y problema

Trotamundos se tiene que comunicar con muchos terceros: aerolíneas, hoteles, rentadoras, agencias de viajes, proveedores de correo y redes sociales. Cada uno tiene su propia API y su propio formato de datos. Además, en el futuro se van a sumar trenes y autobuses.

¿Cómo nos conectamos con todos estos terceros sin que sus diferencias afecten al resto del sistema?

## Factores de decisión

* **QA-6 (Interoperabilidad):** Integración fluida con aerolíneas, hoteles y rentadoras a través de APIs estándar.
* **QA-7 (Interoperabilidad):** Integración con proveedores de correo y redes sociales.
* **QA-10 (Evolucionabilidad):** Sumar un nuevo medio de transporte sin modificar los módulos existentes.
* **QA-1 (Performance):** Los cambios de los proveedores deben llegar al panel dentro de los 5 minutos.

## Opciones consideradas

1. Enterprise Service Bus (ESB).
2. Adapter.
3. Wrapper.

## Decisión

Opción elegida: **Adapter**, porque cada tercero queda aislado en su propio adaptador y sumar uno nuevo no requiere modificar los existentes.

Se complementa con tres tácticas de diseño:
1. **Adherirse a estándares:** Los adaptadores usan las APIs estándar que ofrece cada tercero.
2. **Usar un intermediario:** El Servicio de Integraciones y el Servicio de Correo son los únicos que hablan con los terceros.
3. **Configurar comportamiento:** Los datos de cada proveedor se cargan por configuración y no en el código.

## Consecuencias

* **Bueno:** Un nuevo medio de transporte (trenes, autobuses) se suma con 1 adaptador nuevo y su configuración, en ~1 semana estimada y con 0 módulos existentes modificados (cumple QA-10: < 2 semanas).
* **Bueno:** Si un adaptador falla, los demás siguen funcionando, y cada adaptador registra los mensajes que no puede traducir para sostener >= 99 % de procesamiento automático (QA-6).
* **Bueno:** En el peor caso (proveedor sin aviso consultado cada 2 min + traducción/broker + 100 s de cola en pico), las actualizaciones llegan en ~3 min 50 s, dentro de los 5 min de QA-1.
* **Malo:** Hay que programar y mantener un adaptador por cada tercero, y consultar cada 2 min a los que no avisan cambios suma tráfico constante.
* **Malo:** Si un proveedor cambia su API, su adaptador deja de funcionar hasta que se actualice.

## Pros y contras de las opciones

### Enterprise Service Bus
* Bueno, porque toda la traducción y el enrutamiento están en un solo lugar.
* Malo, porque es un componente grande que, si falla, corta todas las integraciones a la vez.
* Malo, porque suma una herramienta compleja que el equipo no conoce.

### Adapter
* Bueno, porque cada adaptador es chico, independiente y fácil de probar.
* Bueno, porque encaja con los microservicios que ya tenemos.
* Malo, porque puede haber código repetido entre adaptadores parecidos.

### Wrapper
* Bueno, porque es más rápido de programar que un adaptador.
* Malo, porque no hay una interfaz común: sumar un proveedor obliga a modificar el Servicio de Integraciones.

## Más información

* Documentado en: [Iteración 3](Iteracion-3)
