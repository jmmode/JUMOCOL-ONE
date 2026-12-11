---
document_id: JC-ONE-TEC-CHK-TIVIPLAY-20261210-ARQ-NOV
version: "1.0"
date: "2026-12-10"
status: "ARQUITECTURA APROBADA POR DIRECCIÓN · CERTIFICACIÓN DE FÓRMULAS PENDIENTE"
system: JC-ONE
scope: "TiviPlay Latino · motor mensual · piloto noviembre 2026"
repository: jmmode/JUMOCOL-ONE
execution_mode: read_only
---

# TiviPlay — Checkpoint de arquitectura integral del motor mensual

## 1. Decisión y alcance

Dirección aprueba el mapa integral de entradas, identificación, catálogo, métodos de pago, motor financiero, cartera y control de servicio. Autoriza publicar este checkpoint y continuar la auditoría incremental de fórmulas del período noviembre 2026. La incorporación de VENTAS_NOVIEMBRE y la consolidación del catálogo son los dos componentes que faltaban en el mapa conceptual. La arquitectura aprobada no equivale a integración implementada ni cierre financiero certificado.

Orden obligatorio: (1) certificar fórmulas y dependencias de noviembre, (2) contrastar información y continuidad con octubre, (3) conciliar y consolidar BASE GENERAL, (4) generar y conectar la cartera de diciembre bajo aprobación. No adelantar octubre ni abrir diciembre durante la fase de fórmulas.

Precedencia:
- [Contrato operativo S0](../../03_AREAS/01_OPERACION/TIVIPLAY/01_CONTEXTO/TIVIPLAY_CONTRATO_OPERATIVO_S0_V0_2_2026-09-28.md).
- [Contrato de integración v0.4](JC-ONE-TEC-ESP-TIVIPLAY-20261210-001.md).
- [RF-CICLO-001 v1.1](../../02_RUNTIME/tiviplay/REGLA_FINANCIERA_FECHA_CICLO_PAGO_ANTICIPADO_V1_2026-11-21.md).
- [Checkpoint MT-01 BASE GENERAL](JC-ONE-TEC-AUD-TIVIPLAY-20261210-MT01.md).
- [Contrato técnico de ciclo](CONTRATO_TECNICO_CICLO_CLIENTE_NOV2026_MVP_V1_1.md).

Este documento complementa los contratos; no los reemplaza. La regla RC-RENOVACION-001 se registra como decisión comercial de Dirección del 10/12, pendiente de implementación y pruebas. No concede permiso de escritura en Sheets, n8n ni paneles.

## 2. Arquitectura aprobada

```mermaid
flowchart TD
  B["BASE GENERAL: clientes existentes"] --> I["Identificación de cuenta y tipo de operación"]
  V["VENTAS del mes: entradas comerciales"] --> I
  Z["ZELLE del mes"] --> I
  P["PAYPAL del mes"] --> I
  T["TRANSFERENCIAS del mes"] --> I
  I --> M["Motor financiero: identidad + evento confirmado"]
  C["Catálogo maestro + RC-RENOVACION-001"] --> M
  M --> F["RF-CICLO-001: ciclo contractual"]
  F --> K["Capa financiera: PAGOS del mes"]
  M --> S["Capa servicio: CONTROL P1 / P2 / P3"]
  K --> G["Conciliación y BASE GENERAL consolidada"]
  S --> G
  G --> H["Corte gobernado y candidato del mes siguiente"]
```

Las flechas son dependencias lógicas objetivo, no escrituras habilitadas ni una especificación de ejecución circular. Separar entradas históricas/inmutables, eventos, propuestas y destinos. No utilizar una fecha resultado como su propia ancla, ni leer desde un destino que depende de la propuesta que se calcula. La confirmación operativa no sustituye la auditoría bancaria mensual, que es un proceso distinto.

## 3. Fuentes y contratos de datos (período piloto)

| Fuente lógica | Pestaña | Función |
|---|---|---|
| Libro GESTION_DIA_PAGOS_2026_TIVIPLAY | BASE GENERAL | Identidad, condiciones comerciales vigentes, fechas, datos técnicos y auxiliares |
| Libro VENTAS 2026 (Tiviplay) | VENTAS_NOVIEMBRE | Entrada comercial de ventas y otras operaciones del mes; 23 registros principales, filas 3:25, cabecera 2 |
| Libro de gestión | ZELLE (NOV), PAYPAL (NOV), TRANSF (NOV) | Eventos de pago, confirmación, importe/moneda, fecha, origen |
| Libro de gestión | CATALOGO_TARIFAS_VIGENTE | Tarifas base, campañas históricas y vigentes, elegibilidad |
| Libro de gestión | PAGOS NOVIEMBRE 2026 | Cartera mensual, aplicación financiera y excepciones |
| Libro de gestión | CONTROL (NOV) P1, CONTROL (NOV) P2, CONTROL (NOV) P3 | Créditos, aplicación técnica y vencimiento de servicio |

Observado en VENTAS_NOVIEMBRE: A TC, B CONCEPTO, C ORIGEN, D ASESOR, E CLIENTE, F teléfono, G correo, H estado, I observaciones, J usuario, K campo de credencial (no exportar), L panel, M vencimiento técnico, N plan, O pantallas, P celular, Q USD, R COP, S método, T último pago, U próximo pago, V dispositivo, W confirmación. No incluir credenciales ni datos personales en documentación, logs o salidas. Las filas posteriores a 25 contienen otros bloques; no extender fórmulas sobre ellos sin verificar estructura.

Resolver los identificadores de libros desde configuración privada autorizada. Este repositorio es público: no publicar enlaces de hojas privadas, registros individuales, credenciales, identificadores de clientes ni nombres de beneficiarios VIP. Los números de fila son localizadores de auditoría, nunca claves estables.

## 4. Clasificación e identidad

| Tipo | Fuente de identidad | Tratamiento |
|---|---|---|
| Facturación/renovación | BASE GENERAL + evento financiero | Mantener ciclo y condiciones autorizadas |
| Venta | VENTAS del mes + evento financiero + cuenta técnica | Alta con inicio de ciclo acreditado; no exigir ancla histórica inexistente |
| Reactivación/reconexión | BASE GENERAL y registro comercial aplicable + evento | Resolver identidad y regla de reactivación; no presumir nuevo anclaje |
| Adicional | Cuenta beneficiaria y servicio ADD-ON | Ciclo independiente; no extender plan principal automáticamente |

ORIGEN de los tres métodos y CONCEPTO/ORIGEN de ventas deben normalizarse y contrastarse. Un evento puede tener pagador distinto al beneficiario. Resolver por identidad comercial corroborada e identidad técnica (panel + usuario, ID estable cuando exista). Distinguir sin enlace, duplicado, panel discrepante, alta nueva y reactivación. Buscar en ambas fuentes antes de clasificar ausencia de cuenta; si aparece en ambas, deduplicar, no crear otra cuenta. Los 23 registros de ventas son universo de cruce, no 23 altas confirmadas ni 23 brechas resueltas. La confirmación en ventas no sustituye el evento financiero único; CONFIRMADO JM en el origen es suficiente confirmación operativa.

## 5. Catálogo y RC-RENOVACION-001

Decisión aprobada: separar precio base de beneficios particulares; renovación por el mismo precio contractual conserva condiciones vigentes salvo cambio explícito autorizado. Retención admite variaciones de meses y pantallas; registrar configuración final, no acumular beneficios accidentalmente. Precio diferente, campaña, ADD-ON o tarifa restringida: aplicar contrato correspondiente y verificar elegibilidad. Comparar fecha real del evento con vigencia de oferta, no con TODAY ni estado temporal actual. No resolver ambigüedad escogiendo el primer resultado. No eliminar campañas históricas.

Última lectura del catálogo: 40 códigos únicos validados, duración y estado temporal calculados en 40/40; 25 ordinarias vigentes, 10 condicionadas vigentes, 5 históricas. Incluye tarifas ordinarias, retención flexible, anual especial, adicional, excepción histórica de noviembre, campañas y dos excepciones VIP restringidas a beneficiarios. T contiene beneficiarios VIP, pero T1 no se pudo verificar como encabezado poblado. No tratar ese detalle como resuelto. Las fechas iniciales de nuevas ofertas especiales se basan en primera evidencia observada, no necesariamente lanzamiento original. Distribuciones de dispositivos no especificadas siguen pendientes.

Mapa A:T: código, tipo servicio, meses base, pantallas, moneda, valor, estado de autorización, fuente, vigencia textual, meses beneficio, duración total, condiciones, clase oferta, inicio, fin, TV, celulares, elegibilidad, estado temporal y beneficiario autorizado (encabezado pendiente). G es autorización; S es estado temporal informativo. Diferenciar cero de dato desconocido. Mantener VIP no públicas y verificar cuenta, no solo nombre o monto.

Cobertura observada sobre 133 registros CONFIRMADO JM con fecha válida de noviembre: 99 con una oferta compatible por precio/moneda/fecha, 32 con varias, 2 sin importe normalizado; 131/133 (98,5%). Tres marcas de confirmación sin fecha válida quedaron excluidas de ese universo; verificar filas reales antes de certificar. Cobertura económica no prueba elegibilidad, identidad, duración ni aplicación.

## 6. Inventario de fórmulas y dependencias para auditoría

| Origen | Identidad | Normalización monetaria / tarifa | Propuestas y control comercial |
|---|---|---|---|
| ZELLE (NOV) | I:P; H confirmación; F origen | Q:R moneda/valor; S:T meses/validación | U:AD |
| PAYPAL (NOV) | N:U; M confirmación; K origen | V:W moneda/valor; X:Y meses/validación | Z:AI |
| TRANSF (NOV) | L:S; K confirmación; I origen | T:U moneda/valor; V:W meses/validación | X:AG |

Verificar encabezados, rangos activos, fórmulas normalizadas por patrón, excepciones, dependencias transitivas, errores y valores efectivos antes de cada propuesta. No sobrescribir separadores, resúmenes o filas de otros bloques. PayPal usa neto recibido, sin restar comisión dos veces. Transferencias requiere distinguir moneda original de equivalente convertido; verificar regla USD/CAD/COP y no presumir equivalencia. No usar coincidencia de precio como identidad.

BASE GENERAL: Q vencimiento técnico, R último pago, S próximo pago, T días; Y:AB normalización de plan/duración; AH clave cliente; AI:AK respaldos históricos; AL:AM datos de control técnico; AN:AP consolidación/propuestas financieras; AQ gate operativo. MT-01 estructura principal verificada, BG-01 a BG-07 abiertos, 0/6 casos dorados certificados. No inferir corte de apertura desde AI:AK sin evidencia.

PAGOS NOVIEMBRE: E estado; G:I configuración; P vencimiento técnico; Q:R fechas financieras; S días; W/AG confirmación; X:Y identidad; Z:AB coincidencia/origen/fila evento; AC:AF fecha/moneda/importe/tarifa; AH:AQ gestión. 100 cuentas en cinco bloques 3:10, 13:37, 40:59, 62:92, 95:110; preservar subtotales 11,38,60,93,111, total 112, indicadores y bloque comercial 121:174. Último levantamiento: 52 identidades únicas, 48 pendientes (42 panel, 4 duplicidad, 2 sin coincidencia); 27 confirmaciones enlazadas, 20 con fechas reflejadas, 7 sin ellas. No afirmar aplicación contractual por mera presencia de fecha. G:I estandarizadas pero 48 cuentas sin configuración visible: recuperar después de certificar fórmulas. Mantener registros comerciales anteriores; diseñar cola de excepciones sin eliminar dependencias.

Defectos conocidos: consultas de tarifa limitadas a filas 2:26, selección de primera coincidencia, confusión de pantallas vigentes con pantallas base, propuestas basadas en fecha de ingreso en vez de ancla, Q/R vacías sin confirmación, estado financiero incompleto y potenciales dependencias circulares. Las fórmulas de origen no están certificadas; no activar nuevos gates ni recalcular pagos hasta pruebas.

## 7. Reglas de fechas y dos capas

Financiera: último pago = ingreso real confirmado; próximo pago = ancla contractual previa + meses autorizados según RF-CICLO-001 v1.1, conservar día original y ajustar temporalmente meses cortos. Venta nueva: inicio acreditado, sin exigir historial inexistente. Reactivación, mora, reajuste y múltiples ciclos: aplicar regla documentada o escalar faltante específico. Si ya aplicado en un destino, conservar fecha acreditada y proponer solo completar otro; si ambos, no repetir. P de cartera y Q de Base son fechas técnicas, no fechas financieras; no sustituirlas por el próximo pago. Crédito y vencimiento técnico requieren evidencia del panel/control. Mantener P1/P2/P3 separados.

AM-001 (especificación de apertura, a certificar después de fórmulas): conservar universo y fotografía comercial/financiera del corte. Sin nuevo pago aplicado, conservar fechas y condiciones de apertura; S/E se derivan de próximo pago válido. En cartera noviembre el criterio observado es >5 al día, 1–5 por vencer, <=0 vencido; no extrapolar a otras vistas. Sin fecha válida, excepción de información. No crear una apertura ficticia consultando únicamente Base actual. En lectura de AI:AK, 52 cuentas tienen respaldo candidato; no se pudo certificar fecha de corte. Se difiere recuperación de octubre por decisión de Dirección.

## 8. Secuencia de trabajo y aceptación

FASE I — Certificación de fórmulas de noviembre, solo lectura y propuesta manual incremental:
1. MT-03 ZELLE (NOV): inventario integral, identidad horizontal Base + ventas, tipo evento, catálogo de 40, RC-RENOVACION-001, fechas y gates; preparar fórmulas individuales y prueba controlada.
2. MT-04 PAYPAL (NOV): replicar patrón semántico, adaptar correo y neto, sin duplicar comisión.
3. MT-05 TRANSF (NOV): moneda, conversiones, tarifas restringidas y enlace de beneficiario.
4. MT-06 VENTAS/REACTIVACIONES: cruzar 23 registros, distinguir alta real, existente, reactivación, duplicado y dato faltante; verificar ciclo de alta.
5. MT-07 CONTROL (NOV) P1/P2/P3: trazabilidad de créditos y vencimientos técnicos.
6. Revalidar MT-01 y MT-02 de extremo a extremo con dependencias completas (P/Q/R/S/E, G:I, subtotales y excepciones); no declarar cierre por uniformidad de fórmula.

Por microtarea: leer encabezados, fórmulas y datos; registrar columna, patrón y dependencias; identificar diferencias; diseñar propuesta por celda/rango con respaldo y reversión; validar muestra y regresión; Dirección ejecuta manualmente y agente relee; documentar checkpoint. Mantener exclusión de escritores concurrentes. Casos mínimos: dos por método (6), venta sin ancla previa, reactivación, retención, campaña histórica, VIP, ADD-ON, duplicado, pago sin vínculo y replay sin doble aplicación. Separar prueba de lógica de certificación de datos.

FASE II — Solo después de la fase I: validar corte de octubre y apertura de noviembre, certificar información y continuidad, conciliar ventas/reactivaciones, eventos, destinos y excepciones. Sin inventar datos históricos.
FASE III — Consolidar BASE GENERAL, respaldar corte, cerrar noviembre, generar candidato de PAGOS DICIEMBRE 2026 con conexiones y altas aplicadas. Publicación bajo autorización separada.

## 9. Estado de salida

- Arquitectura: APROBADA.
- Catálogo: cobertura económica verificada, encabezado T1 y restricciones técnicas pendientes.
- Ventas: fuente incorporada al mapa y esquema leído, no integrada en fórmulas.
- BASE GENERAL y cartera: avance estructural, cierre funcional parcial.
- Métodos, ventas/reactivaciones, paneles: certificación integral pendiente.
- Próxima acción: MT-03 ZELLE (NOV), sin repetir Discovery general ni pasar a octubre.
- No hay autorización de aplicación de pagos, recargas, cambios de datos ni despliegue. El único cambio autorizado en esta intervención es publicar este checkpoint documental.
