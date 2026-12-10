---
document_id: JC-ONE-TEC-AUD-TIVIPLAY-20261210-MT01
version: "0.1"
date: "2026-12-10"
status: "CHECKPOINT PUBLICADO · IMPLEMENTACIÓN ESTRUCTURAL VERIFICADA · CIERRE FUNCIONAL PARCIAL"
repository: jmmode/JUMOCOL-ONE
path: docs/tiviplay/JC-ONE-TEC-AUD-TIVIPLAY-20261210-MT01.md
scope: BASE GENERAL
execution_mode: read_only
---

# MT-01 — Auditoría y estandarización de BASE GENERAL

## 1. Propósito y precedencia normativa

Documentar el estado observado después de las intervenciones manuales de Dirección sobre AN:AP y Q:T. Este registro no modifica S0, RF-CICLO-001 ni el contrato de integración v0.4; no autoriza escrituras, despliegues n8n ni certifica la aplicación contractual de los pagos.

Referencias existentes:
- [Contrato técnico v1.1](CONTRATO_TECNICO_CICLO_CLIENTE_NOV2026_MVP_V1_1.md).
- [Contrato de integración v0.4](JC-ONE-TEC-ESP-TIVIPLAY-20261210-001.md).
- [RF-CICLO-001 v1.1](../../02_RUNTIME/tiviplay/REGLA_FINANCIERA_FECHA_CICLO_PAGO_ANTICIPADO_V1_2026-11-21.md).

## 2. Evidencia y alcance

Lectura segmentada del libro GESTION_DIA_PAGOS_2026_TIVIPLAY el 10/12/2026, zona America/Bogota. Metadatos: 2.459 filas y 133 columnas físicas. Lectura posterior de A2:AQ2459 con fórmulas y E2:AQ2459 con valores efectivos; lecturas adicionales de Q y respaldos. El conector omite las filas finales sin valores efectivos. Se identifican 1.368 filas con cliente, usuario y panel; 238 filas parciales y 852 filas sin datos de entrada pero con fórmulas. No son conteos de clientes activos. La última modificación del libro informada por metadatos al iniciar la lectura es 2026-12-10T20:37:06.263Z. Las lecturas no constituyen una instantánea transaccional.

Las fórmulas se agrupan por patrón normalizado de referencias relativas. Se verificaron 9.576 celdas de Q:T y AN:AP (1.368 por columna), una variante normalizada por columna, sin errores de hoja visibles en las columnas auditadas. Se conservaron 57 confirmaciones AN respecto al levantamiento anterior. Los resultados efectivos de R/S/T coinciden con la lógica de las fórmulas actuales en las 1.368 cuentas; no se dispone de una instantánea completa por cuenta de todas las fechas anteriores para certificar invariancia histórica.

| Columna | Cobertura | Función | Estado |
|---|---:|---|---|
| Q | 1368/1368 | Vencimiento técnico | Fórmula uniforme; restauración histórica pendiente |
| R | 1368/1368 | Último pago | Patrón universal verificado; excepciones de datos |
| S | 1368/1368 | Próximo pago | Patrón universal verificado; cálculo contractual en origen pendiente |
| T | 1368/1368 | Días hasta próximo pago | Corrección estructural verificada |
| AN | 1368/1368 | Confirmación consolidada | 57 confirmaciones |
| AO | 1368/1368 | Propuesta último pago | Consolidación por evento |
| AP | 1368/1368 | Propuesta próximo pago | Consolidación por evento; no certifica ancla |

## 3. Dependencias y responsabilidades

```mermaid
flowchart TD
  Z[ZELLE NOV] --> AN[AN: confirmación consolidada]
  P[PAYPAL NOV] --> AN
  X[TRANSF NOV] --> AN
  AN --> AO[AO: propuesta último pago]
  AN --> AP[AP: propuesta próximo pago]
  Z --> AO
  P --> AO
  X --> AO
  Z --> AP
  P --> AP
  X --> AP
  AO --> R[R: último pago]
  AJ[AJ: respaldo histórico] --> R
  AP --> S[S: próximo pago]
  AK[AK: respaldo histórico] --> S
  AN --> R
  AN --> S
  S --> T[T: días]
  T --> E[E: estado]
  AN --> Q[Q: vencimiento técnico]
  AI[AI: respaldo técnico] --> Q
  AL[AL: créditos] --> Q
  AM[AM: fecha técnica acreditada] --> Q
  R --> C[PAGOS NOVIEMBRE: lectura de fechas]
  S --> C
```

La ruta directa y particular de Zelle en R/S fue eliminada. AN:AP ya no tiene la variante particular que consultaba la cartera mensual en el conjunto de cuentas auditado. Esto reduce un riesgo de circularidad, sin demostrar ausencia global de ciclos. Los métodos resuelven el vínculo hacia Base a través de la clave y TC; su unicidad no prueba por sí sola identidad contractual permanente. AL y AM consultan controles de panel de noviembre y requieren verificación de identidad y crédito antes de considerarlos definitivos.

## 4. Fórmulas observadas (fila modelo 2)

Se transcriben en sintaxis de almacenamiento de Google Sheets (funciones en inglés). Son evidencia AS-IS, no autorización de arrastre. Los rangos y separadores deben conservar la configuración del libro.

### AN2
```gs
=IF($AH2="","",LET(
candidatos,
COUNTIFS('ZELLE (NOV)'!K$2:K,ROW(),'ZELLE (NOV)'!H$2:H,"CONFIRMADO JM",'ZELLE (NOV)'!P$2:P,"ENLAZADO")
+COUNTIFS('PAYPAL (NOV)'!P$2:P,ROW(),'PAYPAL (NOV)'!M$2:M,"CONFIRMADO JM",'PAYPAL (NOV)'!U$2:U,"ENLAZADO")
+COUNTIFS('TRANSF (NOV)'!N$2:N,ROW(),'TRANSF (NOV)'!K$2:K,"CONFIRMADO JM",'TRANSF (NOV)'!S$2:S,"ENLAZADO"),
validos,
COUNTIFS('ZELLE (NOV)'!K$2:K,ROW(),'ZELLE (NOV)'!H$2:H,"CONFIRMADO JM",'ZELLE (NOV)'!P$2:P,"ENLAZADO",'ZELLE (NOV)'!Y$2:Y,"VALIDADO",'ZELLE (NOV)'!AD$2:AD,"VALIDADO",'ZELLE (NOV)'!J$2:J,1,'ZELLE (NOV)'!I$2:I,$AH2,'ZELLE (NOV)'!U$2:U,">0",'ZELLE (NOV)'!V$2:V,">0")
+COUNTIFS('PAYPAL (NOV)'!P$2:P,ROW(),'PAYPAL (NOV)'!M$2:M,"CONFIRMADO JM",'PAYPAL (NOV)'!U$2:U,"ENLAZADO",'PAYPAL (NOV)'!AD$2:AD,"VALIDADO",'PAYPAL (NOV)'!AI$2:AI,"VALIDADO",'PAYPAL (NOV)'!O$2:O,1,'PAYPAL (NOV)'!N$2:N,$AH2,'PAYPAL (NOV)'!Z$2:Z,">0",'PAYPAL (NOV)'!AA$2:AA,">0")
+COUNTIFS('TRANSF (NOV)'!N$2:N,ROW(),'TRANSF (NOV)'!K$2:K,"CONFIRMADO JM",'TRANSF (NOV)'!S$2:S,"ENLAZADO",'TRANSF (NOV)'!AB$2:AB,"VALIDADO",'TRANSF (NOV)'!AG$2:AG,"VALIDADO",'TRANSF (NOV)'!M$2:M,1,'TRANSF (NOV)'!L$2:L,$AH2,'TRANSF (NOV)'!X$2:X,">0",'TRANSF (NOV)'!Y$2:Y,">0"),
IF(AND(candidatos=1,validos=1),"CONFIRMADO JM","")))
```

### AO2
```gs
=IF($AN2<>"CONFIRMADO JM","",
SUMIFS('ZELLE (NOV)'!U$2:U,'ZELLE (NOV)'!K$2:K,ROW(),'ZELLE (NOV)'!H$2:H,"CONFIRMADO JM",'ZELLE (NOV)'!P$2:P,"ENLAZADO")
+SUMIFS('PAYPAL (NOV)'!Z$2:Z,'PAYPAL (NOV)'!P$2:P,ROW(),'PAYPAL (NOV)'!M$2:M,"CONFIRMADO JM",'PAYPAL (NOV)'!U$2:U,"ENLAZADO")
+SUMIFS('TRANSF (NOV)'!X$2:X,'TRANSF (NOV)'!N$2:N,ROW(),'TRANSF (NOV)'!K$2:K,"CONFIRMADO JM",'TRANSF (NOV)'!S$2:S,"ENLAZADO"))
```

### AP2
```gs
=IF($AN2<>"CONFIRMADO JM","",
SUMIFS('ZELLE (NOV)'!V$2:V,'ZELLE (NOV)'!K$2:K,ROW(),'ZELLE (NOV)'!H$2:H,"CONFIRMADO JM",'ZELLE (NOV)'!P$2:P,"ENLAZADO")
+SUMIFS('PAYPAL (NOV)'!AA$2:AA,'PAYPAL (NOV)'!P$2:P,ROW(),'PAYPAL (NOV)'!M$2:M,"CONFIRMADO JM",'PAYPAL (NOV)'!U$2:U,"ENLAZADO")
+SUMIFS('TRANSF (NOV)'!Y$2:Y,'TRANSF (NOV)'!N$2:N,ROW(),'TRANSF (NOV)'!K$2:K,"CONFIRMADO JM",'TRANSF (NOV)'!S$2:S,"ENLAZADO"))
```

### Q2
```gs
=IF(B2="",AI2,IF(AND(AN2="CONFIRMADO JM",AL2>=1,AM2<>""),MAX(IF(ISNUMBER(AI2),AI2,0),AM2),AI2))
```

### R2
```gs
=IF(B2="",AJ2,IF(AND(AN2="CONFIRMADO JM",ISNUMBER(AO2),AO2>0),IF(ISNUMBER(AJ2),MAX(AJ2,AO2),AO2),AJ2))
```

### S2
```gs
=IF(B2="",AK2,IF(AND(AN2="CONFIRMADO JM",ISNUMBER(AP2),AP2>0),IF(ISNUMBER(AK2),MAX(AK2,AP2),AP2),AK2))
```

### T2
```gs
=IF(AND(ISNUMBER(S2),S2>0),S2-TODAY(),"")
```

### E2 — patrón observado, pendiente de corrección
```gs
=IF(T2>5,"Al dia",IF(AND(T2>=1,T2<=5),"Por vencer","Vencido"))
```

Propuesta pendiente de validar con agregados y reglas de clasificación:
```gs
=IF(AND(ISNUMBER(T2),ISNUMBER(S2),S2>0),IF(T2>5,"Al dia",IF(T2>=1,"Por vencer","Vencido")),"")
```
No autoriza clasificar registros sin fecha como activos, vencidos ni desactivados.

## 5. Pendientes de cierre y gates

| ID | Prioridad | Hallazgo verificado | Acción |
|---|---|---|---|
| BG-01 | P0 | Q pasó de 223 valores directos y 1.145 fórmulas a 1.368 fórmulas. Ahora 218 Q vacías y una Q=0; 1.149 positivas. Antes se observaron cero Q vacías en las cuentas. | Recuperar versión histórica inmediatamente previa al arrastre, contrastar identidad estable y respaldar fechas técnicas en AI cuando proceda; no inventar fechas, no sustituir por S. |
| BG-02 | P0 | 217 cuentas sin S válida tienen T vacía y E=Al dia. | Probar guardas de fecha/número en E y medir impacto en agregados. |
| BG-03 | P1 | 221 cuentas carecen de AJ o AK numérico positivo (219 ambos, 2 solo AJ). R: 216 vacías y 3 no válidas; S: 216 vacías y una cero. | Recuperar históricos y distinguir cortesías, formatos y datos ausentes. |
| BG-04 | P1 | Siete cuentas carecen del patrón auxiliar Y:AH, AL:AM y AQ; AN:AP ya completos. | Completar únicamente fórmulas aplicables después de verificar identidad, plan y dependencias. |
| BG-05 | P1 | 238 filas parciales pendientes de clasificación. | Separar registros reales incompletos, encabezados y excepciones operativas. |
| BG-06 | P0 integrador | Las propuestas de los tres métodos usan EDATE(fecha real de recepción, meses). En la lectura previa, 47 de 57 no coincidían con añadir meses al respaldo AK (no prueba por sí sola un error contractual). | Validar ciclo anterior, día original, aplicación por evento y excepciones antes de recalcular. Mantener las fechas acreditadas hasta decisión. |
| BG-07 | P1 | Los máximos en R/S conservan fechas por separado; no prueban por sí solos que el par de fechas vigente proceda de un mismo evento. | Validar precedencia por evento y paridad en pruebas cruzadas. |

No se incluyen nombres, credenciales, identificadores de transacción ni listados de cuentas. Los localizadores de excepciones se mantienen en el registro operativo privado. Ninguna escritura fue realizada por el auditor.

## 6. Casos de éxito y cierre

Meta obligatoria: 2 Zelle, 2 PayPal, 2 Transferencias. Hay candidatos de consolidación por método, pero 0/6 certificados de extremo a extremo. Se exige identidad, confirmación, importe/moneda, plan, fecha de recepción, ancla contractual, meses autorizados, paridad Base/cartera y ausencia de duplicados o circularidad. La coincidencia de propuestas no basta para certificar el vencimiento.

Estado MT-01: implementación estructural verificada; cierre funcional pendiente de BG-01 a BG-05 según alcance. Los pendientes integradores se mantienen trazables para la auditoría de las otras hojas. Decisión de Dirección del 10/12/2026: publicar este checkpoint y avanzar a MT-02 (PAGOS NOVIEMBRE 2026) en solo lectura, manteniendo BG-01 a BG-07 abiertos y trazables. No se modifica el contrato v0.4 ni se autoriza ejecución n8n. MT-01 queda en cierre estructural, no cierre funcional definitivo.
