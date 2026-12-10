---
document_id: JC-ONE-TEC-ESP-TIVIPLAY-20261210-001
version: "0.1"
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

**Propósito.** Darle a un agente un punto de entrada para recuperar las reglas existentes y contrastarlas con Google Sheets, la intranet y n8n antes de automatizar. Esta especificación no reemplaza S0 ni RF-CICLO-001, no autoriza escrituras y no certifica un despliegue. Corte de revisión: noche del 9 de diciembre de 2026, hora de Bogotá.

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

1. **RF-CICLO-001:** `F.ULTIMO PAGO = fecha real del ingreso confirmado`; `F. PRÓXIMO PAGO = sumar meses calendario autorizados al ancla contractual del ciclo anterior`. No adelantar el ancla por pago anticipado. Meses efectivos = plan + beneficio autorizado y explícito. Ejemplo ficticio: si vence el 20/12 y paga el 15/12 por un mes, último pago 15/12 y próximo pago 20/01. No alterar el vencimiento técnico. Si falta ancla confiable o hay pago tardío, múltiples períodos, fin de mes sin convención probada o reconexión, no improvisar.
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
