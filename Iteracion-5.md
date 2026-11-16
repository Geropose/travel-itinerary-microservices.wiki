# Iteración 5 — Seguridad y privacidad

## Paso 2: Drivers seleccionados

En esta iteración resolvemos cómo se protege la información personal de los usuarios: el acceso a sus correos, los filtros de remitentes y los itinerarios compartidos. También retomamos lo que quedó pendiente de la Iteración 3 (el acceso seguro a los correos):

- **UC-2:** filtros y whitelist, filtrar y crear listas de remitentes seguros para los correos de viaje.
- **QA-8 (H, H):** seguridad, garantizar el acceso seguro y autorizado a los correos.
- **QA-9 (M, M):** seguridad, que solo las personas designadas puedan ver un itinerario compartido.
- **QA-7 (H, M):** interoperabilidad con proveedores de correo.

## Paso 3: Elementos a refinar

- **API Gateway:** cómo controla quién puede entrar al sistema.
- **Servicio de Usuarios:** cómo guarda los permisos de los itinerarios compartidos y las whitelists.
- **Servicio de Correo:** cómo accede a los buzones de forma segura y aplica los filtros.
- **Servicio de Viajes:** cómo controla quién puede ver un itinerario.

## Paso 4: Tácticas y patrones

### Tácticas propuestas

**Táctica 1: Autenticación centralizada (JWT)** — *Seguridad.* Un único servicio se encarga de verificar la identidad de los usuarios. Si las credenciales son correctas, genera un JWT firmado que el cliente envía en cada solicitud.

Ventajas:
* La gestión de identidad está en un solo lugar.
* Los demás servicios no manejan contraseñas: solo validan el token.

Desventajas:
* El servicio de autenticación es crítico: si se cae, nadie puede iniciar sesión.
* Un token sigue siendo válido hasta que vence, aunque se le quiten permisos al usuario.

**Táctica 2: Autorización** — *Seguridad.* Además de saber quién es el usuario, el sistema verifica qué puede hacer: solo el dueño y las personas designadas ven un itinerario, y el acceso al correo se hace con el permiso del usuario (OAuth), en modo solo lectura y sin guardar su contraseña.

Ventajas:
* Cada usuario accede solo a su propia información y a la que le compartieron.
* Trotamundos nunca conoce la contraseña del correo del usuario.

Desventajas:
* Hay que guardar y mantener actualizados los permisos.
* Verificar permisos en cada solicitud suma tiempo de respuesta.

**Táctica 3: Validación de acceso en cada servicio (defensa en profundidad)** — *Seguridad.* No se confía únicamente en el API Gateway: cada microservicio también valida el JWT y los permisos antes de ejecutar una operación.

Ventajas:
* Si alguien logra saltear el gateway, igual no puede acceder a los datos.
* Cada servicio protege su propia información.

Desventajas:
* La validación se repite en el gateway y en cada servicio, lo que suma latencia.
* Hay que mantener las mismas reglas en todos los servicios.

### Patrones propuestos

**Patrón 1: Proxy.** Delante de cada servicio se ubica un componente intermediario que controla el acceso y, si la solicitud es válida, se la pasa al servicio.

Ventajas:
* El servicio protegido no se modifica.
* El control queda cerca del recurso que se protege.

Desventajas:
* Hay que tener un proxy por cada servicio.
* La lógica de seguridad queda repartida y es difícil mantenerla igual en todos.

**Patrón 2: Validador de Intercepción.** Todas las solicitudes son interceptadas antes de llegar a la lógica del servicio. El validador revisa el token, los permisos y los datos de entrada, rechaza lo que no es válido y registra el intento.

Ventajas:
* Las reglas de validación están en un solo componente que se reutiliza.
* Los accesos no autorizados se rechazan antes de llegar a los datos.
* Cada intento rechazado queda registrado.

Desventajas:
* Suma un paso en cada solicitud.
* Si está mal configurado, puede bloquear accesos válidos.

**Patrón 3: Gateway (control solo en el API Gateway).** Toda la seguridad se valida una sola vez en el API Gateway, que ya es el único punto de entrada. Los microservicios confían en todo lo que les llega.  

Ventajas:
* Hay una sola validación por solicitud, así que suma menos latencia.
* Las reglas de seguridad están en un solo lugar.

Desventajas:
* Si alguien llega a un servicio sin pasar por el gateway (por ejemplo, desde otro servicio comprometido), accede a los datos sin ningún control.
* No cumple con la defensa en profundidad.

### Justificación de la elección

Elegimos **Validador de Intercepción**. Concentra las reglas de seguridad en un componente reutilizable, en lugar de repartirlas en un proxy por servicio. Lo ubicamos en el API Gateway, que ya es el único punto de entrada al sistema, y también en cada microservicio, para cumplir con la defensa en profundidad. Descartamos validar solo en el gateway porque, si alguien lo saltea, los datos quedan sin protección.

Las tres tácticas se aplican directamente: el Servicio de Autenticación genera los JWT, los validadores verifican la autorización en el gateway y en cada servicio, y el acceso al correo se hace con el permiso del usuario. Decisiones registradas en [ADR-005](ADR-005-Patron-validador-de-intercepcion), [ADR-014](ADR-014-Tactica-autenticacion-centralizada-jwt) y [ADR-015](ADR-015-Tactica-acceso-al-correo-con-oauth).

## Paso 5: Instanciación de componentes

| Componente | Qué hace |
|---|---|
| Servicio de Autenticación | Nuevo microservicio. Valida las credenciales del usuario, guarda las contraseñas con hash (nadie puede leerlas) y genera el JWT. |
| Validador de Intercepción | Está en el API Gateway y en cada microservicio. Valida el JWT y los permisos de cada solicitud, rechaza las no autorizadas y las envía al registro de accesos. |
| Registro de accesos | Guarda los intentos de acceso no autorizado. |
| Permisos de itinerarios | Guarda qué personas fueron designadas para ver cada itinerario. Parte del Servicio de Usuarios. |
| Filtros y whitelist | Guarda los filtros y las listas de remitentes seguros de cada usuario y publica el evento "FiltrosActualizados". Parte del Servicio de Usuarios. |
| Filtro de remitentes | Aplica la whitelist del usuario: solo se procesan los correos de remitentes permitidos. Parte del Servicio de Correo. |
| Tokens de correo | Guarda encriptados los permisos OAuth de solo lectura que el usuario le dio a Trotamundos. Los adaptadores de correo los usan para leer el buzón. Parte del Servicio de Correo. |

El resto de los componentes de las iteraciones anteriores no cambia.

## Paso 6: Diagrama de la arquitectura

<img width="800" alt="iteracion5" src="https://github.com/user-attachments/assets/559507db-c747-432c-a5ef-c97e06fa37fa" />

### Leyenda

- **Rectángulo violeta:** componente del sistema.
- **Cilindro violeta:** base de datos o registro.
- **Rectángulo gris:** sistema externo, que no desarrollamos nosotros.
- **Recuadro amarillo:** microservicio refinado; adentro están sus partes.
- **Rectángulo naranja:** broker de mensajes.
- **Rectángulo con borde rojo:** Validador de Intercepción.
- **Flecha continua:** solicitud síncrona por HTTP/REST.
- **Flecha gruesa:** evento asíncrono.

### Tabla de responsabilidades

| Elemento | Responsabilidad | Drivers |
|---|---|---|
| Servicio de Autenticación | Autenticar a los usuarios y generar el JWT. | QA-8, QA-9 |
| Validador de Intercepción | Validar el JWT y los permisos en el gateway y en cada servicio. | QA-8, QA-9 |
| Registro de accesos | Registrar los intentos de acceso no autorizado. | QA-8, QA-9 |
| Permisos de itinerarios | Indicar quién puede ver cada itinerario compartido. | QA-9 |
| Filtros y whitelist | Guardar las whitelists y avisar sus cambios. | UC-2 |
| Filtro de remitentes | Procesar solo los correos de remitentes permitidos. | UC-2, QA-8 |
| Tokens de correo | Acceder al buzón con permiso del usuario, solo lectura y sin contraseña. | QA-8, QA-7 |

## Paso 7: Trade-offs y drivers cumplidos

### Trade-offs

- Ganamos seguridad a cambio de performance: validar en el gateway y en cada servicio suma unos 25 ms en cada solicitud.
- El Servicio de Autenticación es crítico: si se cae, nadie puede iniciar sesión, así que también se replica.
- Un JWT sigue siendo válido hasta que vence, así que le damos una duración de 15 minutos para que un permiso quitado deje de servir rápido.

### Estado de los drivers

| Driver | Estado | Comentario | Verificación contra la medida |
|---|---|---|---|
| UC-2 | Cumplido | El usuario gestiona su whitelist y el Servicio de Correo solo procesa correos de remitentes permitidos. | No tiene medida. |
| QA-8 | Cumplido en diseño | El correo se lee con permiso OAuth de solo lectura, los tokens están encriptados, no se guardan contraseñas y los accesos no autorizados se rechazan y registran. | Medida: 100 % de los accesos no autorizados bloqueados y registrados, y ninguna contraseña guardada. Toda solicitud pasa por un validador y no existe ningún campo para guardar contraseñas de correo. El 100 % se comprueba en el prototipo con pruebas de acceso sin token y con el token de otro usuario. |
| QA-9 | Cumplido | Solo el dueño y las personas designadas ven el itinerario; los demás intentos se rechazan y registran. | Medida: registro en menos de 1 s y menos de 200 ms extra. Validar el JWT no usa la red (1 ms por validador) y consultar el permiso tarda 20 ms: suma unos 25 ms. El registro del intento es asíncrono y tarda milisegundos. |
| QA-7 | Cumplido | La conexión con los proveedores de correo ya es segura. | Sin cambios en los tiempos: el permiso OAuth se pide una sola vez, al conectar la cuenta. |

**Próxima iteración:** [Iteración 6](Iteracion-6) — analítica y residencia de datos (UC-7, CONST-6, QA-2, QA-5, QA-4).