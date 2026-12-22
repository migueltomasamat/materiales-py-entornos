---
hide:
  - navigation
---

# UD4 · Uso de IDLE, consola Shell, sangrado, comentarios y editores externos

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA4](../../guia/resultados-aprendizaje/ra4.md)** (*Utiliza el IDLE básico de Python y la ventana Shell, introduciendo los principios de la escritura de software en Python.*, **20 %** del módulo) cubriendo `CE4a`–`CE4h`.

---

## 1. Trabajo en IDLE, consola Shell y escritura de instrucciones

**IDLE** (*Integrated Development and Learning Environment*) se distribuye junto a Python y ofrece una **ventana Shell (REPL)** para ejecutar instrucciones inmediatas y un editor de scripts. Desde la consola del sistema (`python3`) también podemos lanzar la Shell o ejecutar ficheros `.py`.

Reglas clave de escritura en Python:

- **Una instrucción por línea:** escribir múltiples instrucciones separadas por `;` es una mala praxis que empeora la legibilidad, el control de versiones y la depuración línea a línea.
- **Instrucciones multilínea:** cuando una expresión supera 79–88 caracteres se divide dentro de paréntesis `()`, corchetes `[]` o llaves `{}` (preferible a la barra invertida `\`).

<iframe class="anatomy-embed" src="../../assets/ud04/idle-shell-estilo-python.html" loading="lazy"></iframe>

## 2. Sangrado, comentarios y editores de texto externos

En Python el **sangrado** (4 espacios según PEP 8) delimita sintácticamente los bloques de código. Los **comentarios** (`#`) explican decisiones de negocio o restricciones no evidentes y los **docstrings** (`"""..."""`) documentan funciones y módulos accesibles con `help()`. Comprobar que un archivo creado en un **editor de texto externo** (Sublime Text, Notepad++, Geany, Nano) se ejecuta directamente en consola afianza que un programa Python es texto plano portable.

<iframe class="anatomy-embed" src="../../assets/ud04/sangrado-comentarios-buenas-practicas.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD4](../../ejercicios/ud04.md)
  - [Ejercicio 1 · Práctica en IDLE/Shell: líneas limpias, multilínea, sangrado y comentarios](../../ejercicios/ud04.md#ex1-idle-shell-multilinea-sangrado) (`CE4a`, `CE4b`, `CE4c`, `CE4d`, `CE4e`, `CE4f`, `CE4g`)
  - [Ejercicio 2 · Creación con editor externo no integrado y ejecución en consola](../../ejercicios/ud04.md#ex2-editor-externo-consola) (`CE4e`, `CE4f`, `CE4g`, `CE4h`)
- **Manual complementario:** [Instalación de Python 3.13, IDLE, VS Code y entornos virtuales con uv](../../recursos/manuales/instalacion-python-uv-ide.md)
- **Vídeo recomendado:** [UD4 · Uso de IDLE, consola Shell, sangrado, comentarios y editores externos](../../recursos/videos.md#ud04-video)
