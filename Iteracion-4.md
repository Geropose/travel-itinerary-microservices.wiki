# Iteración 4 — Panel web y móvil

## Paso 2: Drivers seleccionados

En esta iteración resolvemos cómo el usuario ve y gestiona su panel de forma rápida desde cualquier parte del mundo. También retomamos lo que quedó pendiente de iteraciones anteriores (el tráfico del panel en los picos y la caída de un centro de datos entero):

- **UC-4:** gestión manual, agregar, actualizar o eliminar reservas desde el panel.
- **QA-2 (H, M):** performance, el panel web debe responder en menos de 800 ms.
- **QA-3 (M, M):** performance, en el móvil el primer contenido debe aparecer en menos de 1,4 segundos.
- **QA-11 (M, L):** usabilidad, interfaz rica y preparada para el mercado internacional.
- **QA-5 (H, H):** escalabilidad, tráfico del panel en los picos.
- **QA-4 (H, H):** disponibilidad, replicar las bases de datos y soportar la caída de un centro de datos.

## Paso 3: Elementos a refinar

- **Servicio de Viajes:** cómo responde las consultas del panel y las altas, cambios y bajas manuales.
- **Aplicaciones web y móvil:** cómo muestran el panel rápido y en el idioma del usuario.
- **Despliegue:** dónde corre el sistema para estar cerca de usuarios de todo el mundo.

## Paso 4: Tácticas y patrones

### Tácticas propuestas

**Táctica 1: Caching en memoria distribuida** — *Performance.* Guardamos en una cache en memoria el panel ya armado de cada usuario, para no tener que leerlo de la base de datos en cada consulta. La cache es distribuida para que todas las instancias del Servicio de Viajes compartan la misma información.

Ventajas:
* Las consultas frecuentes no acceden a la base de datos, lo que reduce la latencia.
* Baja la carga sobre la base de datos en los picos.

Desventajas:
* Puede haber inconsistencia entre la base de datos y la cache si no se actualiza cuando cambia un viaje.
* Si todas las consultas son distintas, se busca en la cache y además en la base, sumando latencia.

**Táctica 2: Read Replicas** — *Performance y disponibilidad.* Se agregan réplicas de lectura de la base de datos de viajes. La base principal se usa solo para escrituras y las consultas se dirigen a las réplicas.

Ventajas:
* Las lecturas del panel se reparten entre las réplicas.
* Si la base principal falla, una réplica puede tomar su lugar.

Desventajas:
* Las réplicas pueden tardar un momento en recibir los últimos cambios.
* Más bases de datos implica más costo.

**Táctica 3: Redundancia geográfica** — *Disponibilidad.* El sistema se despliega en dos regiones del mundo. Cada usuario se conecta a la región más cercana y, si una región cae, se hace failover a la otra.

Ventajas:
* La caída de un centro de datos entero no deja al sistema sin servicio.
* Los usuarios de otros países tienen menos latencia.

Desventajas:
* Duplica la infraestructura y su costo.
* Las escrituras tienen que llegar a la base principal, que está en una sola región.

### Patrones propuestos

**Patrón 1: Cliente-servidor.** Es lo que tenemos hasta ahora: el Servicio de Viajes atiende las lecturas y las escrituras del panel sobre una misma base de datos.

Ventajas:
* Simple: un solo lugar para leer y escribir.
* Los datos que lee el usuario siempre son los últimos.

Desventajas:
* En los picos, las consultas del panel compiten con las escrituras sobre la misma base.
* La base de datos es un punto único de falla.

**Patrón 2: CQRS liviano.** Se separan las responsabilidades de lectura y de escritura. Las escrituras van a la base principal. Las lecturas se resuelven primero en la cache y, si el dato no está, en una read replica.

Ventajas:
* Las lecturas escalan independientemente de las escrituras.
* Cada parte se optimiza para su función.

Desventajas:
* Agrega complejidad: hay que mantener la cache y las réplicas actualizadas.
* El panel puede mostrar el dato anterior por unos segundos después de un cambio.

**Patrón 3: Service Data Replication.** Se crea un servicio aparte solo para el panel, con su propia base de datos de lectura. El Servicio de Viajes publica cada cambio en el broker y el servicio del panel lo copia en su base.

Ventajas:
* Las lecturas quedan totalmente separadas: el panel no toca la base del Servicio de Viajes.
* La base del panel se arma con el formato exacto que muestra la pantalla.  

Desventajas:
* Agrega un microservicio y una base de datos más para operar.
* Hay que programar la sincronización por eventos: si se pierde uno, el panel queda desactualizado.
* Cuesta más que las read replicas, que la base de datos ya ofrece sin programar.

### Justificación de la elección

Elegimos **CQRS liviano**. Con cliente-servidor, la base de datos de viajes queda como cuello de botella en los picos y como punto único de falla. Separando lecturas y escrituras, el panel se lee de la cache y de las read replicas, y la base principal solo recibe escrituras. Descartamos Service Data Replication porque suma un servicio y una base que hay que sincronizar a mano, cuando la cache y las read replicas logran lo mismo con menos trabajo.
Además, encaja con la Iteración 2: cuando el Servicio de Viajes consume un evento de cambio, hace una invalidación inmediata de cache del panel de ese usuario, y la siguiente consulta trae el dato actualizado.

Las tres tácticas se aplican directamente: el panel se guarda en una cache en memoria distribuida, la base de datos de viajes tiene read replicas y el sistema se despliega con redundancia geográfica. Decisiones registradas en [ADR-004](ADR-004-Patron-cqrs-liviano), [ADR-011](ADR-011-Tactica-caching-en-memoria-distribuida), [ADR-012](ADR-012-Tactica-read-replicas) y [ADR-013](ADR-013-Tactica-redundancia-geografica).

## Paso 5: Instanciación de componentes

| Componente | Qué hace |
|---|---|
| Cache del panel | Cache en memoria distribuida que guarda el panel armado de cada usuario. Hay una por región. |
| Gestor de viajes | Para leer, consulta primero la cache y, si el dato no está, la read replica. Para las altas, cambios y bajas manuales escribe en la base principal e invalida la cache de ese usuario. |
| BD Viajes principal | Recibe todas las escrituras. Está en la Región 1. |
| BD Viajes read replica | Réplica de lectura en cada región. Si la principal falla, la réplica de la Región 2 pasa a ser la principal (failover). |
| Enrutador global | Envía a cada usuario a la región más cercana y, si una región cae, hace failover a la otra. |
| Cache local del móvil | Guarda el último panel en el teléfono para mostrarlo apenas se abre la app. |
| Archivos de idioma | Configuración externa con los textos, formatos de fecha y monedas de cada idioma, separada del código de las aplicaciones. |

Los demás microservicios también se despliegan en las dos regiones. El resto de los componentes de las iteraciones anteriores no cambia.

## Paso 6: Diagrama de la arquitectura

<img width="800" alt="iteracion4" src="https://github.com/user-attachments/assets/6d705f1f-7561-4b6b-8b84-852c073ac1b6" />

### Leyenda

- **Rectángulo violeta:** componente del sistema.
- **Cilindro violeta:** base de datos.
- **Rectángulo rosa:** cache en memoria distribuida.
- **Recuadro azul:** región del mundo donde se despliega el sistema.
- **Recuadro amarillo:** microservicio refinado; adentro están sus partes.
- **"×N":** el componente corre en varias instancias.
- **Flecha continua:** solicitud síncrona por HTTP/REST.
- **Flecha doble:** comunicación en ambos sentidos.
- **Flecha de guiones:** replicación de datos hacia las read replicas.

### Tabla de responsabilidades

| Elemento | Responsabilidad | Drivers |
|---|---|---|
| Cache del panel | Responder el panel sin ir a la base de datos. | QA-2, QA-5 |
| Gestor de viajes | Separar lecturas y escrituras, procesar la gestión manual e invalidar la cache. | UC-4, QA-2 |
| BD Viajes principal | Guardar todas las escrituras. | UC-4 |
| BD Viajes read replica | Responder las lecturas y reemplazar a la principal si falla. | QA-4, QA-5 |
| Enrutador global | Dirigir al usuario a la región más cercana y hacer failover si una cae. | QA-4, QA-11 |
| Cache local del móvil | Mostrar el último panel apenas se abre la app. | QA-3 |
| Archivos de idioma | Mostrar la interfaz en el idioma y formato de cada usuario. | QA-11 |

## Paso 7: Trade-offs y drivers cumplidos

### Trade-offs

- Ganamos performance y disponibilidad a cambio de más costo: cache, read replicas y una segunda región.
- Después de un cambio, la read replica puede tardar un momento en actualizarse, así que el panel puede mostrar el dato anterior por unos segundos.
- Las escrituras de usuarios lejanos tardan más, porque viajan hasta la región de la base principal.
- La primera consulta de cada usuario no está en la cache y es más lenta.
- Cerca del 90 % de las consultas se responde desde la cache; solo 1 de cada 10 llega a las read replicas.

### Estado de los drivers

| Driver | Estado | Comentario | Verificación contra la medida |
|---|---|---|---|
| UC-4 | Cumplido | Las altas, cambios y bajas manuales se escriben en la base principal e invalidan la cache. | No tiene medida. |
| QA-2 | Cumplido | El panel se responde desde la cache de la región más cercana. | Medida: menos de 800 ms. Desde la cache: red 100 ms + gateway 20 ms + cache 10 ms, alrededor de 150 ms. Desde la read replica: alrededor de 300 ms. |
| QA-3 | Cumplido | El móvil muestra el último panel guardado apenas se abre la app. | Medida: menos de 1,4 s. El panel guardado en el teléfono se muestra sin esperar a la red; estimamos 1 s para abrir la app y dibujarlo. Se mide en el prototipo. |
| QA-11 | Cumplido en diseño | Los textos y formatos están en configuración externa por idioma y el sistema corre en dos regiones. | Medida: tarea en menos de 2 min y menos de 5 % de errores. Se mide en el prototipo con pruebas de usuarios. |
| QA-5 | Cumplido | En los picos, el panel se lee de la cache y de las read replicas, y los servicios escalan agregando instancias. | En el pico llegan 20.000 solicitudes/s. Con el 90 % resuelto en la cache, a las read replicas llegan 2.000/s, repartidas entre las dos regiones. |
| QA-4 | Cumplido | Las bases de datos tienen read replicas y, si cae una región, se hace failover a la otra. | Medida: máximo 5 min por mes. Caída de una instancia: 15 s, sin efecto para el usuario. Caída de la base principal: la réplica pasa a principal en 1 min. Caída de un centro de datos: el enrutador lo detecta en 30 s y redirige. Aun con una falla grande por mes, quedan unos 2 min. |

**Próxima iteración:** [Iteración 5](Iteracion-5) — seguridad y privacidad (UC-2, QA-8, QA-9).
