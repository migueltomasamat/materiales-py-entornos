---
hide:
  - navigation
---

# UD3 · Evaluación de IDEs, editores de código y frameworks en Python

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA3](../../guia/resultados-aprendizaje/ra3.md)** (*Evalúa entornos de trabajo para el desarrollo de aplicaciones en Python, indicando sus diferencias y áreas específicas de trabajo.*, **20 %** del módulo) cubriendo `CE3a`–`CE3e`.

---

## 1. IDEs y editores de código en Python

Seleccionar el entorno de trabajo depende del tipo de desarrollo y los recursos disponibles:

| Herramienta | Tipo | Puntos fuertes | Uso recomendado |
| :--- | :--- | :--- | :--- |
| **IDLE** | Entorno básico oficial | Incluido con Python, shell inmediata | Aprendizaje inicial y pruebas rápidas |
| **VS Code** | Editor extensible | Ligero, Pylance, Ruff, Jupyter, Docker/SSH | Desarrollo general, web, datos y proyectos mixtos |
| **PyCharm** | IDE dedicado | Refactoring profundo, BD y Django integrados | Proyectos medianos/grandes puramente Python |
| **JupyterLab / Spyder** | Entorno científico | Celda interactiva, gráficos y visor de arrays | Exploración de datos y prototipado científico |
| **Editores ligeros (Nano/Vim/Sublime)** | Editor texto | Arranque instantáneo en servidores sin GUI | Administración remota y scripts rápidos |

<iframe class="anatomy-embed" src="../../assets/ud03/ides-editores-python.html" loading="lazy"></iframe>

## 2. Ventajas de los frameworks y análisis de software real

Un **framework** (`Django`, `FastAPI`, `Flask`, `pytest`, `Scrapy`) proporciona una arquitectura probada, gestión de seguridad y convenciones compartidas que evitan reinventar infraestructura básica. Analizar proyectos reales de código abierto evidencia cómo la combinación de un buen IDE/IDLE, `pyproject.toml` y frameworks maduros eleva la calidad y mantenibilidad del software.

<iframe class="anatomy-embed" src="../../assets/ud03/ecosistema-frameworks-python.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD3](../../ejercicios/ud03.md)
  - [Ejercicio 1 · Matriz comparativa de IDEs, editores y frameworks Python](../../ejercicios/ud03.md#ex1-comparativa-ides-editores-frameworks) (`CE3a`, `CE3b`, `CE3c`, `CE3d`)
  - [Ejercicio 2 · Auditoría de un proyecto open source real en Python](../../ejercicios/ud03.md#ex2-analisis-proyecto-real-python) (`CE3c`, `CE3e`)
- **Manual complementario:** [Instalación de Python 3.13, IDLE, VS Code y entornos virtuales con uv](../../recursos/manuales/instalacion-python-uv-ide.md)
- **Vídeo recomendado:** [UD3 · Evaluación de IDEs, editores de código y frameworks en Python](../../recursos/videos.md#ud03-video)
