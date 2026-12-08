# Landeo (landed cost) en SAP: incrementables

Sumar al costo del material los gastos de importación (flete, seguro, aduana, aranceles, agente aduanal) para que el inventario quede valorado a costo "landed".

## Opción A: costos planificados (en el PO)

1. Esquema de cálculo `M/08` con condiciones de costo de entrega (ej. FRA1 flete, FRB1 seguro, condiciones Z para arancel).
2. En **ME21N** → *Condiciones*: captura la condición por el importe esperado.
3. En **MIGO (101)**: el costo se capitaliza en inventario (**BSX**); la contrapartida va a **FRN** (gastos adicionales) o **FRL** (flete).
4. En **MIRO**: factura del proveedor de flete/aduana contra su propio PO, o contra el PO de la mercancía.

## Opción B: costos no planificados

- En **MIRO** → pestaña *Costos de entrega no planificados*: se captura el importe y se distribuye al valor del material.
- Se permite en la configuración de verificación de facturas (`OMR6`/`OMRM`).

## Configuración (SPRO)

- Tipos de condición: `OV56` / `M/06`
- Esquema de cálculo: `M/08`
- Cuentas en **OBYC**: BSX, FRN, FRL, PRD (si hay precio estándar)
- Clase y grupo de valoración por material

## Puntos de control

- **Precio estándar (S):** el landeo genera diferencias de precio (PRD).
- **Precio móvil (V):** se suma al valor del stock.
- Verificar con `MB51` y `FB03`.
