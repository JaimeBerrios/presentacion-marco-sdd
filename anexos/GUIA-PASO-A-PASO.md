# Guía Paso a Paso para Trabajar con el Marco SDD

Sigue este flujo cada vez que inicies un módulo nuevo o un *sprint* asistido por inteligencia artificial.

---

## Paso 1 — Preparar la carpeta del módulo
1. Copia la carpeta `plantillas/` a una ruta de tu proyecto (por ejemplo, `specs/modulo-facturacion/`).
2. Revisa que tu asistente de IA tenga cargadas las reglas de [INSTRUCCIONES-IA.md](INSTRUCCIONES-IA.md).

## Paso 2 — Fase 1: Specify (`01-specify.md`)
* Escribe el objetivo funcional en 2–3 líneas.
* Define al menos **5 reglas de negocio explícitas (`RN-01`, `RN-02`, ...)** sin lenguaje ambiguo (evita frases como *"debe ser rápido"* o *"manejar bien los errores"*).
* Convierte cada regla en uno o más **criterios de aceptación (`CA-01`, `CA-02`, ...)** usando el formato *Dado / Cuando / Entonces*.
* Completa la sección **Fuera de alcance** para frenar que la IA agregue código innecesario.
* **Criterio para avanzar:** Otra persona del equipo puede leer `01-specify.md` y entender exactamente cuándo el software funciona y cuándo falla.

## Paso 3 — Fase 2: Plan (`02-plan.md`)
* Fija el lenguaje, framework y herramientas de prueba exactas.
* Dibuja la estructura de carpetas para separar modelos, servicios/reglas de negocio, interfaz y pruebas.
* Especifica el modelo de datos y sus restricciones técnicas (`>= 0`, único, no nulo, inmutable).
* **Criterio para avanzar:** Queda claro dónde vivirá cada responsabilidad y qué librerías están permitidas.

## Paso 4 — Fase 3: Tasks (`03-tasks.md`)
* Divide el plan en tareas pequeñas (`T-01`, `T-02`, `T-03`, ...) en orden lógico: estructura/excepciones → modelos → lógica de negocio → interfaz/API → pruebas automatizadas.
* Vincula cada tarea con las reglas `RN-XX` o criterios `CA-XX` que satisface.

## Paso 5 — Fase 4: Implement y Validación (`04-implement-validacion.md`)
* Pide a la IA implementar **una tarea a la vez**, verificando el código antes de pasar a la siguiente.
* Ejecuta la suite de pruebas automatizadas y registra cada resultado en la **matriz de trazabilidad** (*Requisito → Código → Prueba*).
* Completa la lista de verificación técnica (*Definición de Terminado + SDD*) y califica la entrega con [evaluacion/rubrica-calidad.md](evaluacion/rubrica-calidad.md).

> **Referencia práctica:** Puedes consultar un flujo completo ya ejecutado en `caso-practico/con-sdd/` y compararlo con la línea base sin metodología en `caso-practico/sin-sdd/`.
