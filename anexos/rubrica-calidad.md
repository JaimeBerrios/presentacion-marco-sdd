# Rúbrica Analítica de Evaluación Comparativa: Sin SDD vs. Con SDD

Evaluación aplicada por el equipo investigador sobre los dos escenarios del caso práctico de automatización de control de inventario (`caso-practico/sin-sdd/` y `caso-practico/con-sdd/`), ejecutada en entorno controlado (Python 3 estándar, Linux, `unittest`).

> **Nota metodológica:** Para evitar que los criterios propios de artefactos SDD inflen artificialmente la brecha, la puntuación se desglosa en **Bloque A: Calidad funcional y estructural del producto (0–12 puntos)** y **Bloque B: Calidad del proceso y verificabilidad (0–6 puntos)**. Asimismo, se reconoce como limitación de validez interna la asimetría en el nivel de detalle inicial entre la instrucción libre (*sin SDD*) y la especificación formal (*con SDD*).

## 1. Resultados comparativos por bloque

| # | Bloque / Criterio de calidad técnica (0–3) | Sin SDD | Con SDD | Observaciones / Evidencia |
|---|---|---|---|---|
| | **Bloque A. Calidad funcional y estructural del producto (máx. 12 pts)** | | | |
| 1 | **Cumplimiento de reglas de negocio** (RN-01 a RN-05) | 0 | 3 | Sin SDD incumple 5/5 reglas (duplicados, negativos, sobregiro, sin alertas ni historial). Con SDD cumple 5/5. |
| 2 | **Respeto al alcance y ausencia de ambigüedades** | 1 | 3 | Sin SDD acopla lógica en diccionario global y consola. Con SDD acota el alcance de `01-specify.md`. |
| 3 | **Validaciones y manejo explícito de errores** | 0 | 3 | Sin SDD no valida precios, cantidades ni sobregiros. Con SDD implementa excepciones tipadas en `exceptions.py`. |
| 4 | **Estructura y modularidad del código** | 1 | 3 | Sin SDD usa archivo monolítico. Con SDD separa `exceptions.py`, `models.py`, `service.py` y `test_inventario.py`. |
| | **Subtotal Producto (máx. 12 puntos)** | **2 / 12 (16.7%)** | **12 / 12 (100.0%)** | **Mejora de +10 puntos en el producto de software** |
| | **Bloque B. Calidad del proceso y verificabilidad (máx. 6 pts)** | | | |
| 5 | **Trazabilidad requisito → código → prueba** | 0 | 3 | Sin SDD carece de mapeo. Con SDD registra matriz completa CA-01 a CA-06. |
| 6 | **Pruebas de aceptación verificables** | 0 | 3 | Sin SDD tiene 0 pruebas. Con SDD ejecuta 6/6 pruebas automatizadas `unittest` (`OK`, 0.001 s). |
| | **Subtotal Proceso (máx. 6 puntos)** | **0 / 6 (0.0%)** | **6 / 6 (100.0%)** | **Criterios directamente vinculados a artefactos SDD** |
| | **Puntaje total (máx. 18 puntos)** | **2 / 18 (11.1%)** | **18 / 18 (100.0%)** | **Diferencia favorable a SDD: +16 puntos (+88.9 pp)** |

## 2. Descriptores observables por nivel (0 a 3 puntos)

| Criterio | 0 (Incumple) | 1 (Insuficiente) | 2 (Parcial) | 3 (Completo) |
|---|---|---|---|---|
| **1. Reglas de negocio (RN-01..05)** | Incumple las 5 reglas evaluadas. | Cumple 1–2 reglas con omisiones críticas. | Cumple 3–4 reglas con fallas menores. | Cumple 5/5 reglas sin incumplimientos. |
| **2. Respeto al alcance** | Inventa funciones o ignora el proceso solicitado. | Cumple el flujo básico pero acopla salidas o asume datos no pedidos. | Respeta el alcance principal con detalles menores fuera de contrato. | Respeta estrictamente el alcance y exclusiones definidas. |
| **3. Validaciones y errores** | Sin validaciones; permite estados inválidos o negativos. | Valida solo casos básicos con mensajes genéricos. | Valida la mayoría de entradas pero omite algún caso límite. | Valida todas las entradas y reglas con excepciones tipadas. |
| **4. Modularidad del código** | Código desordenado en un bloque sin funciones claras. | Archivo monolítico con estado global acoplado a consola. | Separa funciones pero mezcla responsabilidades o datos. | Arquitectura modular desacoplada (excepciones, modelos, servicio, pruebas). |
| **5. Trazabilidad req.–código–prueba** | Sin vínculo entre requisitos, funciones y pruebas. | Comentarios aislados sin matriz de correspondencia. | Mapeo parcial de algunos requisitos a código o pruebas. | Matriz completa CA-01..CA-06 vinculada a componente y prueba. |
| **6. Pruebas verificables** | 0 pruebas automatizadas. | Pruebas incompletas o que fallan al ejecutarse. | Pruebas ejecutables que cubren parcialmente los criterios. | Suite automatizada reproducible con 100 % de casos definidos aprobados. |

## 3. Indicadores cuantitativos complementarios

| Métrica | Sin SDD | Con SDD |
|---|---|---|
| Reglas de negocio incumplidas o ausentes (de 5) | 5 | 0 |
| Criterios de aceptación verificados en el caso (de 6) | 0 / 6 (0.0%) | 6 / 6 (100.0%) |
| Pruebas automatizadas ejecutables (`unittest`) | 0 | 6 |
| Dependencias externas de terceros | 0 | 0 |
