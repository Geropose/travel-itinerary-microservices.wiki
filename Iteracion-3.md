# Iteración 3 — Integraciones con terceros

## Paso 2: Drivers seleccionados

En esta iteración resolvemos cómo se conecta Trotamundos con los sistemas externos: proveedores de viaje, agencias, proveedores de correo y redes sociales. También retomamos lo que quedó pendiente de la Iteración 2 (cómo recibe el Servicio de Integraciones los cambios de cada proveedor):

- **UC-3:** integración con terceros, obtener reservas, actualizaciones y cancelaciones de aerolíneas, hoteles y rentadoras.
- **UC-6:** resolución de problemas, derivar el problema del usuario a su agencia de viajes preferida.
- **QA-6 (H, M):** interoperabilidad con aerolíneas, hoteles y rentadoras a través de APIs estándar.
- **QA-7 (H, M):** interoperabilidad con proveedores de correo y redes sociales.
- **QA-10 (M, M):** evolucionabilidad, prever la integración futura de otros medios de transporte.
- **QA-1 (H, H):** performance, las actualizaciones deben verse en la aplicación dentro de los 5 minutos (pendiente de la Iteración 2).

## Paso 3: Elementos a refinar

- **Servicio de Integraciones:** cómo se conecta con cada proveedor de viaje, con las agencias y con las redes sociales.
- **Servicio de Correo:** cómo se conecta con cada proveedor de correo.

## Paso 4: Tácticas y patrones

### Tácticas propuestas

**Táctica 1: Adherirse a estadares** — *Interoperabilidad.* Nos comunicamos con los terceros usando los protocolos y formatos estándar que ellos ofrecen (REST, JSON, XML).

Ventajas:
* No hay que inventar un protocolo para cada proveedor.
* La mayoría de los proveedores ya ofrece estas interfaces.

Desventajas:
* Cada proveedor usa el estándar a su manera: los datos igual hay que traducirlos.
* Dependemos de los cambios de versión de las APIs de cada proveedor.

**Táctica 2: Usar un intermediario** — *Interoperabilidad.* Ningún servicio habla directo con un tercero: todas las conexiones pasan por un componente intermedio que traduce los datos al formato interno de Trotamundos.

Ventajas:
* El resto del sistema no conoce los detalles de cada proveedor.
* Si un proveedor cambia su API, solo se modifica el intermediario.

Desventajas:
* Agrega un paso más en cada comunicación.
* Si el intermediario falla, se cortan las integraciones.

**Táctica 3: Configurar comportamiento** — *Evolucionabilidad.* Los datos de cada proveedor (dirección de su API, credenciales, cada cuánto consultarlo) se guardan en una configuración y no en el código.

Ventajas:
* Cambiar los datos de un proveedor no requiere programar ni volver a desplegar.
* Facilita sumar proveedores nuevos.

Desventajas:
* Una configuración mal cargada puede cortar la integración con un proveedor.

### Patrones propuestos

**Patrón 1: Enterprise Service Bus (ESB).** Un bus central recibe los mensajes de todos los terceros, los traduce y los envía al servicio que corresponde.

Ventajas:
* Toda la traducción y el enrutamiento están en un solo lugar.
* Existen productos que ya lo resuelven.

Desventajas:
* Es un componente grande y pesado que concentra toda la lógica de integración.
* Si el bus falla o se satura, se cortan todas las integraciones a la vez.
* Suma una herramienta compleja que el equipo no conoce.

**Patrón 2: Adapter.** Cada tercero tiene su propio adaptador, que traduce su API al formato interno de Trotamundos. Todos los adaptadores de un mismo tipo ofrecen la misma interfaz hacia adentro.

Ventajas:
* Agregar un proveedor nuevo es agregar un adaptador nuevo, sin modificar los existentes.
* Si un adaptador falla, los demás siguen funcionando.
* Cada adaptador es chico y fácil de probar.

Desventajas:
* Hay que programar y mantener un adaptador por cada tercero.
* Puede haber código repetido entre adaptadores parecidos.

**Patrón 3: Wrapper.** Cada tercero se envuelve en un componente que simplifica su API, pero cada wrapper mantiene la forma de trabajar de su proveedor: no hay una interfaz común hacia adentro.

Ventajas:
* Es más rápido de programar que un adaptador, porque no traduce todo al formato interno.
* Aísla los detalles de conexión de cada tercero (dirección, credenciales).

Desventajas:
* El Servicio de Integraciones tiene que conocer la interfaz de cada wrapper: sumar un proveedor nuevo obliga a modificarlo, lo que va en contra de QA-10.
* La traducción de los datos queda repartida en los servicios que usan cada wrapper.

### Justificación de la elección

Elegimos Adapter. Encaja con los microservicios que ya tenemos: los adaptadores viven dentro del Servicio de Integraciones y del Servicio de Correo, sin sumar un componente central nuevo como el ESB. Ademas, resuelve QA-10: para sumar trenes o autobuses alcanza con agregar un adaptador nuevo, sin tocar los existentes. Descartamos Wrapper porque no ofrece una interfaz común: sumar trenes obligaría a modificar el Servicio de Integraciones.

Las tres tácticas se aplican directamente: los adaptadores usan las APIs estándar de cada tercero, el Servicio de Integraciones y el Servicio de Correo funcionan como intermediarios, y los datos de cada proveedor se cargan por configuración. Decisión registrada en [ADR-003](ADR-003-Patron-adapter).

## Paso 5: Instanciación de componentes

| Componente | Qué hace |
|---|---|
| Adaptadores de proveedores de viaje | Uno por aerolínea, hotel o rentadora. Si el proveedor avisa los cambios, el adaptador los recibe; si no, lo consulta cada 2 minutos. Traduce los datos al formato interno y publica el evento "ReservaActualizada". Parte del Servicio de Integraciones. |
| Adaptadores de agencias | Uno por agencia de viajes. Envían el problema del usuario a su agencia preferida. Parte del Servicio de Integraciones. |
| Adaptadores de redes sociales | Uno por red social. Publican el itinerario que el usuario quiere compartir. Parte del Servicio de Integraciones. |
| Adaptador de trenes y autobuses | Futuro. Se agrega cuando se sumen estos medios de transporte, sin modificar los demás adaptadores. |
| Adaptadores de correo | Uno por proveedor de correo. Reciben los avisos de correos nuevos de los proveedores que los envían (notificaciones push), y los procesadores de correo leen los buzones a través de ellos. Parte del Servicio de Correo. |

La publicación en redes sociales, que en la Iteración 1 hacía el Servicio de Viajes, pasa al Servicio de Integraciones: así todas las conexiones con terceros, salvo el correo, quedan en un mismo lugar. El resto de los componentes de las iteraciones anteriores no cambia.

## Paso 6: Diagrama de la arquitectura

<img width="800" alt="iteracion3" src="https://github.com/user-attachments/assets/516d9c95-d021-4892-bbd5-f9359f5bfe83"/>

### Leyenda

- **Rectángulo violeta:** componente del sistema.
- **Rectángulo gris:** sistema externo, que no desarrollamos nosotros.
- **Recuadro amarillo:** microservicio que refinamos en esta iteración; adentro están sus partes.
- **Rectángulo naranja:** broker de mensajes.
- **Caja y flecha de guiones:** elemento futuro, todavía no existe.
- **"×N":** hay varios componentes del mismo tipo, uno por cada tercero.
- **Flecha continua:** solicitud síncrona por HTTP/REST.
- **Flecha doble:** comunicación en ambos sentidos.
- **Flecha gruesa:** evento asíncrono.

### Tabla de responsabilidades

| Elemento | Responsabilidad | Drivers |
|---|---|---|
| Adaptadores de proveedores de viaje | Recibir o consultar los cambios de cada proveedor, traducirlos y publicar "ReservaActualizada". | UC-3, QA-6, QA-1 |
| Adaptadores de agencias | Enviar el problema del usuario a su agencia preferida. | UC-6 |
| Adaptadores de redes sociales | Publicar el itinerario compartido en cada red social. | QA-7 |
| Adaptador de trenes y autobuses | Integrar nuevos medios de transporte en el futuro. | QA-10 |
| Adaptadores de correo | Leer los buzones de cada proveedor de correo. | QA-7 |

## Paso 7: Trade-offs y drivers cumplidos

### Trade-offs

- Ganamos facilidad para sumar terceros a cambio de programar y mantener un adaptador por cada uno.
- Los proveedores que no avisan sus cambios hay que consultarlos cada 2 minutos, lo que suma tráfico.
- Si un proveedor cambia su API, su adaptador deja de funcionar hasta que lo actualicemos. Los demás siguen funcionando.

### Estado de los drivers

| Driver | Estado | Comentario | Verificación contra la medida |
|---|---|---|---|
| UC-3 | Cumplido | Cada proveedor de viaje tiene su adaptador, que obtiene reservas, cambios y cancelaciones. | No tiene medida. |
| UC-6 | Cumplido | Los problemas se derivan a la agencia preferida a través de su adaptador. | No tiene medida. La derivación es una solicitud al adaptador de la agencia y tarda segundos. |
| QA-6 | Cumplido en diseño | Los proveedores de viaje se integran por sus APIs estándar a través de adaptadores. | Medida: 99 % sin intervención manual. Cada adaptador traduce el formato estándar de su proveedor y registra los mensajes que no puede traducir. El porcentaje se mide en el prototipo con un lote de mensajes de prueba de cada proveedor simulado. |
| QA-7 | Parcial | Hay adaptadores para correo y redes sociales. Falta el acceso seguro a los correos. | Medida: primeros correos en menos de 5 min y publicación en menos de 3 s. Al conectar una cuenta, el Examinador la revisa con prioridad máxima en el primer minuto: los primeros correos se procesan en menos de 2 min. Publicar en una red social es una llamada al adaptador de alrededor de 1 s. |
| QA-10 | Cumplido | Un nuevo medio de transporte se suma con un adaptador nuevo, sin modificar los existentes. | Medida: menos de 2 semanas y ningún módulo modificado. Sumar trenes es un adaptador nuevo, su configuración y su ADR: estimamos 1 semana de desarrollo y 0 módulos modificados. |
| QA-1 | Cumplido | Los cambios de los proveedores se reciben o se consultan cada pocos minutos y llegan al panel por el broker. | Medida: 5 min. Peor caso: proveedor sin aviso, consultado cada 2 min, más segundos de traducción y broker, más 100 s de cola en un pico (Iteración 2): alrededor de 3 min 50 s. |

**Próxima iteración:** [Iteración 4](Iteracion-4) — panel web y móvil (UC-4, QA-2, QA-3, QA-11).
