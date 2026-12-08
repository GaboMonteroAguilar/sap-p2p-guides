# Guía SAP P2P (Procure-to-Pay)

## 1. Flujo principal (MM + FI)

1. **Solicitud de pedido (PR)**: ME51N
2. **Pedido de compra (PO)**: ME21N, liberación ME28/ME29N
3. **Entrada de mercancías (GR)**: MIGO (mov. 101)
4. **Verificación de factura**: MIRO (three-way match: PO, GR, factura)
5. **Pago**: F110 (automático) o F-53
6. **Contabilización**: automática en FI (GR/IR, proveedores)

**Datos maestros:** proveedor (XK01/BP), material (MM01), registro info (ME11).
**Consultas:** ME2N, ME80FN, MB51, FBL1N.

## 2. Configuración (SPRO)

- **Estructura empresarial:** sociedad (OX02), centro (OX10), almacén (OX09), org. compras (OX08), grupo de compras (OME4)
- **Compras:** tipos de documento (OMEQ/OMH6), estrategia de liberación (OMGQ), categoría de imputación (OME9), esquema de precios (M/08), salida de mensajes (NACE)
- **Inventario:** clases de movimiento (OMJJ), tolerancias
- **Verificación de facturas:** tolerancias (OMR6), bloqueo de facturas, GR/IR
- **Determinación de cuentas:** OBYC, grupos de valoración (OMWD), clases de valoración (OMSK), áreas de valoración (OX14)
- **AP:** grupos de cuentas de proveedor (OBD3), condiciones de pago (OBB8), programa de pago (FBZP)

## 3. OBYC: determinación automática de cuentas

| Clave | Uso |
|---|---|
| BSX | Cuenta de existencias |
| WRX | GR/IR |
| GBB | Contrapartida de consumos, gastos, ajustes |
| PRD | Diferencias de precio |
| UMB / KDM | Diferencias de valoración / cambio |
| FRL / FRN | Fletes y gastos adicionales |

Ejemplo mov. 101: Debe BSX / Haber WRX. En MIRO: Debe WRX / Haber proveedor.
Simulación: `OMWB`. Error "cuenta no determinada": revisar OBYC.

### GBB: reglas de contabilización

| Regla | Uso | Mov. típico |
|---|---|---|
| VBR | Consumo a centro de coste | 201 |
| VNG | Pérdidas / diferencias | 701/702 |
| BSA | Saldos iniciales | 561 |
| AUF | Consumo a orden | 261 |
| VAX / VAY | Salida para entrega | 601 |
| ZOB | Entrada sin PO | 501 |

## 4. Movimiento 202 (reversa de 201)

- Debe BSX / Haber GBB-VBR
- MIGO mov. 202 o MBST (anulación exacta)
- Con precio móvil (V) usa el precio medio actual

## 5. OMJJ: clases de movimiento

Campos clave: indicador de movimiento, indicador de stock, clase reversa, indicador de consumo, regla de contabilización, campos de pantalla, imputación permitida.
Las clases estándar no se modifican: se copian a espacio de nombres Z. Autorización: `M_MSEG_BWA`.

## 6. Ejemplo: Z01 (consumo a proyecto/WBS)

1. OMJJ: copiar **201** como **Z01** y **202** como **Z02** (reversa)
2. Imputación **P**, PEP obligatorio, centro de coste oculto, indicador de consumo activo
3. OBYC GBB/VBR: cuenta de gasto/WIP por clase de valoración (o regla propia ZPR en OMWN)
4. Prueba en MIGO con *Simular → Contabilización*: Debe gasto/WIP proyecto, Haber BSX
5. Autorizaciones `M_MSEG_BWA` para Z01/Z02
6. Transportar con orden de customizing

**Errores frecuentes:** imputación P no permitida, PEP no liberado, cuenta no determinada.
