# Iteración 1 — Estructura general del sistema

## Paso 2: Drivers seleccionados

En la primera iteración definimos la estructura base del sistema. Elegimos los drivers que más condicionan esa estructura:

- **CRN-1:** establecer la estructura general del sistema.
- **QA-4 (H, H):** disponibilidad, máximo 5 minutos por mes de inactividad.
- **QA-5 (H, H):** escalabilidad, 15 millones de cuentas y picos de tráfico.
- **CONST-1:** acceso desde la web y desde dispositivos móviles.

## Paso 3: Elemento a refinar

El sistema Trotamundos completo, que en el diagrama de contexto es una única caja. En esta iteración lo descomponemos en sus partes principales.

## Paso 4: Estilos arquitectónicos y tácticas

### Estilos arquitectónicos propuestos

**Estilo 1: Capas.** Toda la aplicación (presentación, lógica y datos) es un único programa dividido en capas, que se despliega entero.
Ventajas:
* Simple de desarrollar, probar y desplegar al principio.
* Una sola base de datos: no hay problemas de consistencia entre servicios.
* Menor costo de infraestructura.

Desventajas:
* Para escalar hay que replicar la aplicación entera, aunque solo una parte este sobrecargada.
* Una falla en una parte (por ejemplo, el escaneo de correos) puede tumbar todo el sistema.
* Cada cambio obliga a volver a desplegar todo el sistema.

**Estilo 2: Microservicios.** El sistema se divide en servicios pequeños e independientes, cada uno con
su propia base de datos, que se comunican por API's.
Ventajas:
* Cada servicio escala por separado: en un pico se agregan instancias solo de lo que se necesita.
* Si un servicio falla, los demás siguen funcionando.
* Cada servicio se despliega y se modifica por separado.

Desventajas:
* Es un sistema distribuido: más complejo de operar y de monitorear.
* La comunicación por red agrega latencia y puede fallar.
* Mantener los datos consistentes entre servicios es más difícil.

**Estilo 3: Orientación a servicios (SOA).** El sistema se divide en servicios grandes que se comunican a través de un bus central (ESB), que enruta y traduce los mensajes entre ellos.

Ventajas:
* Los servicios se pueden reutilizar entre distintas aplicaciones.
* El bus central resuelve la comunicación y la traducción entre los servicios.

Desventajas:
* El bus central es un punto único de falla y un cuello de botella en los picos.
* Los servicios son más grandes que los microservicios, así que escalan con menos detalle.
* Es común que los servicios compartan bases de datos.

### Tácticas propuestas

**Táctica 1: Redundancia (replicación de instancias)** — *Disponibilidad.* Cada servicio corre en varias instancias al mismo tiempo. Si una falla, las otras siguen atendiendo.
Ventajas:
* La caída de una instancia no deja al usuario sin servicio.
* Permite actualizar instancias de a una, sin cortar el servicio.

Desventajas:
* Mayor costo: hay más servidores encendidos.
* Las bases de datos también tienen que replicarse; si no, siguen siendo un punto único de falla.

**Táctica 2: Detección de fallas (Ping-echo)** — *Disponibilidad.* Un monitor consulta periódicamente el estado de cada instancia (*ping/echo*) y reinicia o saca de servicio a las que no responden.

Ventajas:
* Las fallas se detectan en segundos, sin esperar a que un usuario las reporte.
* Combinada con la redundancia, el tráfico se deriva automáticamente a instancias sanas.

Desventajas:
* Agrega tráfico de control.
* Una configuración mala puede dar falsos positivos (sacar instancias sanas).

**Táctica 3: Balanceo de carga** — *Escalabilidad.* Un balanceador reparte las
solicitudes entre las instancias; en los picos se agregan instancias automáticamente.

Ventajas:
* Absorbe los picos por eventos disruptivos agregando instancias.
* La carga se reparte de forma pareja y ninguna instancia se satura.

Desventajas:
* Los servicios no deben tener estados en memoria para poder replicarse.
* El balanceador es un punto único de falla si no se replica.

### Justificación de la elección

Elegimos **microservicios**. 
Ya que los dos drivers principales de esta iteración (QA-4 y QA-5) exigen aislar fallas y escalar partes del sistema por separado, y las capas no permiten ninguna de las dos cosas.
Descartamos la orientación a servicios porque su bus central es un punto único de falla y un cuello de botella en los picos, justo lo que QA-4 y QA-5 no toleran. Además, el escaneo de correos y la integración con terceros tienen una carga muy distinta a la del panel de viajes: tiene sentido que escalen de forma independiente. Aceptamos el costo de una mayor complejidad.

Las tres tácticas se aplican directamente sobre los microservicios. Decisiones registradas en [ADR-001](ADR-001-Estilo-microservicios), [ADR-006](ADR-006-Tactica-redundancia-activa), [ADR-007](ADR-007-Tactica-ping-echo) y [ADR-008](ADR-008-Tactica-balanceador-de-carga).

## Paso 5: Instanciación de componentes

| Componente | Qué hace |
|---|---|
| Aplicación web | Interfaz para usar Trotamundos desde el navegador (CONST-1). |
| Aplicación móvil | Interfaz para usar Trotamundos desde el celular (CONST-1). |
| Balanceador de carga | Reparte las solicitudes entre las instancias (táctica 3). |
| API Gateway | Único punto de entrada, recibe las solicitudes de las aplicaciones y las envía al servicio que corresponde. |
| Monitor de salud | Revisa el estado de cada instancia y reinicia las que fallan (táctica 2). |
| Servicio de Usuarios | Cuentas, preferencias, whitelists y permisos para compartir itinerarios. |
| Servicio de Correo | Escanea el correo de los usuarios y detecta reservas de viaje. |
| Servicio de Viajes | Guarda las reservas y los viajes, arma el panel, archiva los viajes terminados. |
| Servicio de Integraciones | Se comunica con aerolíneas, hoteles, rentadoras y agencias de viajes. |
| Servicio de Analítica | Guarda una copia de los datos de viajes para las consultas pesadas del equipo de datos. |

Cada servicio tiene su propia base de datos y corre en varias instancias (táctica 1).

## Paso 6: Diagrama de la arquitectura

<img width="800" alt="iteracion1" src="https://github.com/user-attachments/assets/f0c0f5d3-dc15-4408-8a2c-947191a750fa" />

### Leyenda

- **Rectángulo violeta:** componente del sistema (aplicación, gateway o microservicio).
- **Cilindro violeta:** base de datos. Cada microservicio tiene la suya y ningún otro servicio accede a ella directamente.
- **Rectángulo gris:** sistema externo, que no desarrollamos nosotros.
- **Ovalo:** persona que usa el sistema.
- **Recuadro amarillo:** agrupación. "Red privada" son los componentes que no están expuestos a internet.
- **"×N réplicas":** el servicio corre en varias instancias al mismo tiempo (táctica de redundancia).
- **Flecha continua:** solicitud síncrona por HTTP/REST (el que llama espera la respuesta).
- **Flecha de puntos:** health check del monitor de salud (táctica de detección de fallas).
- **Flecha de guiones:** copia periódica de datos hacia la base de analítica.

### Tabla de responsabilidades

| Elemento | Responsabilidad | Drivers |
|---|---|---|
| Aplicación web / móvil | Mostrar el panel y permitir la gestión de reservas. | CONST-1 |
| Balanceador de carga | Repartir la carga y derivar el tráfico a instancias sanas. | QA-4, QA-5 |
| API Gateway | Recibir todas las solicitudes externas y enrutarlas. | CRN-1 |
| Monitor de salud | Detectar instancias caídas y reiniciarlas. | QA-4 |
| Servicio de Usuarios | Gestionar cuentas, whitelists y permisos de itinerarios compartidos. | UC-2 |
| Servicio de Correo | Escanear correos y enviar las reservas encontradas al Servicio de Viajes. | UC-1 |
| Servicio de Viajes | Guardar reservas, agruparlas por viaje, archivar viajes terminados, permitir la gestión manual. | UC-4, UC-5 |
| Servicio de Integraciones | Obtener reservas, cambios y cancelaciones de terceros; contactar a la agencia. | UC-3, UC-6 |
| Servicio de Analítica | Responder consultas pesadas sin cargar al Servicio de Viajes. | UC-7 |

## Paso 7: Trade-offs y drivers cumplidos

### Trade-offs

- Ganamos disponibilidad y escalabilidad a cambio de más complejidad (más componentes que operar y monitorear).
- La redundancia mejora la disponibilidad pero aumenta el costo: cada servicio corre con al menos 3 instancias, unas 3 veces el costo de una sola.
- En esta iteración los servicios se llaman de forma síncrona. Si el Servicio de Viajes está lento, el Servicio de Correo tiene que esperar. Esto se revisa en la Iteración 2.

### Estado de los drivers

| Driver | Estado | Comentario | Verificación contra la medida |
|---|---|---|---|
| CRN-1 | Cumplido | La estructura general está definida. | No tiene medida. |
| CONST-1 | Cumplido | Hay aplicación web y móvil. | No tiene medida. |
| QA-4 | Parcial | Hay redundancia y detección de fallas. Falta replicar las bases de datos y pensar qué pasa si cae un centro de datos entero. | Medida: máximo 5 min por mes. El monitor hace ping cada 5 s y saca una instancia después de 3 pings sin respuesta (15 s). Como hay al menos 3 instancias, la caída de una no corta el servicio. Pero si falla una base de datos, recuperarla desde un respaldo lleva más de 30 min: todavía no se cumple. |
| QA-5 | Parcial | Hay escalado horizontal. Falta resolver los picos en el procesamiento de actualizaciones (Iteración 2). | Medida: 2 millones de usuarios activos semanales. En el pico llegan unas 20.000 solicitudes/s. Con 500 solicitudes/s por instancia, el servicio más cargado necesita 40 instancias, que el escalado automático agrega en 2 o 3 minutos. Falta el pico de actualizaciones. |
| UC-1 a UC-7 | Parcial | Cada caso de uso tiene un servicio responsable, falta el detalle. | No tienen medida. |

**Próxima iteración:** [Iteración 2](Iteracion-2) — actualización automática de viajes (UC-1, UC-5, QA-1, QA-5).
