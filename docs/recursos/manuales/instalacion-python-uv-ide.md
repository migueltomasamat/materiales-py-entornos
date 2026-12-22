# Instalación de Python 3.13, IDLE, VS Code y entornos virtuales con uv

## Comprobación y entorno aislado con `uv`

```bash
python3 --version
uv init proyecto-5098 --python 3.13
cd proyecto-5098
uv add --dev ruff pytest
uv run python -c "print('Python 3.13 operativo')"
```

## Convenciones esenciales de estilo (PEP 8)

- **Sangrado:** 4 espacios por nivel (nunca mezclar tabuladores y espacios).
- **Una sentencia por línea:** mejora legibilidad, *diffs* en Git y puntos de ruptura en el depurador.
- **Nombres descriptivos:** `snake_case` para variables/funciones y `MAYUSCULAS` para constantes.

[&larr; Volver a Manuales prácticos](index.md)
