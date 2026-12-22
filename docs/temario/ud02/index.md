---
hide:
  - navigation
---

# UD2 · Fundamentos de Python, versiones, errores frecuentes y depuración

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA2](../../guia/resultados-aprendizaje/ra2.md)** (*Caracteriza elementos de la programación en Python, identificando los bloques fundamentales de construcción de un programa.*, **20 %** del módulo) cubriendo `CE2a`–`CE2g`.

---

## 1. Alto nivel, compilación vs interpretación y bloques de un programa

Python es un lenguaje de **alto nivel** con gestión automática de memoria y sintaxis expresiva. A diferencia de lenguajes compilados directamente a código máquina (`C`, `Rust`), **CPython** traduce primero el código fuente `.py` a **bytecode** (`.pyc`) y lo ejecuta en su máquina virtual (**PVM**). Todo programa bien estructurado se compone de bloques claros: importaciones, constantes, funciones/clases y punto de entrada protegido con `if __name__ == "__main__":`.

Respecto a las **versiones**, Python 2 alcanzó su fin de vida en 2020; el desarrollo moderno trabaja exclusivamente en **Python 3.11–3.13** (`print()` como función, división real `/`, Unicode por defecto, *f-strings*, *type hints*, `match/case` y tracebacks detallados).

<iframe class="anatomy-embed" src="../../assets/ud02/compilado-interpretado-cpython.html" loading="lazy"></iframe>

## 2. Errores frecuentes y depuración sistemática

Los fallos se dividen en **errores de sintaxis** (`SyntaxError`, `IndentationError`), **errores en tiempo de ejecución** (`TypeError`, `NameError`, `ValueError`, `IndexError`) y **errores lógicos** (el programa no falla pero calcula mal). La **depuración** mediante *breakpoints*, ejecución paso a paso e inspección de variables (`VS Code`, `PyCharm` o `breakpoint()`/`pdb`) permite localizar la causa raíz y documentar el código antes y después de la corrección.

<iframe class="anatomy-embed" src="../../assets/ud02/errores-depuracion-practica.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD2](../../ejercicios/ud02.md)
  - [Ejercicio 1 · Compilado vs interpretado, versiones de Python y anatomía de script](../../ejercicios/ud02.md#ex1-comparativa-versiones-bloques) (`CE2a`, `CE2b`, `CE2c`, `CE2d`)
  - [Ejercicio 2 · Depuración guiada de errores de sintaxis, ejecución y lógica](../../ejercicios/ud02.md#ex2-auditoria-depuracion-antes-despues) (`CE2e`, `CE2f`, `CE2g`)
- **Manual complementario:** [Instalación de Python 3.13, IDLE, VS Code y entornos virtuales con uv](../../recursos/manuales/instalacion-python-uv-ide.md)
- **Vídeo recomendado:** [UD2 · Fundamentos de Python, versiones, errores frecuentes y depuración](../../recursos/videos.md#ud02-video)
