# Fase 1 — Specify: Especificación de Requisitos

## 1. Identificación del módulo
* **Proceso empresarial:** Automatización de control de inventario y alertas de stock mínimo para PYME.
* **Iteración (Scrum):** Sprint 1 — Módulo base de gestión de inventario.
* **Responsable:** Equipo investigador (Programación IV, UNAB Regional San Miguel).
* **Fecha:** 1 de diciembre de 2026.

## 2. Objetivo funcional
Proveer un módulo de control de inventario que permita registrar productos, procesar entradas y salidas de mercancía, emitir alertas automáticas cuando un producto alcance o baje de su stock mínimo y conservar un historial auditable de cada movimiento, garantizando el cumplimiento estricto de las reglas del negocio.

## 3. Actores / Roles
| Rol | Descripción | Operaciones permitidas |
|---|---|---|
| Administrador de inventario | Encargado del catálogo y supervisión de existencias | Registrar productos, consultar reportes y revisar alertas |
| Operador de bodega | Personal operativo que registra movimientos diarios | Registrar entradas, registrar salidas y consultar historial |

## 4. Reglas de negocio (obligatorias)
* **RN-01 (Unicidad de código):** Cada producto se identifica por un `codigo` único no vacío; no se permite registrar un código ya existente.
* **RN-02 (Valores no negativos):** El `precio`, el `stock` inicial y el `stock_minimo` deben ser mayores o iguales a cero (`>= 0`). Las cantidades de entrada o salida deben ser estrictamente positivas (`> 0`).
* **RN-03 (Control de existencias en salidas):** No se permite registrar una salida cuya cantidad supere el `stock` disponible del producto.
* **RN-04 (Alerta automática de stock mínimo):** Todo producto cuyo `stock` actual sea menor o igual a su `stock_minimo` (`stock <= stock_minimo`) debe aparecer en el listado de alertas de reposición.
* **RN-05 (Trazabilidad de movimientos):** Cada entrada o salida exitosa debe generar un registro inmutable en el historial con `producto_codigo`, `tipo` (`ENTRADA` o `SALIDA`), `cantidad`, `usuario` y marca temporal (`fecha_hora` en formato ISO 8601).

## 5. Criterios de aceptación verificables
| ID | Regla | Escenario (Dado / Cuando / Entonces) |
|---|---|---|
| CA-01 | RN-01 | **Dado** un producto registrado con código `P001`, **cuando** se intenta registrar otro producto con código `P001`, **entonces** el sistema rechaza la operación con una excepción explícita y conserva intacto el producto original. |
| CA-02 | RN-02 | **Dado** un intento de registrar un producto con precio `-5.0` o stock `-1`, **cuando** se invoca el registro, **entonces** el sistema rechaza la operación con un error de validación. |
| CA-03 | RN-02 | **Dado** un producto existente `P001`, **cuando** se registra una entrada o salida con cantidad `0` o `-3`, **entonces** el sistema rechaza la operación sin alterar el stock. |
| CA-04 | RN-03 | **Dado** un producto `P001` con `stock = 5`, **cuando** se intenta registrar una salida de `8` unidades, **entonces** la operación se bloquea con error de stock insuficiente y el stock permanece en `5`. |
| CA-05 | RN-04 | **Dado** un producto `P001` con `stock = 6` y `stock_minimo = 5`, **cuando** se registra una salida de `2` unidades (quedando `stock = 4`), **entonces** `P001` aparece automáticamente en el reporte de alertas de stock mínimo. |
| CA-06 | RN-05 | **Dado** un producto `P001` al que se registra una entrada de `5` y una salida de `2` por el usuario `"operador1"`, **cuando** se consulta el historial, **entonces** existen exactamente 2 registros con tipo, cantidad, usuario y marca temporal ISO 8601. |

## 6. Fuera de alcance
* No incluye persistencia en base de datos externa ni interfaz gráfica web en esta iteración (el módulo expone una API de servicios en Python limpia y desacoplada).
* No incluye facturación electrónica, gestión de impuestos ni autenticación de usuarios.
