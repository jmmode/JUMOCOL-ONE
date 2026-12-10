---
document_id: JC-ONE-TEC-ESP-TIVIPLAY-20261210-001
version: "0.4"
date: "2026-12-10"
status: "APROBADO · DIRECCIÓN GENERAL"
approval_date: "2026-12-10"
system: JC-ONE
area: TEC
scope: "TiviPlay Latino · gestión de pagos, cartera y créditos"
repository: jmmode/JUMOCOL-ONE
context_id: ONE-CTX-20261128-001
execution_mode: read_only
---

# TiviPlay Latino | Contrato de integración de pagos, cartera y servicio

**Propósito.** Darle a un agente un punto de entrada para recuperar las reglas existentes y contrastarlas con Google Sheets, la intranet y n8n antes de automatizar. Esta especificación no reemplaza S0 ni RF-CICLO-001, no constituye autorización general de escrituras y no certifica un despliegue. Las secciones 7 y 8 registran las excepciones operativas delimitadas aprobadas por Dirección el 10/12. Corte de revisión: noche del 9 de diciembre de 2026, hora de Bogotá.

**Cómo leer la evidencia:** **Norma** = decisión respaldada por S0, RF-CICLO-001 o D-SRV-001; **observado** = pestaña, encabezado o fórmula revisados en el libro vivo; **piloto reportado** = evidencia recuperada del historial de trabajo, no ejecución de esta revisión; **propuesta** = control para validar, no comportamiento vigente.

## 1. Lectura obligatoria y precedencia

| Orden | Fuente existente | Para qué usarla |
|---|---|---|
| 1 | [S0 v0.3](../../03_AREAS/01_OPERACION/TIVIPLAY/01_CONTEXTO/TIVIPLAY_CONTRATO_OPERATIVO_S0_V0_2_2026-09-28.md) | Contrato de Ventas → Base → Cartera → Gestión → Pago → Servicio → Cierre. El nombre conserva V0_2; el encabezado y §7.1 son la referencia v0.3. |
| 2 | [RF-CICLO-001](../../02_RUNTIME/tiviplay/REGLA_FINANCIERA_FECHA_CICLO_PAGO_ANTICIPADO_V1_2026-11-21.md) | Regla contractual de fechas e idempotencia financiera. |
| 3 | [Contrato técnico del ciclo, MVP noviembre](CONTRATO_TECNICO_CICLO_CLIENTE_NOV2026_MVP_V1_1.md) | Fórmulas y gates observados en pilotos. No copiar montos, filas, excepciones o referencias fijas de sus ejemplos. |
| 4 | [Mapa n8n e intranet](../../02_RUNTIME/tiviplay/MAPA_OPERATIVO_N8N_E_INTRANET_DICIEMBRE_2026.md) y [contrato del motor financiero](../../02_RUNTIME/tiviplay/MOTOR_FINANCIERO_N8N_CONTRATO_HARRY_PILOTO_MARCO_2026-11-21.md) | Separación de Pagos y Servicio; decisión D-SRV-001; pruebas anteriores y referencias de integración. Para el estado técnico, usar evidencia del workflow más reciente, no la etiqueta histórica del documento. |
| 5 | [Motor de cierre mensual](../../05_AUTOMATION/tiviplay-monthly-close-v1/README.md) | Reutilizar captura, clasificación candidata, repetibilidad, control de cambios y preview. No es un publicador de Sheets. |

Si una fórmula legada y una norma aprobada divergen, registrar la brecha, no clonar la fórmula ni corregirla sin autorización. Para confirmar un hecho operativo, consultar su fuente primaria; no inferir que una intención documentada está desplegada.

## 2. Flujo de punta a punta

```mermaid
flowchart LR
  A["VENTAS: alta o reconexión según clasificación"] --> B["BASE GENERAL: cuenta y ciclo"]
  B --> C["PAGOS MES: cartera y gestión"]
  C --> D["Comprobante recibido"]
  D --> E["ZELLE / PAYPAL / TRANSF: cotejo y CONFIRMADO JM"]
  E --> F["G1: conciliar movimiento y período"]
  F --> B
  F --> C
  F --> G["G2: evaluar necesidad y cobertura"]
  B -->|"Cobertura ya pagada: caso B"| G
  G --> H["Panel autorizado + CONTROL del mismo panel"]
  H -->|"Vencimiento técnico verificado"| B
  F --> I["Intranet: pago y estado de aplicación"]
  H --> I
  B --> J["Cierre: snapshot + candidato del mes siguiente"]
  J -->|"Publicación autorizada y verificada por separado"| C
```

| Etapa | Entrada y comprobación | Salida/evidencia | Responsable funcional |
|---|---|---|---|
| S0-A · Alta comercial | Venta válida, datos completos, `TC=1`, ingreso confirmado e identidad única; no duplicar la cuenta. | Alta/actualización trazable en Base. Los adicionales no se cuentan automáticamente como contratos principales. | Comercial / Back Office |
| S0-B · Cartera mensual | Base + período gobernado + próximo pago contractual. Clasificar vigentes, vencidos gestionables, casos especiales e históricos antes de generar el candidato. | `PAGOS MES` para trabajo del asesor. Las excepciones y auditorías se reportan aparte. | Finanzas / Plataforma |
| S0-C/D · Gestión y recaudo | Recibir comprobante y vincularlo a cuenta, canal, importe, moneda, fecha y ciclo. La gestión empieza al recibirlo; confirmar dinero requiere verificar el ingreso. Solo Dirección/Finanzas autorizada marca `CONFIRMADO JM`. | Recibido/pendiente o confirmado, con evidencia, actor y fecha. Un comprobante no es confirmación. | Asesor registra; Dirección confirma |
| G1 · Aplicación financiera | Evento confirmado + identidad y período inequívocos + plan/tarifa/moneda verificados + revisión de aplicación previa. | Propuesta sin escribir o sincronización autorizada en Base y Pagos del mes, con relectura de ambas. No toca el vencimiento técnico. | Finanzas / n8n |
| S0-E / G2 · Crédito técnico | Tiene que existir necesidad técnica, identidad inequívoca y habilitación financiera A/B o excepción aprobada. Verificar período y recarga previa. | Panel confirma ejecución; CONTROL registra recarga, crédito y fecha; Base refleja el vencimiento comprobado. | Servicio / Back Office |
| S0-F · Cierre | Conciliar Base, movimiento financiero, CONTROL y panel; respaldar corte, comparar diferencias, verificar repetibilidad. | Histórico preservado, pendientes con responsable y candidato para el nuevo mes. Publicación separada. | Gobierno / Finanzas / Plataforma |

## 3. Mapa del libro y de sus fórmulas

**Libro de trabajo:** `GESTION_DIA_PAGOS_2026_TIVIPLAY`. Resolución del ID y acceso por configuración interna (no publicar enlaces privados, claves, datos de clientes ni referencias a transacciones). Usar encabezados de cada pestaña y período; resolver el localizador de fila en cada lectura.

### 3.1 Maestro, cartera e identidad

| Pestaña | Campos y posición observados | Uso |
|---|---|---|
| `BASE GENERAL` | A `TC`; E `ESTADO`; G/H plan/pantallas; M/N ID/usuario; P panel; Q vencimiento técnico; R último pago; S próximo pago; T días al próximo pago. | Maestro de cuenta, contrato y cobertura comercial. El identificador del panel debe ser consistente con el usuario. |
| `PAGOS NOVIEMBRE 2026` | M usuario; O panel; P vencimiento técnico; Q/R último/próximo pago; S días; W confirmación; X origen Base; Y:AG auxiliares financieros (clave, coincidencias, fuente/fila, fecha, moneda, valor, tarifa, confirmación). | Vista operativa mensual y estado del enlace financiero. Una fila vieja o un estado visible no sustituyen el comprobante confirmado ni la lectura de Base. |
| Catálogo vigente | `CATALOGO_TARIFAS_VIGENTE`: C meses base, D pantallas, E moneda, F valor, G estado, I vigencia, J/K beneficio y duración total. También existen catálogo de planes, adicionales y equivalencias. | Validar contra tarifa/plan vigentes para las condiciones del caso. No inferir por importe si varias tarifas coinciden. |

**Identidad:** las fórmulas de noviembre construyen `CLIENTE_KEY` (normalización de espacios y mayúsculas) y cruzan **clave comercial + TC** para obtener `FILA_BASE` solo si hay una coincidencia. G0 resuelve la cuenta técnica por **panel canónico + usuario**; exigir corroboración de ID cuando esté disponible. Nombre, fila de Sheets, pagador o coincidencia difusa no son identidad técnica. Si hay duplicado, más de un beneficiario, panel contradictorio o equivalencia no aprobada, pasar a revisión; no escoger la primera fila. Las fechas históricas de desactivados se conservan para consulta, no constituyen pagos o recargas reales ni crean tareas vigentes por sí mismas.

### 3.2 Fuentes financieras: confirmar antes de aplicar

| Método | Entradas observadas | Confirmación | Auxiliares de noviembre y encabezados presentes en diciembre |
|---|---|---|---|
| `ZELLE (NOV)` / `ZELLE (DIC)` | C importe; D fecha; USD en fórmula de noviembre. | H | I:P identidad/enlace; Q:T moneda, valor y tarifa; U:Z fechas y resultado; AA:AD gate de cambio. |
| `PAYPAL (NOV)` / `PAYPAL (DIC)` | E comisión; F importe recibido; G fecha de recibido (validar que sea una fecha real); H enlace de confirmación (solo en origen autorizado); no sustituir por fecha de creación de factura. | M | N:U identidad/enlace; V:Y moneda, valor y tarifa; Z:AE fechas y resultado; AF:AI gate de cambio. |
| `TRANSF (NOV)` / `TRANSF (DIC)` | C COP, D USD, E CAD, F medio, G fecha. La fórmula de noviembre prioriza USD, CAD, COP si hay más de un importe. No aplicar esa prioridad a una entrada ambigua sin determinar la moneda original. | K | L:S identidad/enlace; T:W moneda, valor y tarifa; X:AC fechas y resultado; AD:AG gate de cambio. |

**Contrato del movimiento:** preservar método, evidencia, fecha real, importe y moneda de origen; PayPal se concilia por el importe neto recibido sin restar dos veces la comisión. No sumar monedas ni inferir tasa de cambio. Venta, renovación, reconexión, adicional y ajustes tienen tratamientos separados; pagos compartidos requieren asignación verificable. Las fórmulas de tarifa muestreadas buscan por pantallas e importe en USD; en transferencias COP/CAD, la muestra no automatiza la validación de tarifa. Registrar esas entradas sin descartarlas y escalar su aplicación si no existe regla probada. Si importe, pantallas, cambio de plan o bonificación no cuadran, pedir decisión comercial, no mutar el plan automáticamente.

### 3.3 Inventario de fórmulas muestreadas y su clasificación

| Muestra inspeccionada | Qué hace | Tratamiento |
|---|---|---|
| `BASE GENERAL!Q2:T8` | Q2 conserva vencimiento previo u obtiene la fecha técnica posterior según confirmación/evidencia de auxiliares; R2/S2 incluyen rama directa a Zelle de noviembre y fechas de auxiliares; T2 calcula `S2-TODAY()`. | Conservar fórmulas. Referencias fijas y selección por fila son legadas, no reglas generalizables. |
| `PAGOS NOVIEMBRE 2026!P2:AI8` | En la fila modelo 3, Q/R importan fechas de Base al validar enlace PayPal, S calcula `R3-TODAY()`; W y Y:AG vinculan confirmación y fuente. | El ejemplo contiene referencia fija a un movimiento de noviembre y valores de respaldo específicos. No usar como plantilla de todos los casos. |
| `ZELLE (NOV)!I2:AD2`, `PAYPAL (NOV)!N2:AI2`, `TRANSF (NOV)!L2:AG2` | Normalización y unicidad; clasificación de tarifa/plan; propuestas de fechas; estado y gate de cambio. V2/AA2/Y2 respectivamente calculan `EDATE(fecha real del pago, meses)`. | **Conflicto** con RF-CICLO-001 para pagos anticipados: el agente debe usar el ancla contractual probada, no la fecha de ingreso. No migrar la fórmula literal. |
| `ZELLE (DIC)!H2:AA8`, `PAYPAL (DIC)!M2:AF8`, `TRANSF (DIC)!K2:AD8` | Hay encabezados auxiliares, pero no se encontraron fórmulas en los rangos muestreados. | No inferir que toda la pestaña esté vacía o que el motor de diciembre esté activo. Validar filas con movimientos y configuración antes de usarla como destino. |
| `CONTROL (DIC) P1/P2/P3!L2` | `=L1-K2`: saldo auxiliar restando el crédito registrado. | Saldo de control no prueba que el proveedor ejecutó la recarga; corroborar el panel. |

**Umbral de cartera:** en la muestra de noviembre las propuestas financieras clasifican el diferencial `T` como al día si ≥30, por vencer 1–29 y vencido ≤0. Hay un antecedente documental de corte de 5 días para otra vista/regla. No unificar criterios ni editar fórmulas; validar la vista exacta y su clasificación antes de exposición en intranet.

### 3.4 Controles de panel, ejecución y verificación

| Panel | Noviembre | Diciembre observado | Lectura común |
|---|---|---|---|
| P1 | `CONTROL (NOV) P1`: K crédito | `CONTROL (DIC) P1`: K crédito | D ID, E usuario; H fecha resultante, I fecha anterior/fecha en que correspondía el crédito, según regla de control. |
| P2 | `CONTROL (NOV) P2`: K crédito | `CONTROL (DIC) P2`: K crédito | Resolver panel por la pestaña configurada y corroborar identidad. |
| P3 | `CONTROL (NOV) P3`: L crédito; J/K repiten encabezado `ORIGEN`. El significado de H/I fue confirmado expresamente en el cruce P3. | `CONTROL (DIC) P3`: K crédito. Validar H/I contra una recarga realizada antes de habilitar escrituras de diciembre. | No mover crédito de L a K por suposición, ni igualar fecha de operación, fecha anterior y vencimiento resultante. |

El panel es evidencia del estado técnico real, CONTROL del acto operativo y Base del consolidado; en discrepancia, reconciliar las tres evidencias y no sobrescribir a ciegas. Tras una pérdida de estado del proveedor, restaurar el vencimiento probado es un proceso de incidente separado de nueva facturación, compensación o demo temporal.

## 4. Reglas que el agente debe respetar

1. **RF-CICLO-001:** `F.ULTIMO PAGO = fecha real del ingreso confirmado`; `F. PRÓXIMO PAGO = sumar meses calendario autorizados al ancla contractual del ciclo anterior`. No adelantar el ancla por pago anticipado. Meses efectivos = plan + beneficio autorizado y explícito. Ejemplo ficticio: si vence el 20/12 y paga el 15/12 por un mes, último pago 15/12 y próximo pago 20/01. No alterar el vencimiento técnico. Aplicar la convención de día contractual original de RF-CICLO-001 v1.1; si falta el día original o ancla confiable, o hay pago tardío, múltiples períodos o reconexión, no improvisar.
2. **S0 §7.1, caso A:** `CONFIRMADO JM` + enlace inequívoco y necesidad técnica permiten evaluar crédito nuevo. **Caso B / D-SRV-001:** para `TC=1`, identidad única, cobertura coherente con el plan/beneficios y próximo pago posterior a la fecha de crédito, se puede habilitar la recarga técnica de un período ya pagado sin exigir otro pago del mes. Si la evidencia se contradice, revisión. Bonificación o extensión excepcional requiere su soporte autorizado.
3. **Tres estados separados:** ingreso confirmado, aplicación financiera en ambos destinos y renovación técnica comprobada. Clasificación del cobro y vigencia técnica no son equivalentes. Una fecha adelantada por sí sola no prueba que se aplicó un evento; comparar bitácora y ambos destinos.
4. **Control de duplicados:** usar referencia estable de origen + cuenta beneficiaria + período, no número de fila. Para servicio, distinguir el período de recarga y comprobar CONTROL/panel. Registrar reserva, resultado por destino y relectura. Si ya existe evidencia completa, `ALREADY_APPLIED`; si solo un destino refleja el evento y el otro puede actualizarse sin riesgo, `PARTIAL_SYNC`; sin unicidad/evidencia, revisión. Antes de escribir en paralelo, probar exclusión efectiva de dos ejecuciones simultáneas y recuperación de falla entre destinos; los reintentos secuenciales no la demuestran.
5. **Intranet:** mostrar confirmación y estado de aplicación, próximo pago, vencimiento técnico verificado, elegibilidad, motivo, responsable y siguiente tarea. El asesor no debe reconstruir la autorización revisando tablas manualmente. Mostrar históricos como históricos; excluir contraseñas, anexos de pago y datos innecesarios de las salidas y logs. No exponer una fecha legada como si fuera verificada.

## 5. Punto de continuidad para n8n

| Componente | Última evidencia recuperada | Acción segura del agente |
|---|---|---|
| G0, identidad y fuentes | Workflow reportado guardado sin publicar; pruebas 51/52 repetibles y 53 lee tres cuentas desde subflujo. | Revisar el workflow existente y su configuración actual, no recrearlo ni buscar identidad por nombre. Verificar mapeos de período antes de consumir. |
| G1, motor financiero | Conexión a G0 reportada en ejecución 61; una aplicación autorizada y releída en #64; segundo intento sin duplicado en #66. Conciliación de los tres medios reportada, cobertura de pruebas parcial. | Conservar la evidencia anterior; continuar en `DRY_RUN`, validar fórmulas contra RF-CICLO-001, reclasificar excepciones y comprobar concurrencia. Un caso no autoriza ejecución masiva. |
| G2, servicio e intranet | Reglas existentes y contrato de salida documentados. No se verificó ejecución productiva integral ni aceptación de la ficha con un asesor en esta revisión. | Devolver estado previsto y motivo por caso; no otorgar créditos, publicar webhooks ni modificar paneles. |
| Cierre mensual | Motor existente de solo lectura documenta un caso histórico de octubre y genera previsualización; no publica una hoja. | Reusar motor y comparar con el período real. No crear o publicar una planilla nueva sin control independiente y aprobación. |

**Bloqueo P0 del cambio de mes.** El 10/12 UTC, en el libro revisado se observaron Zelle, PayPal, Transferencias y P1–P3 de diciembre, pero no una pestaña titulada `PAGOS DICIEMBRE 2026`; todavía se observaron referencias de noviembre en Base. Antes de ejecutar, identificar si existe una cartera de diciembre en otro archivo o si falta publicarla. No reemplazarla con la de noviembre, ni asumir que los auxiliares de diciembre ya se propagan.

**Pruebas mínimas sin escrituras:** mapear el período y sus encabezados; pago nuevo por cada método; anticipado con ancla; plan con bono y tarifa de diferente duración; transferencia COP/CAD; homónimo con adicional; evento duplicado y ejecución simultánea; reintento después de que solo un destino cambió (en fixture o sandbox); recarga por cobertura previa y restauración de vencimiento documentado. Casos pendientes no pueden producir escrituras en Base, Pagos o panel. Entregar conteos, diferencias, evidencia depurada y la siguiente intervención mínima para aprobación.

**Salida del agente:** versión de cada fuente, período, esquema resuelto, excepciones clasificadas, resultado por destino, prueba de cero escrituras, y recomendación concreta. Si falta una fuente o una regla necesaria, declarar el bloqueo por dato. No trasladar credenciales o registros reales a GitHub. La aprobación de este documento autoriza únicamente su publicación; no autoriza cambios operativos.

## 6. Procedimiento manual de conciliación — noviembre 2026

**Revisión 0.2 · 2026-12-10 · Dirección General:** procedimiento aprobado para preparar la conciliación directamente en Google Sheets, independiente de n8n. Esta revisión documenta el flujo; la orden de intervención en Sheets se gestiona por separado. No cambia S0, RF-CICLO-001 ni las autorizaciones de publicación de n8n. El alcance de esta intervención es exclusivamente la cartera de noviembre; BASE GENERAL y las fuentes son referencias de solo lectura. No habilita escrituras en otros destinos.

### 6.1 Alcance y orden

Libro: `GESTION_DIA_PAGOS_2026_TIVIPLAY`. Procesar todas las filas con movimiento de cada fuente en microtareas secuenciales; terminar y verificar un método antes del siguiente.

| Orden | Origen | Fecha real | Importe/moneda | Confirmación |
|---|---|---|---|---|
| 1 | ZELLE (NOV) | D | C / USD | H |
| 2 | PAYPAL (NOV) | G | F neto recibido; validar moneda | M |
| 3 | TRANSF (NOV) | G | C COP, D USD o E CAD; validar moneda original | K |

Columnas históricamente observadas: confirmar encabezados, filas de cabecera, fórmulas, protecciones y localizadores en el libro vivo antes de utilizarlas. Destino único: `PAGOS NOVIEMBRE 2026`. No usar una fila histórica de ejemplo como localizador actual.

### 6.2 Algoritmo por movimiento

1. Leer la fila de origen y su confirmación actual. `CONFIRMADO JM` en la fuente autorizada es la confirmación operativa suficiente para iniciar la aplicación; no repetir la auditoría bancaria, exigir un nuevo comprobante general ni bloquear por campos auxiliares vacíos si los datos operativos necesarios existen y son coherentes. No marcar confirmaciones nuevas. La auditoría del ingreso efectivo corresponde al proceso financiero de cierre.
2. Resolver referencia estable de evento, beneficiario único, cuenta y período. Contrastar referencia de pago, correo, cliente, usuario, panel, TC e ID cuando existan; nombre del pagador o número de fila aislado no bastan. Verificar asignación si un pago cubre varias cuentas. Si falta referencia estable o equivalente persistente para distinguir el evento de otro, reportar el faltante; no inventarla.
3. Leer la fila mensual y BASE GENERAL como referencia; contrastar historial y movimientos del mismo beneficiario en los tres métodos. Validar fecha real, importe, moneda, plan y duración/beneficios autorizados. PayPal: neto recibido, sin descontar comisión dos veces. No convertir monedas, deducir meses por importe ambiguo ni asumir que fecha de recepción determina período contractual.
4. Determinar si el evento ya está aplicado en cada destino mediante evidencia de evento, cuenta y período. Si está acreditado en Base y falta en Pagos, conservar la fecha contractual ya acreditada y completar solo la parte mensual verificable. Si Pagos ya lo refleja correctamente, no reescribirlo, incluso si Base presenta un pendiente. No extender un ciclo desde una fecha ya ampliada por el mismo pago.
5. Calcular según RF-CICLO-001: último pago = fecha real de recepción; próximo pago = ancla contractual anterior + meses calendario autorizados. Ejemplo ficticio: ancla 20/11, ingreso 15/11, 1 mes → último 15/11 y próximo 20/12. No usar EDATE sobre la fecha de ingreso por defecto. Pago tardío, reconexión, múltiples ciclos, cambio de plan, fin de mes sin convención probada o ancla no demostrada: escalar el dato o decisión específica. Si un pago posterior ya está registrado, preservar el estado más reciente y no retroceder fechas.
6. Preparar diferencia celda por celda. En la cartera mensual se observaron Q (último pago), R (próximo pago), W (confirmación) y Y:AG (auxiliares); son candidatos a inspección, no una autorización para sobrescribirlos. Actualizar solo campos financieros de entrada editables, incluyendo confirmación/método/importe únicamente si existe encabezado y semántica inequívoca y procede el cambio. No escribir sobre fórmulas, celdas protegidas, referencias, campos técnicos o columnas sin significado probado. Si el valor depende de una fórmula o de Base, reportar la dependencia y no sustituir la fórmula por un valor; tampoco modificar el origen para forzar el resultado.
7. Antes de cualquier escritura autorizada: releer identidad, valores y fórmulas, guardar evidencia privada de antes/después y clave del evento, comprobar que no hay otro escritor concurrente (incluido n8n) y que los datos no cambiaron. Escribir solo la diferencia mínima en la fila inequívoca; si cambió la fuente o el destino, reevaluar. Si no se puede asegurar exclusión de escrituras concurrentes, detener la escritura afectada.
8. Releer el destino y verificar las fechas, campos esperados y fórmulas intactas; consultar Base en solo lectura para distinguir la paridad sin asumir sincronización automática. Repetir la evaluación del evento: el destino mensual debe resultar NO_OP. Si hay falla parcial o discrepancia, registrar exactamente qué quedó aplicado y qué falta; no reintentar sumando meses ni revertir a ciegas.

### 6.3 Clasificación y entrega por microtarea

| Estado operativo | Significado |
|---|---|
| YA_APLICADO_MENSUAL | Evento acreditado correctamente en Pagos; no escritura. No equivale por sí solo a ALREADY_APPLIED global. |
| ELEGIBLE_MENSUAL | Confirmado, inequívoco, diferencia mensual comprobada y campos editables; requiere autorización de la intervención. |
| ACTUALIZADO_MENSUAL | Diferencia escrita y releída correctamente; replay mensual NO_OP. |
| PARTIAL_SYNC | Un destino refleja el evento y otro no; registrar por destino. No actualizar Base en esta intervención. |
| PENDIENTE_CONFIRMACION | No consta CONFIRMADO JM; no aplicar. |
| REQUIERE_REVISION | Identidad, evento, fecha, moneda, asignación, duración, período, ancla, duplicidad o estado previo sin resolver; indicar el faltante concreto. |
| BLOQUEO_ESTRUCTURAL | Fórmula, protección, dependencia, concurrencia o esquema impide escribir sin exceder alcance. |

Reportar por método: filas de movimientos examinadas, confirmados, no confirmados, ya aplicados, actualizados y verificados, elegibles sin escribir, excepciones y duplicados (sin contar un mismo evento dos veces); distinguir movimientos de cuentas y reconciliar conteos con estados terminales. Incluir resumen de importes por moneda sin sumar monedas distintas, y evidencia de cambios por campo en registro privado autorizado. Las categorías de paridad/duplicidad pueden ser atributos adicionales; no sumarlas dos veces al total. No publicar datos de clientes, IDs de transacción, enlaces privados ni comprobantes en GitHub.

**Cierre de fase GitHub:** este procedimiento se incorpora al contrato existente sin sustituir la normativa anterior. No certifica lectura viva, conciliación, escrituras ni resultados de noviembre. Siguiente paso: lectura y verificación de ZELLE (NOV), PAYPAL (NOV), TRANSF (NOV), cartera mensual y referencias necesarias de Base; iniciar por Zelle conforme a la orden operativa de Dirección. No intervenir diciembre, paneles, controles técnicos, intranet ni n8n.

## 7. Reparación controlada de fórmulas Zelle — orden aprobada 2026-12-10

**Revisión 0.3 · Dirección General.** Complementa §6 mediante una excepción de escritura estrictamente delimitada. Diagnóstico operativo recibido: 110 confirmados por USD 6.194, 2 con fechas reflejadas por USD 80, 89 en revisión por USD 5.127 y 19 bloqueos estructurales por USD 987. No equivale a verificación independiente del libro vivo ni a cierre financiero. No repetir auditoría bancaria.

### 7.1 Alcance de autorización

1. Resumen de `ZELLE (NOV)`: únicamente fórmulas de agregación/confirmación que excluyen movimientos del corte, verificando 110 y USD 6.194.
2. `PAGOS NOVIEMBRE 2026`: reparación mínima de fórmulas para cuatro movimientos piloto (localizadores del diagnóstico Z33, Z63, Z97 y Z84; resolver identidad y evento de nuevo antes de escribir). No replicar fórmulas a otras filas.
3. RF-CICLO-001 v1.1: convención aprobada, día contractual original persistente, ajuste temporal al último día válido. Los dos candidatos de fin de mes fuera de los cuatro pilotos se calculan en solo lectura; no se escriben hasta orden adicional.
4. Ninguna escritura en BASE GENERAL, otros métodos, otros períodos, registros de origen de movimientos, paneles, n8n, catálogos ni estructura del libro. No modificar fórmulas fuera del alcance definido. Si una dependencia externa requiere cambio, reportar el bloqueo. Las aprobaciones de esta sección no habilitan despliegue masivo ni reabren los casos comerciales.

### 7.2 MT-01 — resumen del método

Diagnóstico: fórmulas de totales por origen y conteos/confirmaciones incluyen solo filas 2–85 y omiten 26 movimientos por USD 1.140. Releer encabezados, fórmulas y límites reales del bloque de movimientos. El corte reportado es filas 2–111; excluir filas de resumen, separadores y registros ajenos. En el resumen (referencias observadas B119:C121 y G119:G121), ampliar de forma coherente los rangos de importe, tipo y confirmación hasta el último movimiento del corte. Inspeccionar también otros agregados del mismo resumen y corregir solo los que tengan el mismo defecto. Conservar criterios y fórmulas de totales derivados (B122, C122, G122) si ya son correctos. No fijar manualmente importes ni conteos.

Pruebas del corte: 72 facturaciones / USD 4.211; 11 ventas / USD 965; 27 reconexiones / USD 1.018; total 110 / USD 6.194; 110 CONFIRMADO JM. Comparar contra recuento y suma independientes de las filas de origen; si los datos vivos discrepan del diagnóstico, no forzar estos totales. Registrar diferencia, fórmulas previas/nuevas y relectura.

### 7.3 MT-02 / MT-03 — pilotos de cartera

Diagnóstico: referencias de fila de Base incrustadas en AB quedaron obsoletas de forma no uniforme; algunos filtros cortan el 20/11 y otras fórmulas consultan PayPal aunque el evento sea Zelle. Las dependencias de AB/W/AC:AG pueden dejar Q:R en fechas de respaldo. La proyección V de Zelle desde fecha de ingreso no es una fuente válida del próximo ciclo por defecto.

- Primero pilotos con vínculo desfasado (Z33 y Z63); después los dos movimientos con fechas reflejadas (Z97 y Z84). Resolver los localizadores actuales, no usar los números de fila como claves. Identificar por evento estable + beneficiario + período; verificar unicidad, cuenta, moneda, monto, tarifa, meses, ancla y aplicación previa. `CONFIRMADO JM` basta como confirmación operativa.
- Inspeccionar fórmulas y dependencias reales (AB, W, AC:AG, Q:R y auxiliares necesarios de la misma fila). Sustituir referencias rígidas a filas y canal incorrecto por enlace verificable al evento Zelle y a la cuenta identificada; conservar las condiciones legítimas de validación y unicidad. Sustituir un corte arbitrario solo cuando contradiga el período comprobado del evento. No relajar discrepancias de tarifa, identidad o ciclo. No usar fórmulas de búsqueda por primer resultado, filas fijas como identidad ni aplicar desplazamientos aritméticos globales.
- Q refleja fecha real; R refleja el próximo vencimiento acreditado del mismo evento o cálculo conforme RF-CICLO-001 v1.1 a partir de ancla anterior y contractual_day. No sumar meses a fecha ya acreditada ni copiar la proyección V de Zelle si usa fecha de ingreso. Para los dos movimientos con fechas reflejadas, mantener Q:R sin cambio de valor; no sobreescribir entradas con fórmulas sin necesidad. W y auxiliares deben reflejar el evento correcto, no forzar el texto CONFIRMADO JM a mano.
- Antes de escribir: verificar fórmulas/protecciones, exclusión de otros escritores (incluido n8n), dependencias directas y transitivas; asegurar que los cambios no alteren valores de Base General ni registros ajenos. Única excepción para los pilotos Z33 y Z63: recálculo automático legítimo de subtotales por estado de la cartera mensual, bajo los controles de §8; no autoriza escrituras directas en dichos subtotales. Preparar fórmulas exactas y resultados esperados en contexto privado y respaldar valores/fórmulas previas; probar en seco sin crear pestañas ni alterar estructura. Si no puede comprobarse aislamiento, detener ese piloto.
- Ejecutar uno a la vez, con relectura de origen, destino y dependencias afectadas. Verificar W, AB, auxiliares financieros y Q:R, ausencia de error, paridad con el evento y conservación de fechas ya acreditadas. Si la validación falla, restaurar solo las celdas intervenidas desde su respaldo si no hubo cambios concurrentes; si no se puede restaurar con seguridad, detener y reportar. Repetir la evaluación sin nueva escritura (NO_OP). No copiar las fórmulas a otras filas ni declarar paridad global por un único destino.

### 7.4 Evidencia y checkpoint

Entregar resumen antes/después, lista privada de celdas/fórmulas modificadas y verificación individual de los cuatro pilotos (enlace, confirmación, fecha real, fecha contractual, ausencia de duplicado, replay y dependencias). Distinguir reparación estructural de aplicación de fechas y de conciliación completa. Mostrar los dos candidatos de fin de mes en preview con día original corroborado y meses autorizados; si el día original no está probado, mantener revisión. No aplicar sus fechas todavía.

Conservar las excepciones restantes clasificadas y el último punto de continuidad. No publicar nombres, identificadores de servicio/transacción, comprobantes ni datos privados en GitHub. Esta sección registra una orden y un procedimiento; no certifica su ejecución. Siguiente gate: Dirección revisa evidencia de resumen y cuatro pilotos antes de autorizar extensión a otros casos.

## 8. Recálculo automático legítimo y finalización de pilotos Z33/Z63 — revisión 0.4

**Decisión aprobada por Dirección General · 2026-12-10.** Esta sección precisa §7.3 sin ampliar la autorización de escritura directa a otras filas o destinos. Mantiene vigentes S0, RF-CICLO-001 v1.1 y los demás controles de §§6–7.

### 8.1 Checkpoint reportado (no verificación independiente del libro)

- MT-01: resumen Zelle ya abarcaba el corte completo; 110 confirmaciones y USD 6.194 verificados según el informe; cero escrituras en esta microtarea.
- Dos de cuatro pilotos reparados, 18 fórmulas nuevas en cartera. Z84: reparación y paridad reportadas. Z97: reparación de enlace y conservación de fechas en cartera; discrepancia de próximo cobro con Base pendiente. No reabrir ninguno en esta orden.
- Z33: dos fórmulas probadas y restauradas; el vínculo devolvía fechas acreditadas, pero recalculaba cuatro celdas de resumen fuera del alcance anterior. Z63: retenido en preview por la misma dependencia. No se consideran reparados.
- Los dos casos de fin de mes permanecen en solo lectura: uno con día original ambiguo y otro con evidencia histórica del día 31 pero discrepancia con Base. No intervenirlos ni modificar RF-CICLO-001.

### 8.2 Distinción de efectos y alcance

**Escritura directa:** cambio de contenido ingresado (fórmula, valor, estructura o protección). Permitida exclusivamente para las fórmulas financieras mínimas de las dos filas de cartera inequívocamente vinculadas a Z33 y Z63 (localizadores históricos 27 y 44). No se autoriza cambiar fórmulas/valores ingresados en los subtotales, en otras filas, ni en ninguna otra hoja. No crear filas, columnas o pestañas.

**Recálculo automático legítimo:** cambio de valor calculado de una fórmula existente e intacta como consecuencia causal y verificable de una corrección financiera autorizada. Para esta orden se permite únicamente el recálculo de los indicadores derivados del ciclo/estado en la fila piloto y los subtotales por estado de PAGOS NOVIEMBRE 2026 que dependan de esos pilotos. Es esperable redistribución entre Vencido y Al día si corresponde a la clasificación vigente; no forzar estados ni alterar criterios. No equivale a escritura directa ni a autorización para reparar agregados.

**Efectos excluidos:** cambios en fórmulas de agregación, universo de cartera, datos de otros clientes, fechas técnicas, identidad, tarifa, plan, origen de pagos, Base General (incluidos valores calculados como efecto de la intervención), PayPal, Transferencias, diciembre, controles, paneles, catálogos e intranet/n8n. Mantener la exclusión de escritores concurrentes. Si se detecta otra dependencia afectada fuera del alcance, detener o revertir el piloto de manera segura y reportar. No desactivar recálculo ni cambiar ajustes del libro para obtener aceptación.

### 8.3 Protocolo de ejecución y aceptación

1. Reutilizar el acta anterior. No repetir Discovery ni modificar el resumen de Zelle ya verificado. Releer origen, destino y Base en modo de lectura; verificar evento estable, beneficiario único, período, CONFIRMADO JM, importe/moneda, plan, meses y ancla. Resolver localizadores actuales. Para Z33 recuperar las fechas acreditadas de la prueba anterior y corroborarlas con fuente e historial; para Z63 confirmar las fechas acreditadas de Base. No usar una fecha de próximo pago ya extendida como nueva ancla.
2. Antes de cada piloto, guardar evidencia privada de las fórmulas/valores originales, estado y subtotales afectados, fórmulas de agregación, conteo de universo y totales generales invariantes (por moneda cuando corresponda). Identificar las cuatro celdas de resumen reportadas u otras dependencias estrictamente pertinentes; demostrar su causalidad, calcular deltas esperados a partir de la contribución real del piloto y de las reglas de clasificación vigentes. No suponer que todos los indicadores deben conservar su valor: los indicadores de estado sí pueden variar; el universo y los totales generales que representan el mismo universo deben conservarse. Si un total de definición variable cambia, no tratarlo como invariante ni autorizarlo por defecto: explicar semántica y escalar si excede subtotales por estado.
3. Verificar ausencia de otros escritores, protecciones y dependencias directas/transitivas; comprobar que Base General no cambiará ni por escritura ni por dependencia. Si no puede demostrarse el aislamiento exigido con los medios disponibles, dejar en preview. Preparar fórmulas exactas conforme §7.3 y RF-CICLO-001; evitar referencias rígidas, primer resultado ambiguo y cálculo desde fecha de ingreso. La confirmación debe proceder del evento, no de un valor manual. Si hay discrepancia con las fechas acreditadas o falta evidencia, no forzar la reparación.
4. Ejecutar Z33 primero. Releer origen, destino, indicadores dependientes, totales y Base. Aceptar únicamente si W/AB/auxiliares/Q:R son coherentes con el mismo evento, el estado deriva correctamente, las fórmulas agregadas no cambiaron, las variaciones son exclusivamente las previstas, el universo y totales invariantes se conservan, los demás registros y Base permanecen intactos y el replay es NO_OP. Si falla, restaurar exclusivamente las celdas directamente intervenidas desde el respaldo, sin tocar subtotales; verificar la restauración y ausencia de efectos residuales. Si no es seguro restaurar, detener e informar. No avanzar al segundo piloto si la integridad del primero queda sin verificar.
5. Ejecutar Z63 con la misma metodología y una nueva línea base después de cerrar Z33. No extender a otros casos, incluso si la reparación funciona. Verificar Z84 y Z97 solo en lectura, preservando las 18 fórmulas reportadas; mantener la discrepancia de Z97 explícita.

### 8.4 Entregable y siguiente gate

Informar por piloto: localizador actual, estado/fecha anterior y posterior, fórmulas escritas, resultado por destino, confirmación, prueba de idempotencia, indicadores recalculados (celda, fórmula intacta, valor antes/después, delta previsto y real), universo/totales invariantes, evidencia de no cambios en Base General y otros registros, y resultado de cualquier rollback. Separar cantidad de escrituras directas de cantidad de celdas recalculadas; no contar estas últimas como ediciones. Identificar limitaciones de cobertura de la verificación. Mantener resultados e identificadores privados fuera de GitHub.

El resumen Zelle y los dos pilotos ya reparados quedan cerrados a nuevas escrituras en esta orden. Solo cuando Z33 y Z63 estén comprobados, presentar el resultado de los cuatro pilotos a Dirección para decidir el escalamiento. No habilita n8n ni aplicación masiva. La publicación de esta revisión documenta la decisión, no prueba ejecución.
