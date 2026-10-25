# Iteración 2 — Actualización automática de viajes

## Paso 2: Drivers seleccionados

En esta iteración resolvemos cómo llegan las reservas y sus cambios al panel del usuario sin que tenga que cargarlas a mano. También retomamos lo que quedó pendiente de la Iteración 1 (las llamadas síncronas entre servicios y los picos de actualizaciones):

- **UC-1:** procesamiento de correo, detectar reservas en los correos del usuario y agregarlas al itinerario.
- **UC-5:** ciclo de vida del viaje, agrupar las reservas por viaje y archivar los viajes terminados.
- **QA-1 (H, H):** performance, las actualizaciones deben verse en la aplicación dentro de los 5 minutos.
- **QA-5 (H, H):** escalabilidad, picos de actualizaciones ante eventos disruptivos (pendiente de la Iteración 1).

## Paso 3: Elementos a refinar

- **Servicio de Correo:** cómo examina los buzones y procesa los correos.
- **Servicio de Viajes:** cómo recibe las reservas, las agrupa por viaje y archiva los viajes terminados.
- **Comunicación entre servicios:** en la Iteración 1 el Servicio de Correo y el Servicio de Integraciones llamaban de forma síncrona al Servicio de Viajes.

## Paso 4: Tácticas y patrones

### Tácticas propuestas

**Táctica 1: Introducir concurrencia** — *Performance.* Varios procesos trabajan en paralelo: muchos correos y muchas actualizaciones se procesan al mismo tiempo, en lugar de uno detrás de otro.

Ventajas:
* Se procesan más correos y actualizaciones por minuto, lo que ayuda a cumplir los 5 minutos.
* En un pico se agregan más procesos sin cambiar el diseño.

Desventajas:
* Hay que evitar que dos procesos trabajen sobre la misma reserva al mismo tiempo.
* Más procesos implica más consumo de recursos.

**Táctica 2: Priorizar eventos** — *Performance.* Los buzones de usuarios con un viaje próximo o en curso se examinan más seguido que los de usuarios sin viajes cercanos.

Ventajas:
* Las actualizaciones importantes llegan primero.
* Evita sondear millones de buzones con la misma frecuencia, que sería muy costoso.

Desventajas:
* Un correo de un usuario sin viajes próximos puede tardar más en procesarse.
* Hay que mantener actualizada la lista de usuarios con viajes próximos.

**Táctica 3: Planificar recursos** — *Performance.* El archivado de viajes terminados se ejecuta como una tarea programada en horarios de poca carga.

Ventajas:
* El archivado no compite con el tráfico de los usuarios.
* Es simple de implementar.

Desventajas:
* Un viaje terminado puede seguir visible en el panel unas horas hasta que corre la tarea.

### Patrones propuestos

**Patrón 1: Cliente-Servidor.** Es lo que tenemos en la Iteración 1: el Servicio de Correo y el Servicio de Integraciones llaman al Servicio de Viajes por HTTP/REST y esperan la respuesta.

Ventajas:
* Simple de entender y de programar.
* La respuesta es inmediata: el que llama sabe enseguida si la reserva se guardó.

Desventajas:
* Si el Servicio de Viajes está lento o caído, el Servicio de Correo y el de Integraciones se frenan o pierden la reserva.
* En un pico, todas las llamadas llegan juntas al Servicio de Viajes y lo pueden saturar.

**Patrón 2: Publish-Subscribe.** El Servicio de Correo y el Servicio de Integraciones publican un evento en un broker de mensajes. El Servicio de Viajes está suscripto y los consume a su ritmo.

Ventajas:
* Los servicios no dependen entre sí: si el Servicio de Viajes se cae, los eventos esperan en el broker y no se pierden.
* El broker absorbe los picos: los eventos se encolan y se procesan agregando consumidores.
* Agregar nuevos interesados en los eventos no requiere modificar a quien publica.

Desventajas:
* Agrega un componente nuevo que hay que operar y replicar.
* La reserva no aparece en el instante: hay una pequeña demora hasta que se consume el evento.
* Un mismo evento puede llegar dos veces; el Servicio de Viajes tiene que ignorar los repetidos.

### Justificación de la elección

Elegimos **Publish-Subscribe**. Resuelve los dos pendientes de la Iteración 1: el Servicio de Correo ya no espera al Servicio de Viajes, y los picos de actualizaciones quedan en el broker en lugar de saturar al Servicio de Viajes (QA-5). La demora que agrega el broker es de segundos, muy por debajo de los 5 minutos que pide QA-1.

Las tres tácticas se aplican directamente: los consumidores del Servicio de Viajes y los procesadores de correo corren en paralelo, el sondeo de correos prioriza a los usuarios con viajes próximos y el archivado es una tarea programada. Decisión registrada en [ADR-002](ADR-002-Patron-publish-subscribe).

## Paso 5: Instanciación de componentes

| Componente | Qué hace |
|---|---|
| Examinador | Decide qué buzones revisar y cada cuánto, dando prioridad a los usuarios con viajes próximos. Parte del Servicio de Correo. |
| Procesadores de correo | Leen los correos nuevos, detectan los de viaje, extraen los datos de la reserva y publican el evento "ReservaDetectada". Corren varios en paralelo. Parte del Servicio de Correo. |
| Servicio de Integraciones | Recibe los cambios y cancelaciones de los proveedores y publica el evento "ReservaActualizada". El detalle se ve en la Iteración 3. |
| Broker de mensajes | Recibe los eventos y los guarda hasta que el Servicio de Viajes los consume. Corre en varias instancias (táctica 1 de la Iteración 1). |
| Consumidores de eventos | Toman los eventos del broker en paralelo e ignoran los repetidos. Parte del Servicio de Viajes. |
| Gestor de viajes | Guarda la reserva, la agrupa en el viaje que corresponde y responde las consultas del panel. Parte del Servicio de Viajes. |
| Tarea de archivado | Se ejecuta todas las noches y archiva los viajes terminados. Parte del Servicio de Viajes. |

El resto de los componentes de la Iteración 1 no cambia.

## Paso 6: Diagrama de la arquitectura

<img width="3200" height="1720" alt="iteracion2" src="https://github.com/user-attachments/assets/0d40dea6-27ca-4d6e-a774-c2a30f91e68c" />

### Leyenda

- **Rectángulo violeta:** componente del sistema.
- **Cilindro violeta:** base de datos.
- **Rectángulo gris:** sistema externo, que no desarrollamos nosotros.
- **Recuadro amarillo:** microservicio que refinamos en esta iteración; adentro están sus partes.
- **Rectángulo naranja:** broker de mensajes.
- **"×N":** el componente corre en varias instancias o procesos al mismo tiempo.
- **Flecha continua:** solicitud síncrona por HTTP/REST.
- **Flecha gruesa:** evento asíncrono; quien publica no espera a que el evento se procese.
- **Flecha de puntos:** ejecución periódica.

### Tabla de responsabilidades

| Elemento | Responsabilidad | Drivers |
|---|---|---|
| Examinador | Ordenar los buzones por prioridad y repartirlos entre los procesadores. | QA-1, QA-5 |
| Procesadores de correo | Detectar correos de viaje, extraer la reserva y publicar "ReservaDetectada". | UC-1, QA-1 |
| Servicio de Integraciones | Publicar "ReservaActualizada" cuando un proveedor informa un cambio. | QA-1 |
| Broker de mensajes | Guardar los eventos hasta que se consuman; absorber los picos. | QA-1, QA-5 |
| Consumidores de eventos | Procesar los eventos en paralelo e ignorar los repetidos. | QA-1, QA-5 |
| Gestor de viajes | Guardar las reservas y agruparlas por viaje; responder al panel. | UC-1, UC-5 |
| Tarea de archivado | Archivar los viajes terminados fuera del horario de mayor uso. | UC-5 |

## Paso 7: Trade-offs y drivers cumplidos

### Trade-offs

- Ganamos independencia entre servicios y tolerancia a picos a cambio de un componente más, que también hay que replicar.
- La reserva tarda unos segundos en aparecer en el panel, pero queda muy por debajo de los 5 minutos.
- Priorizar buzones hace que los usuarios sin viajes próximos vean sus reservas nuevas con más demora.
- El archivado nocturno es simple, pero un viaje terminado puede seguir visible algunas horas.

### Estado de los drivers

| Driver | Estado | Comentario |
|---|---|---|
| UC-1 | Cumplido | El correo se sondea, se procesa y la reserva llega al Servicio de Viajes por el broker. |
| UC-5 | Cumplido | Las reservas se agrupan por viaje y los viajes terminados se archivan con una tarea programada. |
| QA-1 | Parcial | El camino interno es asíncrono y rápido. Falta definir cómo recibe el Servicio de Integraciones los cambios de cada proveedor. |
| QA-5 | Parcial | Los picos de actualizaciones quedan encolados en el broker. Falta el tráfico del panel. |

**Próxima iteración:** [Iteración 3](Iteracion-3) — integraciones con terceros (UC-3, UC-6, QA-6, QA-7, QA-10).
