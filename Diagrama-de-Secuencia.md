# Diagramas de secuencia — Trotamundos

**Tipo de vista:** Comportamiento dinámico / interacciones.  
**Alcance:** Dos escenarios de la arquitectura diseñada en ADD.  
**Responsable de la documentación:** Geronimo, Gonzalo, Facundo, Juan Pedro

**Estado:** Comportamiento esperado; no representa una ejecución verificada del prototipo.

## 1. Propósito

Los siguientes diagramas complementan la vista estática de componentes y conectores. Explican el orden de los mensajes entre componentes para dos escenarios importantes: la incorporación automática de una reserva y la consulta segura de un itinerario compartido.

## 2. Escenario A: incorporación automática de reservas desde el correo

**Requerimientos relacionados:** UC-1 (procesamiento de correo), UC-2 (filtros y whitelist), UC-5 (ciclo de vida del viaje).  
**Atributos de calidad relacionados:** QA-1 (actualización dentro de cinco minutos), QA-5 (escalabilidad), QA-7 (interoperabilidad), QA-8 (acceso seguro al correo).  
**Decisiones vinculadas:** ADR-002, ADR-003 y ADR-005.

<img width="2100" height="1075" alt="secuencia-reserva-correo" src="https://github.com/user-attachments/assets/ee535e5c-5c57-493d-9d9d-666847dc3f00" />


### Flujo principal

1. El examinador del Servicio de Correo selecciona los buzones que corresponde revisar, priorizando usuarios con viajes próximos.
2. El adaptador del proveedor de correo consulta únicamente mensajes accesibles mediante permisos autorizados; el sistema no necesita guardar la contraseña del correo del usuario.
3. El procesador de correo filtra los remitentes y analiza los mensajes para detectar información de reservas.
4. Ante una reserva válida, publica el evento `ReservaDetectada` en el broker.
5. Un consumidor del Servicio de Viajes recibe el evento y verifica que no se haya aplicado previamente.
6. El gestor de viajes incorpora o actualiza la reserva, asociándola al viaje correspondiente.
7. Tras persistir el cambio, se confirma el procesamiento del evento. Si el panel estuviera cacheado, el Servicio de Viajes debe invalidar su entrada para reflejar la información actualizada en una consulta posterior.

### Alternativas y errores relevantes

- **Remitente no permitido:** el filtro descarta o no procesa el mensaje según la whitelist del usuario.
- **Sin permisos de correo:** el acceso se rechaza; no se leen mensajes del buzón.
- **Evento duplicado:** el consumidor reconoce la operación ya realizada y evita una reserva duplicada.
- **Falla temporal de Viajes:** el broker conserva el evento pendiente de procesamiento, de acuerdo con las garantías del mecanismo de mensajería que se configure.
- **Correo no reconocido:** no se crea una reserva automáticamente.

### Relación con los atributos de calidad

El desacoplamiento por eventos permite que el Servicio de Correo continúe procesando mensajes aunque Viajes esté temporalmente ocupado. El cumplimiento del límite de cinco minutos exige medir el tiempo de extremo a extremo, desde que ocurre la actualización en la fuente hasta que aparece en la aplicación; **no queda demostrado solamente por usar un broker**.

## 3. Escenario B: consulta de un itinerario compartido

**Requerimiento relacionado:** Funcionalidad de compartir itinerarios con personas designadas, incluida en QA-9.  
**Atributos de calidad relacionados:** QA-9 (seguridad de itinerarios), QA-2 (latencia de respuesta web), QA-4 (disponibilidad).  
**Decisiones vinculadas:** ADR-004 y ADR-005.

<img width="2100" height="1160" alt="secuencia-itinerario-compartido" src="https://github.com/user-attachments/assets/6918621a-145a-43c0-a697-ae5b91eaab3e" />

### Flujo principal

1. Una persona designada solicita ver el itinerario compartido desde la aplicación y presenta su JWT.
2. El API Gateway aplica el validador de intercepción y verifica que la solicitud tenga una identidad válida.
3. Para determinar si está autorizada, se consulta el permiso asociado al itinerario en el Servicio de Usuarios.
4. Si el solicitante figura entre las personas designadas, la solicitud se envía al Servicio de Viajes.
5. El Servicio de Viajes vuelve a validar la autorización como medida de defensa en profundidad.
6. El gestor obtiene los datos desde la caché del panel o la base de datos / réplica de lectura, según la ruta de lectura definida.
7. El sistema devuelve únicamente el itinerario al cual el solicitante tiene derecho de acceso.

### Alternativas y errores relevantes

- **JWT ausente, inválido o vencido:** se rechaza la solicitud antes de consultar el itinerario.
- **Persona no designada:** se deniega el acceso, sin devolver el contenido privado.
- **Permiso revocado:** las siguientes solicitudes deben respetar la revocación; la caché no debe evitar la validación del permiso.
- **Intento no autorizado:** se registra en el registro de accesos previsto en la iteración 5.
- **Falla de un servicio de autorización:** no se debe permitir acceso por defecto; la política segura es denegar hasta poder validar los permisos.

### Relación con los atributos de calidad

QA-9 exige bloquear el 100 % de intentos de acceso no autorizado, registrar el intento en menos de un segundo y sumar menos de 200 ms por verificación de permisos. Esas son **metas de diseño** que deberán verificarse mediante pruebas. La caché contribuye a QA-2, pero nunca sustituye la autorización.

## 4. Relación con las vistas y las iteraciones

| Diagrama | Iteraciones relacionadas | Qué documenta |
|---|---|---|
| Reserva por correo | 2, 3 y 5 | Eventos asíncronos, adaptadores, filtros y actualización de reservas. |
| Itinerario compartido | 4 y 5 | Consultas del panel, caché, control de identidad y autorización. |

Los diagramas presentan recorridos representativos de diseño. Los mensajes internos concretos, los tiempos y la ubicación definitiva de cada validación deberán contrastarse con contratos e implementación cuando exista el prototipo.

## 5. Referencias internas

- [Análisis inicial](An%C3%A1lisis-inicial)
- [Vista de componentes y conectores](01-Vista-de-componentes-y-conectores)
- [Iteración 2](Iteracion-2), [Iteración 3](Iteracion-3), [Iteración 4](Iteracion-4), [Iteración 5](Iteracion-5)
