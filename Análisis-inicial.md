# Análisis inicial — Paso 1: Reconocer los drivers

## Diagrama de contexto

Antes de empezar con ADD definimos los límites del sistema y con quién interactúa.

<img width="750" alt="contexto" src="https://github.com/user-attachments/assets/56455429-da8a-44d4-abb5-63318d80e095" />


**Leyenda:** el recuadro amarillo es el límite del sistema Trotamundos. Los ovalos son personas
(actores). Los rectángulos de afuera son sistemas externos. Las flechas indican quién inicia la
comunicación; la flecha doble indica que la comunicación va en ambos sentidos. La línea punteada es una
integración futura (QA-10).

## 1. Requerimientos funcionales (UC)

- **UC-1: Procesamiento de correo:** el sistema debe sondear y escanear el correo electrónico de los usuarios en busca de correos relacionados con viajes para agregar automáticamente las reservas al itinerario.
- **UC-2: Filtros y whitelist:** debe permitir filtrar y crear listas de remitentes seguros (whitelist) para ciertos correos electrónicos de viaje.
- **UC-3: Integración con terceros:** el sistema debe integrarse con sistemas de viajes e interfaces de agencias de terceros a través de APIs estándar (por ejemplo, intercambios de aerolíneas o rentadoras) para obtener detalles de las reservas, actualizaciones y cancelaciones.
- **UC-4: Gestión manual:** los clientes deben poder agregar, actualizar o eliminar sus reservas existentes de forma manual dentro del panel.
- **UC-5: Ciclo de vida del viaje:** los elementos del panel deben poder agruparse por viaje y, una vez que el viaje se completa, deben archivarse o eliminarse automáticamente de la vista principal.
- **UC-6: Resolución de problemas:** el sistema debe integrarse con la agencia de viajes preferida del usuario para facilitar una rápida resolución de problemas.
- **UC-7: Analítica de datos:** el sistema debe recopilar datos analíticos de los viajes (tendencias, destinos, cancelaciones) para su monetización por parte del equipo de datos, lo que implica ejecutar consultas analíticas pesadas.
- **UC-8: Asistente virtual (chatbot):** el sistema debe ofrecer un bot conversacional integrado que actúe como primer nivel de soporte para gestionar reprogramaciones, consultas de estado y problemas menores, derivando a la agencia de viajes preferida del usuario únicamente los casos complejos.

## 2. Atributos de calidad (QA)

- **QA-1: Performance:** las actualizaciones de viaje deben presentarse en la aplicación dentro de los 5 minutos posteriores a su generación por la fuente externa.
- **QA-2: Performance:** el tiempo de respuesta desde la web debe ser de 800 ms.
- **QA-3: Performance:** en plataformas móviles, el primer despliegue de contenido (*First Contentful Paint*) debe ocurrir en menos de 1,4 segundos.
- **QA-4: Disponibilidad:** el sistema es de uso global y debe ser accesible en todo momento, tolerando un máximo de 5 minutos por mes de inactividad no planificada.
- **QA-5: Escalabilidad:** la plataforma debe soportar 15 millones de cuentas, operar con 2 millones de usuarios activos semanales y soportar picos de tráfico ante eventos disruptivos masivos.
- **QA-6: Interoperabilidad:** integración fluida con intercambios de aerolíneas, hoteles y arrendadoras a través de APIs estándar.
- **QA-7: Interoperabilidad:** el sistema debe interoperar con proveedores de correo para el escaneo de mensajes y con redes sociales para compartir itinerarios.
- **QA-8: Seguridad:** el sistema debe garantizar el acceso seguro y autorizado a los correos.
- **QA-9: Seguridad:** el sistema debe permitir compartir itinerarios asegurando que solo las personas designadas puedan verlos.
- **QA-10: Evolucionabilidad:** la arquitectura debe prever la integración futura de otros medios de transporte (trenes, autobuses), apoyándose en ADRs y contratos para tener alta trazabilidad.
- **QA-11: Usabilidad:** se requiere una interfaz rica, y el sistema debe estar preparado para operar en el mercado internacional (varios idiomas y regiones).
- **QA-12: Performance:** el asistente virtual debe responder cada mensaje del usuario en menos de 3 segundos.

## 3. Restricciones (CONST)

- **CONST-1:** el sistema debe poder usarse desde la web y desde dispositivos móviles.
- **CONST-2:** la integración con terceros (aerolíneas, hoteles, rentadoras, agencias, correo y redes sociales) se hace a través de las APIs que ellos ofrecen.
- **CONST-3:** la arquitectura se documenta con ADRs en formato MADR y con vistas arquitectónicas, en una Wiki de GitHub.
- **CONST-4:** el proceso ADD debe tener como mínimo 4 iteraciones.
- **CONST-5:** el prototipo debe seguir un enfoque *spec-driven* (contratos definidos antes de programar).
- **CONST-6:** los datos personales de cada usuario deben guardarse en la región donde se registró, para cumplir las leyes de protección de datos de cada país.

## 4. Preocupaciones (CRN)

- **CRN-1:** establecer la estructura general del sistema.

## 5. Escenarios SEI de cada atributo de calidad

### SEI 1 (QA-1: Performance)
| Parte | Descripción |
|---|---|
| Fuente | Un proveedor externo (aerolínea, hotel o rentadora) |
| Estímulo | Genera un cambio en una reserva (por ejemplo, cambia el horario de un vuelo) |
| Ambiente | Operación normal |
| Artefacto | Módulo de gestión de viajes |
| Respuesta | El sistema recibe el cambio y actualiza el viaje que ve el usuario |
| Medida de respuesta | El cambio se ve en la aplicación dentro de los 5 minutos posteriores a su generación |

### SEI 2 (QA-2: Performance)
| Parte | Descripción |
|---|---|
| Fuente | Un usuario |
| Estímulo | Solicita ver su panel de viajes desde la web |
| Ambiente | Operación normal |
| Artefacto | Aplicación web y servidor |
| Respuesta | El sistema devuelve el panel con los viajes del usuario |
| Medida de respuesta | Responde en menos de 800 ms |

### SEI 3 (QA-3: Performance)
| Parte | Descripción |
|---|---|
| Fuente | Un usuario |
| Estímulo | Abre la aplicación móvil |
| Ambiente | Operación normal |
| Artefacto | Aplicación móvil |
| Respuesta | Se muestra en pantalla el primer contenido del panel |
| Medida de respuesta | El primer contenido aparece en menos de 1,4 segundos |

### SEI 4 (QA-4: Disponibilidad)
| Parte | Descripción |
|---|---|
| Fuente | Una falla interna (de hardware o de software) |
| Estímulo | Un servidor deja de responder |
| Ambiente | Operación normal |
| Artefacto | Servidores del sistema |
| Respuesta | El sistema detecta la falla y deriva el tráfico a otra instancia; el usuario sigue accediendo |
| Medida de respuesta | Como máximo 5 minutos por mes de inactividad no planificada |

### SEI 5 (QA-5: Escalabilidad)
| Parte | Descripción |
|---|---|
| Fuente | Usuarios de la plataforma |
| Estímulo | Llega un pico masivo de tráfico por un evento disruptivo (por ejemplo, una tormenta que cancela vuelos) |
| Ambiente | Sobrecarga (pico de tráfico) |
| Artefacto | Servidores del sistema |
| Respuesta | El sistema agrega instancias automáticamente y sigue atendiendo a todos los usuarios |
| Medida de respuesta | Soporta 15 millones de cuentas y 2 millones de usuarios activos semanales; durante el pico se sigue cumpliendo QA-2 |

### SEI 6 (QA-6: Interoperabilidad)
| Parte | Descripción |
|---|---|
| Fuente | Sistema externo de una aerolínea, hotel o rentadora |
| Estímulo | Envía los datos de una reserva (detalle, actualización o cancelación) por su API estándar |
| Ambiente | Operación normal |
| Artefacto | Módulo de integraciones |
| Respuesta | El sistema traduce los datos a su formato interno y actualiza la reserva |
| Medida de respuesta | Al menos el 99 % de los mensajes se procesa sin intervención manual |

### SEI 7 (QA-7: Interoperabilidad)
| Parte | Descripción |
|---|---|
| Fuente | Un usuario |
| Estímulo | Conecta su cuenta de correo o comparte un itinerario en una red social |
| Ambiente | Operación normal |
| Artefacto | Módulo de correo y módulo de compartir |
| Respuesta | El sistema se conecta con el proveedor a través de su API y realiza la acción |
| Medida de respuesta | Los primeros correos de viaje se procesan en menos de 5 minutos; la publicación en la red social tarda menos de 3 segundos |

### SEI 8 (QA-8: Seguridad)
| Parte | Descripción |
|---|---|
| Fuente | Un atacante o un usuario no autorizado |
| Estímulo | Intenta acceder a los correos de otro usuario |
| Ambiente | Operación normal |
| Artefacto | Módulo de procesamiento de correo y sus credenciales |
| Respuesta | El sistema rechaza el acceso. Solo lee el correo con el permiso del usuario (solo lectura) y nunca guarda su contraseña |
| Medida de respuesta | El 100 % de los accesos no autorizados se bloquea y se registra; no se almacena ninguna contraseña |

### SEI 9 (QA-9: Seguridad)
| Parte | Descripción |
|---|---|
| Fuente | Un usuario no designado |
| Estímulo | Intenta ver un itinerario compartido por otro usuario |
| Ambiente | Operación normal |
| Artefacto | Módulo de gestión de itinerarios |
| Respuesta | El sistema verifica la identidad y los permisos, niega el acceso a quien no fue designado y registra el intento. Quienes sí fueron designados lo ven |
| Medida de respuesta | El 100 % de los accesos no autorizados se bloquea, el intento se registra en menos de 1 segundo y la verificación de permisos suma menos de 200 ms al tiempo de respuesta |

### SEI 10 (QA-10: Evolucionabilidad)
| Parte | Descripción |
|---|---|
| Fuente | El negocio (equipo de producto) |
| Estímulo | Pide agregar un nuevo medio de transporte (por ejemplo, trenes) |
| Ambiente | Tiempo de desarrollo |
| Artefacto | Módulo de integraciones y modelo de reservas |
| Respuesta | Se agrega un conector nuevo sin modificar los módulos existentes, y la decisión queda registrada en un ADR con trazabilidad a su driver |
| Medida de respuesta | Se incorpora en un tiempo menor a 2 semanas, sin modificar ningún módulo existente; el 100 % de las decisiones relacionadas tiene ADR |

### SEI 11 (QA-11: Usabilidad)
| Parte | Descripción |
|---|---|
| Fuente | Un usuario final de un mercado internacional |
| Estímulo | Accede al sistema y quiere realizar una tarea habitual con la interfaz en su idioma y formatos locales |
| Ambiente | Operación normal |
| Artefacto | Interfaz de usuario |
| Respuesta | La interfaz se presenta en el idioma y con los formatos del usuario, con componentes interactivos ricos, y el usuario completa la tarea sin ayuda |
| Medida de respuesta | Completa la tarea en menos de 2 minutos, con una tasa de error menor al 5 % |

### SEI 12 (QA-12: Performance)

| Parte | Descripción |
|---|---|
| Fuente | Un usuario |
| Estímulo | Le escribe al asistente virtual (por ejemplo, "¿mi vuelo de mañana sigue en horario?") |
| Ambiente | Operación normal |
| Artefacto | Asistente virtual |
| Respuesta | El asistente detecta la consulta, busca los datos del viaje y responde |
| Medida de respuesta | Responde cada mensaje en menos de 3 segundos |

## 6. Árbol de utilidad

Cada escenario tiene una prioridad **(importancia para el negocio, dificultad técnica)**, con valores
H (alta), M (media) y L (baja).


<img width="1780" height="2120" alt="utilitytree" src="https://github.com/user-attachments/assets/48376c2b-12d8-4f24-a574-4835415acff2" />


## 7. Supuestos para verificar las medidas

Para comprobar en el Paso 7 de cada iteración si se cumple cada medida, usamos estos supuestos de carga:

| Supuesto | Valor |
|---|---|
| Usuarios usando la aplicación al mismo tiempo en un pico | 10 % de los 2 millones de activos semanales = 200.000 |
| Solicitudes de cada usuario activo | 1 cada 10 segundos, es decir, 20.000 solicitudes por segundo en el pico |
| Solicitudes que atiende una instancia de un microservicio | 500 por segundo |
| Cuentas con un viaje en los próximos 7 días o en curso | 10 % de 15 millones = 1,5 millones |
| Buzones de proveedores que avisan los correos nuevos (Gmail, Outlook) | 80 % de 15 millones = 12 millones |
| Reservas afectadas por cada vuelo cancelado | 10 |
| Latencia de red entre el usuario y su región | 100 ms |
| Latencia extra si el usuario está en otra región | 150 ms |
| Disponibilidad pedida por QA-4 | 5 minutos por mes, aproximadamente 99,99 % |
| Consultas del panel que se responden desde la cache | 90 % |
| Tiempo del API Gateway / de la cache | 20 ms / 10 ms |
| Validar el JWT / consultar un permiso | 1 ms / 20 ms |
| Buzones que revisa un procesador de correo | 25 por segundo |
| Eventos que procesa un consumidor | 100 por segundo |
| Vuelos cancelados en una tormenta grande | 50.000 |
| Reservas en el histórico de analítica | 180 millones (15 millones de cuentas, 4 reservas por año, 3 años) |
| Reservas que recorre un procesador Map-Reduce | 1 millón por minuto |


