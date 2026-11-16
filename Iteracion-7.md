# Iteración 7 — Asistente virtual

## Paso 2: Drivers seleccionados

En esta iteración incorporamos el módulo avanzado elegido para la 2.ª entrega: un asistente virtual (chatbot) que funciona como primer nivel de soporte. Resuelve las consultas simples y deriva a la agencia de viajes solo los casos complejos, reutilizando la derivación que ya diseñamos en la Iteración 3:

- **UC-8:** asistente virtual, gestionar reprogramaciones, consultas de estado y problemas menores, y derivar a la agencia preferida solo los casos complejos.
- **UC-6:** resolución de problemas, derivar el problema del usuario a su agencia de viajes preferida.
- **QA-12 (M, M):** performance, el asistente responde cada mensaje en menos de 3 segundos.
- **QA-4 (H, H):** disponibilidad, una falla del asistente no puede afectar al resto del sistema.
- **QA-9 (M, M):** seguridad, el asistente solo puede ver y modificar los viajes del usuario que le escribe.

## Paso 3: Elementos a refinar

- **Nuevo Servicio de Asistente Virtual:** cómo entiende los mensajes y cómo resuelve cada tipo de consulta.
- **Aplicaciones web y móvil:** dónde aparece el chat.
- **Servicio de Integraciones:** cómo se piden las reprogramaciones a los proveedores y cómo se derivan los casos a la agencia.

## Paso 4: Tácticas y patrones

### Tácticas propuestas

**Táctica 1: Usar un intermediario** — *Interoperabilidad.* El asistente no habla directamente con los proveedores ni con las agencias: consulta los viajes en el Servicio de Viajes y pide reprogramaciones y derivaciones al Servicio de Integraciones, que ya tiene los adaptadores de cada tercero.

Ventajas:
* Se reutilizan los adaptadores de la Iteración 3: el asistente no conoce las APIs de los terceros.
* Si un proveedor cambia su API, el asistente no se modifica.

Desventajas:
* El asistente depende de que el Servicio de Viajes y el de Integraciones estén funcionando.
* Cada respuesta suma un salto de red más.

**Táctica 2: Configurar comportamiento** — *Modificabilidad.* Las palabras clave y frases que identifican cada tipo de consulta, y los textos de las respuestas en cada idioma, se guardan en una configuración externa y no en el código.

Ventajas:
* Se ajustan las respuestas o se agrega un idioma sin programar ni volver a desplegar (QA-11).
* El equipo puede mejorar la detección a partir de las conversaciones que el asistente no entendió.

Desventajas:
* Las reglas por palabras clave fallan con frases inesperadas.
* Una configuración mal cargada puede hacer que el asistente responda mal.

**Táctica 3: Degradación controlada** — *Disponibilidad.* Si un servicio que necesita el asistente no responde, el asistente avisa que esa función no está disponible y ofrece derivar el caso a la agencia. Si el asistente entero falla, la aplicación oculta el chat y muestra el botón para contactar a la agencia.

Ventajas:
* Una falla del asistente no afecta al panel ni al resto del sistema.
* El usuario siempre tiene una salida: la agencia.

Desventajas:
* Hay que programar una respuesta alternativa para cada tipo de consulta.
* Mientras dura la falla, llegan más casos a las agencias.

### Patrones propuestos

**Patrón 1: Pipe-and-filter.** Cada mensaje pasa por una cadena de filtros: detectar la intención, extraer los datos (número de reserva, fecha), ejecutar la acción y armar la respuesta.

Ventajas:
* Cada etapa es simple y se prueba por separado.
* Se puede reemplazar una etapa, por ejemplo el detector de intenciones, sin tocar las demás.

Desventajas:
* Todas las consultas pasan por la misma cadena, aunque necesiten pasos distintos: reprogramar pide la confirmación del usuario y consultar el estado no.
* Mantener el contexto de la conversación entre un mensaje y el siguiente no encaja bien en una cadena de filtros.

**Patrón 2: Plug-in.** Un núcleo maneja la conversación (contexto, detección de la intención y respuesta) y cada tipo de consulta es un plug-in que se registra en el núcleo.

Ventajas:
* Sumar un tipo de consulta nuevo es sumar un plug-in, sin modificar el núcleo ni los demás plug-ins.
* Cada plug-in se prueba por separado.
* Se puede empezar con pocos plug-ins e ir sumando.

Desventajas:
* El núcleo es crítico: si falla, no responde ningún plug-in.
* Hay que definir bien la interfaz entre el núcleo y los plug-ins.

**Patrón 3: Chatbot de un tercero.** Se contrata una plataforma de chatbot externa y se la conecta con un adaptador, como a los demás terceros de la Iteración 3.

Ventajas:
* Ya trae la comprensión de lenguaje natural.
* No hay que programar el motor de conversación.

Desventajas:
* Los mensajes de los usuarios, con datos de sus viajes, salen a un tercero: complica QA-9 y CONST-6.
* Tiene un costo por mensaje y dependemos de ese proveedor.
* La plataforma igual tiene que llamar a nuestros servicios para consultar y reprogramar.

### Justificación de la elección

Elegimos **Plug-in**. Cada tipo de consulta (estado, reprogramación, problemas menores, derivación) es un plug-in independiente, y sumar uno nuevo no modifica los existentes. Pipe-and-filter obliga a que todas las consultas sigan los mismos pasos y no maneja bien el contexto de la conversación. El chatbot de un tercero saca los datos de los viajes fuera del sistema y de la región del usuario.

Las tres tácticas se aplican directamente: los plug-ins usan el Servicio de Viajes y el Servicio de Integraciones como intermediarios, las reglas de detección y las respuestas están en configuración externa, y el asistente degrada de forma controlada cuando algo falla. Decisión registrada en [ADR-018](ADR-018-Patron-plug-in) y [ADR-019](ADR-019-Tactica-degradacion-controlada).

## Paso 5: Instanciación de componentes

| Componente | Qué hace |
|---|---|
| Ventana de chat | Parte de la aplicación web y móvil. Envía los mensajes del usuario al asistente a través del API Gateway. Si el asistente avisa que está consultando, la ventana pregunta cada 2 segundos si llegó la respuesta. |
| Servicio de Asistente Virtual | Nuevo microservicio. Corre en varias instancias en cada región y pasa por el Validador de Intercepción como los demás servicios. |
| Núcleo de conversación | Guarda el contexto de cada conversación, detecta la intención del mensaje y se lo pasa al plug-in que corresponde. Parte del Servicio de Asistente Virtual. |
| Reglas de intenciones | Configuración externa con las palabras clave de cada intención y los textos de respuesta en cada idioma. |
| Plug-in de consulta de estado | Responde el estado de un viaje o de una reserva consultando al Servicio de Viajes. |
| Plug-in de reprogramación | Pide al proveedor, a través del Servicio de Integraciones, las opciones para reprogramar, se las muestra al usuario y solo aplica el cambio si el usuario lo confirma. |
| Plug-in de problemas menores | Responde las consultas frecuentes (equipaje, check-in, cómo compartir un itinerario) con respuestas configuradas. |
| Plug-in de derivación | Envía el problema y el resumen de la conversación a la agencia preferida a través del adaptador de agencias. Se usa cuando el asistente no entiende la consulta después de 2 intentos, cuando la reprogramación no está entre las opciones del proveedor o cuando el usuario pide hablar con una persona. |
| Historial de conversaciones | Base de datos del asistente. Guarda las conversaciones en la región de origen del usuario. |

Los plug-ins llaman a los demás servicios con el JWT del usuario, así que solo ven sus propios viajes. El resto de los componentes de las iteraciones anteriores no cambia.

## Paso 6: Diagrama de la arquitectura

<img width="3200" height="2040" alt="iteracion7imagen" src="https://github.com/user-attachments/assets/74078fd7-f350-4c72-96e0-40aed04d6828" />

### Leyenda

- **Rectángulo violeta:** componente del sistema.
- **Cilindro violeta:** base de datos.
- **Rectángulo gris:** sistema externo, que no desarrollamos nosotros.
- **Recuadro amarillo:** microservicio refinado; adentro están sus partes.
- **Rectángulo con borde rojo:** Validador de Intercepción.
- **Hoja con esquina doblada:** configuración externa.
- **Flecha continua:** solicitud síncrona por HTTP/REST.
- **Flecha con dos puntas:** comunicación en ambos sentidos.
- **"×N":** el componente corre en varias instancias, o hay un adaptador por cada tercero.

### Tabla de responsabilidades

| Elemento | Responsabilidad | Drivers |
|---|---|---|
| Ventana de chat | Permitir que el usuario converse con el asistente desde la web y el móvil. | UC-8 |
| Núcleo de conversación | Mantener el contexto, detectar la intención y elegir el plug-in. | UC-8, QA-12 |
| Reglas de intenciones | Definir cómo se detecta cada intención y qué se responde en cada idioma. | UC-8, QA-11 |
| Plug-in de consulta de estado | Responder el estado de los viajes del usuario. | UC-8, QA-9 |
| Plug-in de reprogramación | Reprogramar una reserva con la confirmación del usuario. | UC-8, QA-9 |
| Plug-in de problemas menores | Resolver las consultas frecuentes. | UC-8 |
| Plug-in de derivación | Derivar los casos complejos a la agencia preferida. | UC-8, UC-6 |
| Historial de conversaciones | Guardar las conversaciones en la región del usuario. | UC-8, CONST-6 |

## Paso 7: Trade-offs y drivers cumplidos

### Trade-offs

- Ganamos un primer nivel de soporte automático a cambio de un microservicio más que operar.
- Detectar intenciones con reglas es simple y rápido, pero no entiende frases inesperadas: esas consultas se derivan a la agencia después de 2 intentos. Más adelante el detector se puede reemplazar por un modelo de lenguaje sin modificar los plug-ins.
- Una reprogramación depende del tiempo de respuesta del proveedor. Si tarda más de 3 segundos, el asistente responde "estoy consultando con la aerolínea" y envía las opciones cuando llegan.

### Estado de los drivers

| Driver | Estado | Comentario | Verificación contra la medida |
|---|---|---|---|
| UC-8 | Cumplido | El asistente resuelve consultas de estado, reprogramaciones y problemas menores, y deriva los casos complejos. | No tiene medida. |
| UC-6 | Cumplido | El plug-in de derivación reutiliza el adaptador de agencias de la Iteración 3. | No tiene medida. La derivación incluye el resumen de la conversación. |
| QA-12 | Cumplido | Las consultas simples se resuelven sin salir del sistema. | Medida: menos de 3 s. Detectar la intención con reglas tarda unos 10 ms. Consultar el estado: 150 a 300 ms (Iteración 4). Problemas menores: unos 50 ms. Reprogramación: depende del proveedor; si supera los 3 s, el asistente responde que está consultando. |
| QA-4 | Cumplido | El asistente es un microservicio separado y degrada de forma controlada. | Si el asistente cae, el resto del sistema sigue funcionando y la aplicación muestra el contacto con la agencia. El asistente tiene las mismas réplicas y el mismo monitor que los demás servicios. |
| QA-9 | Cumplido | Los plug-ins usan el JWT del usuario y pasan por el Validador de Intercepción. | El asistente no tiene acceso propio a los datos: solo ve lo que el JWT del usuario permite. Se comprueba en el prototipo pidiendo el viaje de otro usuario por el chat. |
