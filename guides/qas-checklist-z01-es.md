# Checklist de pruebas en QAS: Z01/Z02

## 0. Antes de probar
- [ ] `STMS`: orden importada con RC 0 o 4
- [ ] Cuentas G/L creadas en QAS (FS00) y asignadas en OBYC (GBB/VBR)
- [ ] Datos de prueba: material con stock, PEP liberado, centro y almacén válidos
- [ ] Usuario de prueba con `M_MSEG_BWA` para Z01/Z02

## 1. Configuración
- [ ] `OMJJ`: Z01 y Z02 existen; Z02 es la reversa de Z01
- [ ] `OBYC` → GBB: regla con cuenta por clase de valoración
- [ ] `OMWB`: simulación sin "cuenta no determinada"

## 2. Casos de prueba (MIGO)

| # | Caso | Resultado esperado | Nº documento | OK |
|---|---|---|---|---|
| 1 | Z01 con PEP válido | Debe gasto/WIP, Haber BSX | | [ ] |
| 2 | Z01 sin PEP | Error de campo obligatorio | | [ ] |
| 3 | Z01 con PEP no liberado | Error de estado | | [ ] |
| 4 | Z01 sin stock suficiente | Error o stock negativo según config. | | [ ] |
| 5 | Z02 contra documento Z01 | Asiento inverso, stock restituido | | [ ] |
| 6 | MBST sobre Z01 | Reversa exacta | | [ ] |
| 7 | Usuario sin autorización | Error `M_MSEG_BWA` | | [ ] |

## 3. Verificaciones
- [ ] `MB51`: documento de material
- [ ] `FB03`: asiento contable (cuentas e importes)
- [ ] `CJI3` / `CN43N`: costes reales en el PEP
- [ ] `MMBE`: stock actualizado

## 4. Cierre
- [ ] Evidencias guardadas (capturas, nº de documentos)
- [ ] Aprobación del usuario clave
- [ ] Solicitud de importación a PRD (Basis) con orden y evidencias
