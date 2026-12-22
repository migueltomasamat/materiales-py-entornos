---
hide:
  - navigation
---

# UD5 · Sintaxis básica, operadores y tipos de datos simples y complejos

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA5](../../guia/resultados-aprendizaje/ra5.md)** (*Aplica la sintaxis y operadores y tipos simples y complejos en Python, escribiendo instrucciones básicas y verificando sus resultados.*, **20 %** del módulo) cubriendo `CE5a`–`CE5f`.

---

## 1. Tipos de datos simples y complejos

Python posee **tipado dinámico** (las variables referencian objetos de cualquier tipo) y **tipado fuerte** (no realiza conversiones implícitas peligrosas como sumar texto y número). Los tipos fundamentales se agrupan en:

- **Simples:** `int`, `float`, `bool`, `str` y `None`.
- **Complejos (colecciones):** `list` (ordenada y mutable), `tuple` (ordenada e inmutable), `set` (sin duplicados y operaciones conjuntistas) y `dict` (pares clave-valor con acceso $O(1)$).

<iframe class="anatomy-embed" src="../../assets/ud05/tipos-datos-python.html" loading="lazy"></iframe>

## 2. Operadores y operaciones entre tipos iguales y distintos

Los operadores de Python abarcan **aritméticos** (`+`, `-`, `*`, `/`, `//`, `%`, `**`), **asignación** (`=`, `+=`, `*=`), **comparación** (`==`, `!=`, `<`, `<=`, `>`, `>=`, con soporte de encadenamiento `0 <= x <= 10`), **lógicos** (`and`, `or`, `not` con cortocircuito), **pertenencia** (`in`, `not in`) e **identidad** (`is`, `is not`). Al combinar tipos distintos, Python promociona `int` con `float`, admite multiplicación de secuencias por enteros (`'-' * 20`) y exige conversión explícita (`int()`, `float()`, `str()`, `list()`, `set()`) en el resto de casos.

<iframe class="anatomy-embed" src="../../assets/ud05/operadores-conversion-tipos.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD5](../../ejercicios/ud05.md)
  - [Ejercicio 1 · Laboratorio de operadores, tipos simples y colecciones](../../ejercicios/ud05.md#ex1-operadores-tipos-simples-complejos) (`CE5a`, `CE5b`, `CE5c`, `CE5d`, `CE5e`)
  - [Ejercicio 2 · Operaciones entre tipos iguales y distintos con conversión segura](../../ejercicios/ud05.md#ex2-operaciones-entre-tipos-conversion) (`CE5d`, `CE5e`, `CE5f`)
- **Manual complementario:** [Instalación de Python 3.13, IDLE, VS Code y entornos virtuales con uv](../../recursos/manuales/instalacion-python-uv-ide.md)
- **Vídeo recomendado:** [UD5 · Sintaxis básica, operadores y tipos de datos simples y complejos](../../recursos/videos.md#ud05-video)
