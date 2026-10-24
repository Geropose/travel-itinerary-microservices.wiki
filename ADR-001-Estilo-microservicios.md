# ADR-001: Usar microservicios como estilo arquitectónico

* **Estado:** Aceptado
* **Fecha:** 2026-10-24
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 1 · **Drivers:** CRN-1, QA-4, QA-5, CONST-1

## Contexto y problema

Trotamundos tiene que estar disponible casi todo el tiempo (máximo 5 minutos de caída por mes) y soportar 15 millones de cuentas con picos de tráfico fuertes ante eventos climáticos disruptivos. Además, algunas tareas (escanear correos, consultar a terceros) tienen una carga muy distinta a la del panel interactivo de viajes. 

¿Qué estilo arquitectónico usamos como base para estructurar el sistema?

## Factores de decisión

* **QA-4 (Disponibilidad):** Una falla en un componente secundario (ej. escaneo de correos) no debe interrumpir el acceso al panel principal de viajes.
* **QA-5 (Escalabilidad):** Debe permitir escalar de forma horizontal e independiente los servicios que sufran picos de demanda.
* **CRN-1 (Estructura base):** Descomponer el sistema global en servicios con responsabilidades acotadas.
* **CONST-1 (Clientes):** Proveer soporte unificado para el acceso desde la web y dispositivos móviles.

## Opciones consideradas

1. Monolito en capas.
2. Arquitectura basada en Microservicios.

## Decisión

Opción elegida: **Microservicios**, porque permite aislar fallas por dominio y escalar cada parte del sistema por separado. 

Para satisfacer la disponibilidad y escalabilidad se complementa con tres tácticas de diseño:
1. **Redundancia activa:** Múltiples instancias simultáneas de cada servicio.
2. **Detección de fallas (Heartbeat / Ping-Echo):** Monitoreo continuo de instancias caídas.
3. **Balanceo de carga:** Derivación automática de peticiones y auto-escalado ante picos.

## Consecuencias

* **Bueno:** Cada servicio escala y falla de forma independiente; una caída en la ingesta no tira abajo el panel de viajes (QA-4, QA-5).
* **Bueno:** Despliegue y mantenimiento independiente de cada módulo sin necesidad de recompilar todo el sistema.
* **Malo:** Es un sistema distribuido, lo que agrega mayor complejidad de operación, red y monitoreo.
* **Malo:** Mantener los datos consistentes entre múltiples bases de datos requiere consistencia eventual.

## Pros y contras de las opciones

### Monolito en capas
* Bueno, porque es más simple de desarrollar, probar y desplegar al principio.
* Bueno, porque una única base de datos evita problemas de sincronización entre servicios.
* Malo, porque escala entero (mayor costo) y una falla en una parte puede tumbar todo el sistema.

### Microservicios
* Bueno, porque aísla fallas por servicio y permite escalabilidad elástica.
* Bueno, porque desacopla el ciclo de vida y la base de datos de cada componente.
* Malo, porque introduce latencia de red y complejidad en la infraestructura.

## Más información

* Documentado en: [Iteración 1](Iteracion-1)