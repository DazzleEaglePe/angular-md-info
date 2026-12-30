# angular-md-info

Instrucciones (`.instructions.md`) para que un asistente de código escriba Angular 20 con buena arquitectura y calidad, y el material de referencia usado para armarlas.

## Contenido

- `angular-20/` — archivos propios, pensados para Angular 20:
  - `angular20.instructions.md`: convenciones y límites de versión.
  - `angular20-architecture-quality.instructions.md`: arquitectura y calidad de código.
  - `angular20-error-prevention.instructions.md`: errores comunes a evitar.
  - `angular20-performance.instructions.md`: reglas de rendimiento.
- `referencias/` — material de terceros, sin modificar, solo como fuente:
  - `angular-docs-v20/`: documentación oficial de Angular, tag `20.3.15` (extracto de `angular/angular`, licencia MIT, ver `LICENSE`).
  - `angular-dev-v20/`: `guidelines.md` oficial de Angular v20.
  - `angular-dev-v22-NO-USAR/`: guía oficial de Angular 22. No aplica a un proyecto en Angular 20.
  - `awesome-copilot/`: selección de instructions, skills y agents de [github/awesome-copilot](https://github.com/github/awesome-copilot) (licencia MIT).

## Notas

- Estado de APIs en Angular 20: `resource()` y `httpResource()` son experimentales; zoneless es estable desde 20.2; Signal Forms no existe en 20.x.
- Las reglas propias se derivaron de la documentación oficial y no se probaron todavía con GitHub Copilot.
