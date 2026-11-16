# Vista de módulos — Trotamundos

Esta vista muestra cómo se divide el código de Trotamundos en módulos y qué módulos usan a otros. A
diferencia de la [vista de componentes y conectores](Vista-de-componentes-y-conectores), no muestra qué
pasa mientras el sistema funciona, sino cómo está organizado el código. Reúne los módulos que fuimos
definiendo en las iteraciones 1 a 7.

<img width="3200" height="2440" alt="vista-modulosNueva" src="https://github.com/user-attachments/assets/5b7139f1-bb98-4e77-a898-3ef27ee940f3" />


## Leyenda

- **Recuadro amarillo:** paquete. Es una aplicación o un microservicio; adentro están sus módulos.
- **Rectángulo violeta:** módulo de código. «interfaz» es un módulo que define cómo se usa a otros, y
  «adaptador» es un módulo que traduce la API de un tercero.
- **Rectángulo de guiones:** módulo futuro, todavía no existe.
- **Flecha de guiones:** "usa", el módulo de origen depende del de destino.
- **Flecha con triángulo blanco:** "implementa", el adaptador cumple la interfaz.

## Tabla de responsabilidades

| Paquete | Módulo | Responsabilidad | Iteración |
|---|---|---|---|
| Aplicaciones web y móvil | Pantallas del panel | Mostrar el panel y permitir la gestión manual de reservas. | 1, 4 |
| Aplicaciones web y móvil | Archivos de idioma | Textos y formatos de cada idioma, separados del código. | 4 |
| Aplicaciones web y móvil | Cache local | Guardar el último panel en el celular. | 4 |
| Aplicaciones web y móvil | Ventana de chat | Mostrar el chat del asistente virtual y consultar por respuestas. | 7 |
| API Gateway | Enrutamiento | Enviar cada solicitud al microservicio que corresponde. | 1 |
| Servicio de Autenticación | Inicio de sesión, Credenciales, Emisión de JWT | Verificar al usuario, guardar las contraseñas encriptadas y generar el JWT. | 5 |
| Servicio de Correo | Examinador | Decidir qué buzones revisar, priorizando a los usuarios con viajes próximos. | 2 |
| Servicio de Correo | Procesadores de correo | Detectar correos de viaje y publicar "ReservaDetectada". | 2 |
| Servicio de Correo | Filtro de remitentes | Procesar solo los correos de remitentes de la whitelist. | 5 |
| Servicio de Correo | Adaptador de correo (interfaz) y adaptadores | Leer el buzón de cada proveedor de correo. | 3 |
| Servicio de Correo | Tokens de correo | Guardar encriptados los permisos OAuth de solo lectura. | 5 |
| Servicio de Integraciones | Adaptador de proveedor de viaje (interfaz) y adaptadores | Traducir la API de cada aerolínea, hotel o rentadora y publicar "ReservaActualizada". | 3 |
| Servicio de Integraciones | Adaptadores de agencias y de redes sociales | Derivar problemas a la agencia y compartir itinerarios. | 3 |
| Servicio de Integraciones | Configuración de proveedores | Datos de cada proveedor fuera del código. | 3 |
| Servicio de Viajes | Consumidores de eventos | Tomar los eventos del broker e ignorar los repetidos. | 2 |
| Servicio de Viajes | Gestor de viajes | Guardar y agrupar reservas, separar lecturas y escrituras, invalidar la cache y publicar "ViajeActualizado". | 2, 4, 6 |
| Servicio de Viajes | Tarea de archivado | Archivar los viajes terminados. | 2 |
| Servicio de Usuarios | Cuentas y preferencias, Permisos de itinerarios, Filtros y whitelist | Datos del usuario, quién puede ver cada itinerario y sus remitentes seguros. | 1, 5 |
| Servicio de Analítica | Anonimizador | Quitar los datos personales de los eventos antes de enviarlos a la base global. | 6 |
| Servicio de Analítica | Procesadores Map-Reduce | Ejecutar consultas pesadas en paralelo sobre el histórico anonimizado. | 6 |
| Servicio de Analítica | Consultas analíticas | Responder las consultas pesadas del equipo de datos. | 1, 6 |
| Servicio de Asistente Virtual | Núcleo de conversación | Mantener el contexto, detectar la intención y elegir el plug-in. | 7 |
| Servicio de Asistente Virtual | Reglas de intenciones | Configuración externa con palabras clave y respuestas por idioma. | 7 |
| Servicio de Asistente Virtual | Plug-in (interfaz) y plug-ins (estado, reprogramación, problemas menores, derivación) | Resolver cada tipo de consulta de forma independiente y derivar los casos complejos. | 7 |
| Módulos compartidos | Validador de Intercepción | Validar el JWT y los permisos. Lo usan el API Gateway y todos los microservicios. | 5 |
| Módulos compartidos | Contratos de eventos | Formato de "ReservaDetectada", "ReservaActualizada", "FiltrosActualizados" y "ViajeActualizado". | 2, 5, 6 |

## Relación con las decisiones

- **[ADR-003](ADR-003-Patron-adapter) (Adapter):** cada tercero tiene un adaptador que implementa una
  interfaz común. Para sumar trenes o autobuses se agrega un adaptador nuevo sin modificar los demás (QA-10).
- **[ADR-005](ADR-005-Patron-validador-de-intercepcion) (Validador de Intercepción):** es un módulo
  compartido, así las reglas de seguridad se escriben una sola vez y se reutilizan en todos los servicios.
- **[ADR-001](ADR-001-Estilo-microservicios) (Microservicios):** cada microservicio es un paquete separado y
  no usa módulos internos de otro. Solo comparten el Validador y los contratos de eventos.
- **[ADR-016](ADR-016-Patron-service-data-replication) (Service Data Replication):** el Servicio de Analítica mantiene su propia base a partir del evento `ViajeActualizado`, ya anonimizado en cada región (UC-7, CONST-6).
- **[ADR-018](ADR-018-Patron-plug-in) (Plug-in):** cada tipo de consulta del asistente virtual es un módulo independiente que implementa la interfaz del núcleo (UC-8, QA-12).
