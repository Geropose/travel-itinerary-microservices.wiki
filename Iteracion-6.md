# Iteración 6 — Analítica y residencia de datos

## Paso 2: Drivers seleccionados

En esta iteración resolvemos cómo el equipo de datos consulta la información de los viajes sin afectar al panel de los usuarios, y dónde se guardan los datos personales de cada usuario. También retomamos lo que quedó pendiente de la Iteración 1 (el Servicio de Analítica solo tenía una copia periódica de los datos):

- **UC-7:** analítica de datos, recopilar tendencias, destinos y cancelaciones para el equipo de datos y ejecutar consultas pesadas.
- **CONST-6:** residencia de datos, los datos personales de cada usuario se guardan en la región donde se registró.
- **QA-2 (H, M):** performance, el panel web tiene que seguir respondiendo en menos de 800 ms mientras corren las consultas pesadas.
- **QA-5 (H, H):** escalabilidad, las consultas recorren los datos de 15 millones de cuentas.
- **QA-4 (H, H):** disponibilidad, mantener el respaldo de las bases sin sacar los datos de la región.

## Paso 3: Elementos a refinar

- **Servicio de Analítica:** de dónde saca los datos y cómo ejecuta las consultas pesadas.
- **Bases de datos de cada región:** dónde se guardan los datos personales de cada usuario.
- **Enrutador global:** a qué región envía a cada usuario.

## Paso 4: Tácticas y patrones

### Tácticas propuestas

**Táctica 1: Separar los datos por región** — *Seguridad.* Cada usuario tiene una región de origen: la región donde se registró. Sus datos personales (cuenta, correos procesados, viajes) se guardan solo en las bases de esa región y nunca se copian a otra.

Ventajas:
* Se cumplen las leyes de protección de datos de cada región.
* Cada región guarda solo a sus usuarios, así que las bases son más chicas.

Desventajas:
* Un usuario que viaja lejos de su región tiene más latencia, porque sus datos siguen en su región de origen.
* La read replica de respaldo ya no puede estar en la otra región: tiene que estar en otro centro de datos de la misma región.

**Táctica 2: Anonimizar los datos** — *Seguridad.* Antes de llegar a analítica, se quitan los datos que identifican al usuario (nombre, correo, número de reserva). El número de reserva se reemplaza por un código que no identifica a nadie, para poder aplicar los cambios y cancelaciones a la misma reserva. Solo quedan datos como destino, fechas, aerolínea y si hubo una cancelación.

Ventajas:
* El equipo de datos trabaja sin acceder a información personal.
* Los datos anonimizados pueden juntarse de todas las regiones sin romper la residencia de datos.

Desventajas:
* No se pueden hacer análisis de un usuario en particular.
* Hay que revisar bien qué campos se quitan: si queda alguno, se puede identificar a la persona.

**Táctica 3: Map-Reduce** — *Performance.* Una consulta pesada se divide en muchas partes que se ejecutan en paralelo sobre distintos bloques de datos (map), y después se juntan los resultados parciales (reduce).

Ventajas:
* Las consultas sobre millones de viajes terminan en minutos y no en horas.
* Para consultas más grandes se agregan más procesos.

Desventajas:
* Solo sirve para consultas que se pueden dividir, como contar, sumar o agrupar.
* Necesita varios servidores trabajando a la vez durante la consulta.

### Patrones propuestos

**Patrón 1: Shared database.** El Servicio de Analítica consulta directamente las bases de datos de los demás servicios (o sus read replicas).

Ventajas:
* No hay que copiar datos: siempre son los últimos.
* Es simple y no agrega componentes.

Desventajas:
* Las consultas pesadas compiten con el panel por las mismas bases y ponen en riesgo QA-2.
* Rompe la regla de que cada microservicio tiene su propia base de datos.
* Analítica vería los datos personales de todas las regiones, lo que va en contra de CONST-6.

**Patrón 2: Copia periódica (ETL).** Es lo que tenemos desde la Iteración 1: cada noche, un proceso lee las bases de los servicios y copia los datos a la base de analítica.

Ventajas:
* Es simple de implementar.
* La copia corre de noche, fuera del horario de mayor uso.

Desventajas:
* Los datos de analítica tienen hasta 24 horas de atraso.
* La copia lee todas las bases de golpe y, en las regiones donde es de día, coincide con el uso de los usuarios.
* Copia datos personales fuera de cada región si no se anonimizan antes.

**Patrón 3: Service Data Replication por eventos.** El Servicio de Analítica tiene su propia base y la mantiene actualizada con los eventos del broker. Cada vez que el Servicio de Viajes guarda un cambio (de un correo, de un proveedor, manual o por el archivado), publica el evento "ViajeActualizado", y analítica lo consume.

Ventajas:
* No toca las bases de los demás servicios: el panel no se ve afectado.
* Los datos llegan con minutos de atraso, no con un día.
* Reutiliza el broker: solo hay que sumar un evento que publica el Servicio de Viajes.

Desventajas:
* La base de analítica guarda todo el histórico y crece mucho.
* Hay consistencia eventual: un dato puede tardar unos minutos en aparecer en analítica.

### Justificación de la elección

Elegimos **Service Data Replication por eventos**. Shared database pone en riesgo QA-2 y no cumple CONST-6. La copia periódica deja los datos con un día de atraso y lee todas las bases de golpe. Con eventos, analítica se alimenta del broker que ya tenemos y no le suma carga al panel. En la Iteración 4 descartamos este patrón para el panel porque la cache y las read replicas alcanzaban; acá no alcanzan, porque analítica necesita una base propia, sin datos personales y con los datos de todas las regiones.

Las tres tácticas se aplican directamente: los datos personales quedan en la región de origen de cada usuario, un anonimizador en cada región quita los datos personales antes de que salgan hacia analítica, y las consultas pesadas se ejecutan con Map-Reduce. Decisión registrada en [ADR-016](ADR-016-Patron-service-data-replication) y [ADR-017](ADR-017-Tactica-separar-datos-por-region).

## Paso 5: Instanciación de componentes

| Componente | Qué hace |
|---|---|
| Gestor de viajes | Ahora, además, publica el evento "ViajeActualizado" cada vez que guarda un cambio. Parte del Servicio de Viajes. |
| Anonimizador | Corre en cada región. Toma del broker los eventos "ViajeActualizado", quita los datos personales, reemplaza el número de reserva por un código y envía el resultado a la base de analítica. Parte del Servicio de Analítica. |
| Base de analítica | Guarda el histórico anonimizado de todas las regiones. Como no tiene datos personales, puede estar en una sola región. |
| Procesadores Map-Reduce | Ejecutan las consultas pesadas en paralelo sobre la base de analítica. Se encienden cuando hay una consulta y se apagan al terminar. Parte del Servicio de Analítica. |
| Consultas del equipo de datos | Recibe las consultas del equipo de datos a través del API Gateway, con un permiso de analista, y devuelve los resultados. Parte del Servicio de Analítica. |
| BD por región | Cada región tiene su propia base principal con los datos de los usuarios registrados en ella, y su read replica en otro centro de datos de la misma región. |
| Enrutador global | Ahora envía a cada usuario a su región de origen, que viene indicada en el JWT, en lugar de a la región más cercana. Antes de iniciar sesión todavía no hay JWT: la aplicación recuerda la región del usuario y la envía al iniciar sesión. En un dispositivo nuevo, el inicio de sesión va a la región más cercana y, si la cuenta no está ahí, se reenvía a la otra región. |

La copia periódica de la Iteración 1 deja de usarse. El resto de los componentes de las iteraciones anteriores no cambia.

## Paso 6: Diagrama de la arquitectura

<img width="3200" height="2160" alt="iteracion6Nueva-corregida" src="https://github.com/user-attachments/assets/576acc89-ed4a-4a73-b9c1-96e490569aea" />

### Leyenda

- **Rectángulo violeta:** componente del sistema.
- **Cilindro violeta:** base de datos.
- **Recuadro azul:** región del mundo donde se despliega el sistema.
- **Recuadro amarillo:** microservicio refinado; adentro están sus partes.
- **Rectángulo naranja:** broker de mensajes.
- **"×N":** el componente corre en varias instancias.
- **Flecha continua:** solicitud síncrona por HTTP/REST.
- **Flecha gruesa:** evento asíncrono.
- **Flecha de guiones:** replicación de datos hacia la read replica, dentro de la misma región.

### Tabla de responsabilidades

| Elemento | Responsabilidad | Drivers |
|---|---|---|
| Gestor de viajes | Avisar cada cambio guardado para que analítica esté al día. | UC-7 |
| Anonimizador | Quitar los datos personales antes de que salgan de la región. | CONST-6, UC-7 |
| Base de analítica | Guardar el histórico anonimizado para las consultas pesadas. | UC-7, QA-2 |
| Procesadores Map-Reduce | Ejecutar las consultas pesadas en paralelo. | UC-7, QA-5 |
| Consultas del equipo de datos | Recibir las consultas del equipo de datos y devolver los resultados. | UC-7 |
| BD por región | Guardar los datos personales solo en la región de origen del usuario. | CONST-6, QA-4 |
| Enrutador global | Enviar a cada usuario a su región de origen. | CONST-6, QA-2 |

## Paso 7: Trade-offs y drivers cumplidos

### Trade-offs

- Ganamos privacidad a cambio de latencia: un usuario que viaja lejos de su región suma unos 150 ms en cada solicitud, porque sus datos siguen en su región de origen.
- La redundancia geográfica de la Iteración 4 cambia: la read replica de respaldo está en otro centro de datos de la misma región. Si cae una región entera (sus dos centros de datos), sus usuarios quedan sin servicio hasta que se recupere. Lo aceptamos porque es muy poco probable y la ley no permite copiar sus datos a otra región.
- Los datos de analítica llegan con unos minutos de atraso, lo que alcanza para tendencias y reportes.
- Los procesadores Map-Reduce cuestan mientras corre una consulta, así que se encienden solo cuando hacen falta.

### Estado de los drivers

| Driver | Estado | Comentario | Verificación contra la medida |
|---|---|---|---|
| UC-7 | Cumplido | El equipo de datos consulta un histórico anonimizado que se alimenta de los eventos del broker. | No tiene medida. Las consultas no acceden a ninguna base de los demás servicios. |
| CONST-6 | Cumplido | Los datos personales quedan en la región de origen y solo salen anonimizados. | Ninguna base fuera de la región de origen guarda datos personales de un usuario. |
| QA-2 | Cumplido | Las consultas pesadas usan su propia base y no afectan al panel. | Medida: menos de 800 ms. Usuario en su región: 175 a 325 ms (los 150 a 300 ms de la Iteración 4 más los 25 ms de seguridad de la Iteración 5). Usuario de viaje en otra región: 150 ms más, como máximo 475 ms. |
| QA-5 | Cumplido | Las consultas pesadas escalan agregando procesadores Map-Reduce. | Suponemos 180 millones de reservas en el histórico (15 millones de cuentas, 4 reservas por año, 3 años). Un procesador recorre 1 millón por minuto: con 50 procesadores, una consulta completa tarda unos 4 minutos. |
| QA-4 | Parcial | La read replica de respaldo pasa a otro centro de datos de la misma región. | Medida: máximo 5 min por mes. Caída de una instancia: 15 s. Caída de la base principal o de un centro de datos: la read replica del otro centro de datos pasa a principal en 1 min. Caída de una región entera: sus usuarios quedan sin servicio hasta que se recupere. Es un riesgo aceptado por CONST-6. |

**Próxima iteración:** [Iteración 7](Iteracion-7) — asistente virtual (UC-8, UC-6, QA-12, QA-4, QA-9).