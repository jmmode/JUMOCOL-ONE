---
document_id: JC-ONE-TEC-ESP-TIVIPLAY-20261216-CORRIDAS
version: "1.0"
date: "2026-12-16"
status: approved_scope_pending_execution
system: JC-ONE
area: TEC
owner: DG-JM
repository: jmmode/JUMOCOL-ONE
branch: main
context_id: ONE-CTX-20261128-001
standard: ONE V1.1
---

# TiviPlay Latino | Orden de trabajo: regularización financiera por corridas

## 01. Propósito y alcance
DG confirma el 16/12/2026 la secuencia octubre → noviembre → diciembre. Existe una planilla de diciembre según DG; no generar otra. Objetivo: regularizar BASE GENERAL y la cartera vigente para evitar cobros improcedentes. Esta orden documenta la decisión; no acredita ejecución ni cierre.

## 02. Arquitectura y fuentes
Libro GESTION_DIA_PAGOS_2026_TIVIPLAY: BASE GENERAL, PAGOS OCTUBRE 2026, PAGOS NOVIEMBRE 2026, PAGOS DICIEMBRE 2026 y fuentes ZELLE, PAYPAL, TRANSF de cada período. Contrastar VENTAS 2026 (Tiviplay) y catálogo vigente cuando corresponda. Verificar nombres, cabeceras, rangos, fórmulas y permisos reales antes de escribir. Reutilizar motor y contratos existentes; no cambiar núcleo ni esquema.

## 03. Principios
- CONFIRMADO JM es confirmación operativa; auditoría bancaria mensual es independiente.
- Identificar evento único, cuenta beneficiaria, importe, moneda, método, plan y período. Distinguir renovación, venta, reactivación, adicional y pago múltiple.
- Último pago: fecha de ingreso confirmado. Próximo pago: ancla contractual previa más duración autorizada según RF-CICLO-001; conservar día contractual. RC-RENOVACION-001: mismo precio conserva condiciones salvo cambio autorizado.
- Si una fórmula falla y los datos y reglas son suficientes, calcular directamente fuera de la fórmula y aplicar la corrección en campos de destino autorizados. Preservar fórmulas estructurales; si el destino es una fórmula, resolver mediante entrada/corrección compatible o escalar conflicto concreto, sin sustituirla silenciosamente.
- No retroceder fechas posteriores válidas ni sumar nuevamente ciclos ya aplicados; reconstruir secuencia de eventos y comparar destinos. No modificar vencimientos técnicos, paneles, créditos ni confirmaciones de origen.

## 04. Persistencia y referencias
- [Checkpoint vigente 15/12](../../RUNTIME/CHECKPOINTS/2026-12-15.md), F1/F2 y reglas de cobranza.
- [Arquitectura motor mensual 10/12](JC-ONE-TEC-CHK-TIVIPLAY-20261210-ARQ-NOV.md).
- [Contrato integración](JC-ONE-TEC-ESP-TIVIPLAY-20261210-001.md).
- [RF-CICLO-001](../../02_RUNTIME/tiviplay/REGLA_FINANCIERA_FECHA_CICLO_PAGO_ANTICIPADO_V1_2026-11-21.md).
La decisión actual modifica la prioridad histórica de ejecución, no las reglas financieras ni la arquitectura. Evidencia individual y respaldos permanecen en almacenamiento autorizado, no en GitHub.

## 05. Protocolo de ejecución
### Corrida 1 — Octubre
Leer universo completo de los tres métodos; clasificar cada confirmado: ya aplicado, aplicación pendiente, fuera de cartera mensual justificado, duplicado, excepción. Contrastar hoja de octubre, BASE GENERAL y ventas cuando proceda. Calcular diferencias desde anclas verificadas, respaldar, probar lote piloto, aplicar cambios inequívocos en cartera y BASE GENERAL y releer. Conservar pagos de noviembre/diciembre ya aplicados. Los siete registros reportados como corregidos anteriormente deben verificarse, no reaplicarse por defecto.
### Corrida 2 — Noviembre
Repetir el mismo proceso sobre BASE GENERAL regularizada. Conciliar eventos cronológicamente por cuenta, verificar continuidad octubre–noviembre y preservar diciembre ya aplicado. Registrar excepciones concretas sin detener casos resolubles.
### Corrida 3 — Diciembre
Cruzar BASE GENERAL consolidada con la planilla existente y confirmaciones de diciembre; actualizar fechas y condiciones acreditadas, detectar obligaciones faltantes, duplicadas o indebidamente incluidas. Preservar universo de apertura e historial de gestión; registrar cambios posteriores al corte. No eliminar filas ni contactar clientes por inferencia. Separar cartera cobrable, pagos confirmados y casos en revisión; comprobar estado de servicio antes de contactar.

## 06. Nomenclatura y transferencia
Una corrida equivale a un lote reproducible con entrada, salida, evidencia y excepciones. Registrar período, corte, conteos por método, cambios por destino, ya aplicados, excluidos justificados, excepciones y responsable. Usar campos por encabezado real, no por posición histórica sin verificar.

## 07. Validación y límites
Antes de escribir: respaldo privado de valores/fórmulas afectados, propuesta de diferencias, piloto y control de concurrencia. Después: relectura de destinos, conciliación de conteos y montos por moneda, prueba de idempotencia sin nuevas escrituras y plan de reversión. No inventar anclas, tarifas, identidades ni confirmaciones. Escalar únicamente faltantes materiales con evidencia y decisión requerida. No certificar cartera completa mientras existan discrepancias materiales que puedan causar cobros improcedentes; aislarlas de la gestión.

## 08. Contrato de integración y aceptación
Octubre → BASE GENERAL validada para ese lote → noviembre → BASE GENERAL consolidada → diciembre depurado. Cada corrida debe reconciliar el universo revisado con estados mutuamente excluyentes y verificar las escrituras. La siguiente corrida puede procesar casos independientes de excepciones abiertas, conservando bloqueos por cuenta. Cierre: cartera diciembre confiable, sin doble aplicación ni regresión de fechas, excepciones identificadas y reporte verificable. No incluye envío de cobros ni auditoría bancaria ni intervención técnica.
NEXT ACTION: recuperar fuentes vigentes y ejecutar corrida 1 conforme a autorización operativa, comenzando por lectura y respaldo. En esta intervención se publica únicamente el documento.

## 09. Control de cambios
V1.0 — 16/12/2026: formalización de tres corridas aprobadas por DG. Estado: pendiente de ejecución.
