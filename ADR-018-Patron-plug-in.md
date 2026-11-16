# ADR-018: Usar Plug-in para el asistente virtual

* **Estado:** Aceptado
* **Fecha:** 2026-11-15
* **Decisores:** Geronimo, Gonzalo, Facundo, Juan Pedro
* **Iteración:** 7 · **Drivers:** UC-8, UC-6, QA-12, QA-4, QA-9

## Contexto y problema

Para la 2.ª entrega elegimos la Opción B: un asistente virtual (chatbot) que funcione como primer nivel de soporte. Tiene que resolver consultas de estado, reprogramaciones y problemas menores, y derivar a la agencia preferida del usuario solo los casos complejos. Cada tipo de consulta necesita pasos distintos: consultar el estado es una lectura, pero reprogramar pide opciones al proveedor y la confirmación del usuario.

¿Cómo organizamos el asistente para resolver distintos tipos de consulta y poder sumar otros más adelante?

## Factores de decisión

* **UC-8 (Asistente virtual):** resolver consultas de estado, reprogramaciones y problemas menores.
* **UC-6 (Resolución de problemas):** derivar los casos complejos a la agencia preferida.
* **QA-12 (Performance):** responder cada mensaje en menos de 3 segundos.
* **QA-9 (Seguridad):** los datos de los viajes no pueden salir del sistema ni verse por otro usuario.

## Opciones consideradas

1. Pipe-and-filter.
2. Plug-in.
3. Chatbot de un tercero.

## Decisión

Opción elegida: **Plug-in**, porque un núcleo maneja la conversación y cada tipo de consulta es un plug-in independiente. Sumar un tipo de consulta nuevo no modifica el núcleo ni los demás plug-ins.

Se complementa con tres tácticas de diseño:
1. **Usar un intermediario:** los plug-ins usan el Servicio de Viajes y el Servicio de Integraciones, que ya tienen los adaptadores de cada tercero.
2. **Configurar comportamiento:** las reglas para detectar cada intención y los textos de respuesta están en configuración externa, por idioma.
3. **Degradación controlada:** si algo falla, el asistente ofrece derivar a la agencia ([ADR-019](ADR-019-Tactica-degradacion-controlada)).

## Consecuencias

* **Bueno:** Cada plug-in se programa y prueba por separado; detectar la intención con reglas toma ~10 ms y responder consultas de estado o problemas menores tarda entre 50 y 300 ms (< 3 s de QA-12).
* **Bueno:** Los datos de los viajes no salen del sistema (QA-9).
* **Malo:** El núcleo es crítico: si falla, no responde ningún plug-in.
* **Malo:** Detectar intenciones con reglas no entiende frases inesperadas (deriva a la agencia tras 2 intentos fallidos) y, si una reprogramación ante un proveedor supera los 3 s, la ventana de chat debe consultar cada 2 s.

## Pros y contras de las opciones

### Pipe-and-filter
* Bueno, porque cada etapa es simple y se puede reemplazar.
* Malo, porque todas las consultas siguen los mismos pasos aunque necesiten pasos distintos.
* Malo, porque no maneja bien el contexto de la conversación.

### Plug-in
* Bueno, porque sumar un tipo de consulta es sumar un plug-in.
* Bueno, porque cada plug-in se prueba por separado.
* Malo, porque hay que definir bien la interfaz entre el núcleo y los plug-ins.

### Chatbot de un tercero
* Bueno, porque ya trae la comprensión de lenguaje natural.
* Malo, porque los mensajes con datos de los viajes salen a un tercero y fuera de la región del usuario.
* Malo, porque tiene un costo por mensaje y dependemos de ese proveedor.

## Más información

* Documentado en: [Iteración 7](Iteracion-7).
* Relacionado con: [ADR-003](ADR-003-Patron-adapter), [ADR-005](ADR-005-Patron-validador-de-intercepcion), [ADR-019](ADR-019-Tactica-degradacion-controlada).
