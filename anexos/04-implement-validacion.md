# Fase 4 — Implement y Validación: Trazabilidad y Evidencias

## 1. Matriz de trazabilidad (Requisito → Código → Prueba)

| Criterio | Regla | Archivo y componente implementado | Prueba automatizada | Resultado |
|---|---|---|---|---|
| CA-01 | RN-01 | `src/service.py`: `InventarioService.registrar_producto` | `test_ca01_rechaza_codigo_duplicado` | **Cumple** |
| CA-02 | RN-02 | `src/models.py`: `Producto.__post_init__` | `test_ca02_rechaza_precio_o_stock_negativo` | **Cumple** |
| CA-03 | RN-02 | `src/service.py`: `_validar_cantidad_y_usuario` | `test_ca03_rechaza_movimiento_con_cantidad_no_positiva` | **Cumple** |
| CA-04 | RN-03 | `src/service.py`: `InventarioService.registrar_salida` | `test_ca04_bloquea_salida_mayor_al_stock_disponible` | **Cumple** |
| CA-05 | RN-04 | `src/models.py`: `en_alerta_stock` / `src/service.py`: `obtener_alertas_stock_minimo` | `test_ca05_genera_alerta_al_alcanzar_o_bajar_stock_minimo` | **Cumple** |
| CA-06 | RN-05 | `src/models.py`: `Movimiento` / `src/service.py`: `obtener_historial` | `test_ca06_registra_historial_auditable_con_iso8601` | **Cumple** |

## 2. Lista de verificación técnica (Definición de Terminado + SDD)
* [x] Todas las reglas de negocio de `01-specify.md` (RN-01 a RN-05) están implementadas y verificadas.
* [x] La arquitectura modular y el stack sin dependencias externas coinciden con `02-plan.md`.
* [x] Todas las tareas de `03-tasks.md` (T-01 a T-05) están completas sin funciones inventadas fuera de alcance.
* [x] Las 6 pruebas de aceptación se ejecutaron con `python3 -m unittest discover -s src -t . -v` y pasaron sin errores (`OK`).
* [x] El manejo de errores con excepciones tipadas impide estados inconsistentes (duplicados, valores negativos, sobregiro de stock).
* [x] La lógica de negocio está completamente desacoplada de la consola (`print`/`input`).

## 3. Evidencia de ejecución de pruebas
```text
$ python3 -m unittest discover -s src -t . -v
test_ca01_rechaza_codigo_duplicado ... ok
test_ca02_rechaza_precio_o_stock_negativo ... ok
test_ca03_rechaza_movimiento_con_cantidad_no_positiva ... ok
test_ca04_bloquea_salida_mayor_al_stock_disponible ... ok
test_ca05_genera_alerta_al_alcanzar_o_bajar_stock_minimo ... ok
test_ca06_registra_historial_auditable_con_iso8601 ... ok

----------------------------------------------------------------------
Ran 6 tests in 0.001s

OK
```
