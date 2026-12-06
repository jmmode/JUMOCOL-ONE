---
document_id: JC-ONE-TEC-INS-TIVIPLAY-20261206-001
version: "0.2"
date: "2026-12-06"
status: "APROBADO — DIRECCIÓN GENERAL"
system: JC-ONE
area: TEC
owner: "DG — Julián Montealegre"
repository: jmmode/JUMOCOL-ONE
context_id: ONE-CTX-20261128-001
campaign_name: "TiviPlay Latino | Aviso de servicio: ajustes en servidores y preparación de nueva versión | 2026-12-06"
brand: "TiviPlay Latino"
internal_workflow: "TiviPlay Marketing"
---

# TiviPlay Latino — Protocolo de comunicación y atención ante intermitencias

## 01. Propósito y alcance

Establecer una respuesta coordinada de ingeniería, servicio al cliente y agentes de IA ante las intermitencias reportadas mientras los servidores y la nueva versión de la aplicación están en configuración.

Este documento define el aviso general, las respuestas por nivel, el registro de casos, las responsabilidades y los límites de actuación. Se refiere a la comunicación de servicio del 6 de diciembre de 2026; no crea una campaña promocional ni confirma una fecha de lanzamiento.

## 02. Arquitectura y contexto

### Estado conocido

- Dirección General reporta que la aplicación y los servidores están en configuración para una nueva versión.
- Se reportan intermitencias en la señal durante los ajustes.
- El equipo de atención tiene líneas ocupadas.
- La causa técnica, el alcance exacto de clientes afectados, la duración y la normalización completa no están verificados en este documento.

La descripción anterior es un estado reportado por Dirección General, no un diagnóstico independiente de ingeniería.

### Nombres de referencia

- **Marca externa:** TiviPlay Latino.
- **Unidad interna:** TiviPlay Marketing.
- **Campaña de esta actividad:** TiviPlay Latino | Aviso de servicio: ajustes en servidores y preparación de nueva versión | 2026-12-06.

El nombre identifica una comunicación de servicio. La referencia a una nueva versión describe una preparación en curso, no una publicación ya completada.

## 03. Principios de atención

1. Empezar con una disculpa clara y un tono cercano.
2. Explicar solo lo confirmado: hay ajustes en curso y pueden presentarse intermitencias.
3. Decir desde el primer aviso que las líneas están ocupadas y que los casos se atenderán tan pronto haya disponibilidad.
4. Registrar cada caso y su siguiente acción en el sistema autorizado.
5. Reconocer y reponer el tiempo de servicio afectado conforme al registro del caso.
6. Escalar las solicitudes de devolución; ningún agente confirma o ejecuta una devolución sin autorización de Dirección General.
7. No anunciar causa raíz, hora de normalización, disponibilidad total ni fecha de lanzamiento sin validación de Dirección Tecnológica.

## 04. Fuentes y registro operativo

Usar las fuentes aprobadas de atención y operación de TiviPlay. No crear una lista paralela con credenciales ni trasladar datos personales innecesarios a GitHub.

Cada interacción debe registrar, en el sistema autorizado:

`cliente o identificador interno + fecha/hora + canal + nivel + síntoma reportado + acción/respuesta + resultado + tiempo afectado cuando se conozca + responsable + próxima acción + evidencia`

La lista de solicitudes de devolución se comparte únicamente con Dirección General y el personal autorizado, por un canal aprobado y con los datos mínimos necesarios.

## 05. Protocolo de continuidad y escalamiento

### Nivel 1 — Aviso general

Enviar el aviso aprobado a los clientes incluidos en el alcance definido por Dirección General. Si un cliente responde con una falla, registrar el caso y clasificarlo según los niveles 2 o 3.

### Nivel 2 — Falla persistente o reclamo reiterado

Responder individualmente, reconocer la molestia, registrar la afectación y confirmar que el tiempo de servicio afectado será repuesto. Si no se puede establecer la duración con evidencia, no estimarla: dejar el caso pendiente de validación y escalarlo.

### Nivel 3 — Solicitud de devolución

Registrar la solicitud, priorizar su revisión y notificar a Dirección General. El agente confirma que el caso será revisado, pero no promete aprobación ni procesa reembolsos.

### Cierre del caso

Cerrar un caso solo cuando exista resultado registrado: servicio restablecido o diagnóstico transferido, compensación temporal definida y comunicada cuando aplique, o decisión de devolución comunicada por el responsable autorizado. Si queda una acción pendiente, conservar responsable y fecha/condición de seguimiento.

## 06. Nomenclatura y mensajes

### Nombre de campaña

**TiviPlay Latino | Aviso de servicio: ajustes en servidores y preparación de nueva versión | 2026-12-06**

Para el registro interno puede usarse el identificador del documento `JC-ONE-TEC-INS-TIVIPLAY-20261206-001`. La nomenclatura institucional identifica este documento; no establece por sí sola un estándar permanente para todas las campañas.

### Nivel 1 — Mensaje masivo

> **¡Muy buenos días!**
>
> Desde el equipo de **TiviPlay Latino**, queremos ofrecerte disculpas por las molestias que las intermitencias en la señal puedan estar ocasionándote.
>
> Estamos realizando ajustes en nuestros servidores y preparando una nueva versión de la aplicación para mejorar la estabilidad del servicio. **Durante las próximas 24 horas te compartiremos las instrucciones para realizar la actualización.**
>
> Mientras avanzamos con estos trabajos, es posible que algunos usuarios sigan experimentando intermitencias. Nuestras líneas están ocupadas atendiendo los casos; puedes dejarnos tu mensaje por este medio y te responderemos tan pronto tengamos disponibilidad.
>
> Gracias por tu paciencia y comprensión. **Estamos aquí para ayudarte.**

### Nivel 2 — Falla persistente o reclamo reiterado

> Lamentamos que la intermitencia continúe y entendemos la molestia que esto te causa.
>
> Queremos darte tranquilidad: el tiempo en que no hayas podido disfrutar del servicio quedará registrado para su reconocimiento y reposición. **Durante las próximas 24 horas nos comunicaremos contigo para compartirte las instrucciones de actualización de la aplicación.**
>
> Dejaremos tu caso en seguimiento. Si puedes, cuéntanos desde cuándo presentas la falla para registrar el tiempo afectado con mayor precisión.

### Nivel 3 — Solicitud de devolución

> Lamentamos la experiencia que has tenido y entendemos tu solicitud.
>
> Dejaremos tu caso registrado y lo remitiremos para revisión prioritaria. Nuestras líneas están ocupadas en este momento; durante la tarde de hoy nos comunicaremos contigo para informarte los siguientes pasos y el resultado de la revisión.
>
> La solicitud será revisada por el equipo responsable. **Por ahora no podemos confirmar una devolución**, pero sí daremos seguimiento a tu caso y registraremos el tiempo de servicio afectado para su reconocimiento y reposición, según corresponda.

## 07. Validación y límites

### Validaciones antes del envío

- Confirmar que Dirección General aprobó el texto, el canal y el universo de destinatarios.
- Evitar duplicar envíos y registrar fecha, hora, canal y resultado del envío.
- Confirmar que el mensaje no prometa una fecha de lanzamiento, normalización inmediata ni devolución aprobada.
- Verificar que las respuestas individuales correspondan al caso y al nivel asignado.

### Evidencia para declarar normalización

Ingeniería debe validar el funcionamiento de los componentes y rutas incluidos en el cambio, y entregar evidencia observable de las pruebas acordadas con Dirección Tecnológica. Hasta entonces, agentes y asesores deben describir el servicio como “en revisión” o “en proceso de estabilización”, según el estado confirmado por ingeniería.

Este protocolo no autoriza cambios de infraestructura, DNS, aplicación, bases de datos, cuentas de clientes ni configuraciones de producción. Esos cambios siguen sujetos a la autorización técnica y operativa vigente.

## 08. Contrato de integración: ingeniería, atención y agentes

### Ingeniería / Dirección Tecnológica

- Confirmar alcance, componentes afectados, estado del cambio, mitigación disponible y criterio de recuperación.
- Mantener un resumen de estado para atención: estado confirmado, quién puede estar afectado, pasos permitidos al cliente, próxima actualización y evidencia de validación.
- No atribuir causa raíz hasta verificarla.
- Preservar configuración y capacidad de reversión conforme al procedimiento técnico aprobado.
- Comunicar cambios relevantes de estado a Dirección General y al responsable de atención.

### Servicio al cliente

- Usar los textos aprobados y clasificar cada respuesta por nivel.
- Registrar fallas, respuesta dada, tiempo afectado conocido y próxima acción.
- Si el caso requiere diagnóstico funcional, continuar con el procedimiento vigente de soporte TiviPlay una vez recogida la información inicial.
- Enviar a Dirección General el listado de nivel 3 con estado y fecha de escalamiento.

### Agentes de IA

- Identificar si el cliente informa una falla persistente o solicita devolución.
- Responder con el texto del nivel correspondiente; hacer preguntas de diagnóstico solo si son necesarias para el siguiente paso autorizado.
- No inventar el estado técnico, no asegurar que una configuración terminó y no prometer créditos, extensiones con duración no validada ni reembolsos aprobados.
- No modificar cuentas, paneles, servidores, datos de pago ni fechas del servicio.
- Transferir a una persona cuando no pueda confirmar identidad, afectación, tiempo de interrupción o alcance de la solicitud.
- Marcar la interacción como pendiente cuando requiera decisión o evidencia humana; no cerrar el caso por haber enviado una respuesta.

### Dirección General

- Aprobar destinatarios y texto del aviso masivo.
- Resolver excepciones de compensación y solicitudes de devolución.
- Recibir y priorizar el reporte de solicitudes de nivel 3.

## 09. Control de cambios

- **Versión 0.1 — 2026-12-06:** borrador preparado para revisión de Dirección General.
- **Versión 0.2 — 2026-12-06:** mensajes por nivel ajustados al plazo de próximas 24 horas cuando aplica; aprobación de Dirección General y registro en el repositorio. La ejecución queda sujeta a la validación previa del canal y el universo destinatario.
