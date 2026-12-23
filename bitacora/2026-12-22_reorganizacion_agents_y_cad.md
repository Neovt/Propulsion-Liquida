# Reorganización de AGENTS.md, carpeta `cad/` y estándar de commits

> **Autoría:** Vicente Torres
> **Redacción asistida por:** Gemini Helium
> **Fecha:** 2026-12-22 · **Estado:** borrador

## Objetivo y contexto

Se buscó ordenar el repositorio en tres frentes:

1. Que las instrucciones del proyecto se carguen automáticamente en **todas las herramientas de IA** (Claude Code, Codex, Antigravity, Cursor, Copilot, Gemini CLI, etc.) sin duplicar reglas.
2. Que el nombre de la carpeta 3D refleje que no solo contiene piezas impresas, sino también modelos de referencia y montajes (por ejemplo del extintor), y agrupar todo lo relacionado al inyector en un solo lugar.
3. Definir una convención simple de ramas y mensajes de commit legibles en la web de GitHub.

## Qué se hizo

### 1. Compatibilidad multi-IA (`AGENTS.md` + `CLAUDE.md`)

- Se movió el archivo principal de reglas de `CLAUDE.md` a [`../AGENTS.md`](../AGENTS.md), que es el estándar abierto leído automáticamente por Codex, Antigravity, Cursor, Windsurf, Copilot y Gemini CLI.
- Se dejó un archivo puente [`../CLAUDE.md`](../CLAUDE.md) de una sola línea:
  ```markdown
  @AGENTS.md
  ```
  Con esto, **Claude Code** importa `AGENTS.md` automáticamente. La dirección inversa (`@CLAUDE.md` dentro de `AGENTS.md`) no sirve en las demás herramientas porque la sintaxis `@archivo` es propia de Claude Code.
- Se actualizaron las referencias en [`../README.md`](../README.md) y [`README.md`](README.md) para apuntar a `AGENTS.md`.

### 2. Renombre `piezas/` → `cad/` y agrupación `cad/inyector/`

- Se renombró `piezas/` a [`../cad/`](../cad/README.md) porque el nombre anterior daba a entender que solo había piezas para imprimir en 3D, cuando la carpeta también alberga modelos de referencia, montajes (p. ej. extintor), generadores paramétricos y scripts de Fusion.
- Se agruparon los archivos relacionados con el inyector dentro de [`../cad/inyector/`](../cad/inyector/):
  - `inyector_impreso/`, `generar_inyector.py`, `calculo_inyector.py` (prototipo swirl en PETG para banco).
  - `elemento_inyector_v3/`, `elemento_inyector_v4/`, `elemento_inyector_v5/` (elemento inyector CNC con sus scripts de geometría, cálculo, verificación y Fusion).
- `mini_motor_v3/` se mantuvo separado en [`../cad/mini_motor_v3/`](../cad/mini_motor_v3/) porque corresponde a los parámetros geométricos del bosquejo de cámara + tobera De Laval, no al inyector.

### 3. Reglas de ramas y estándar de commits en `AGENTS.md`

Se agregó en [`../AGENTS.md`](../AGENTS.md) la sección **Ramas y estándar de commits**:

- Trabajar en rama propia (`<usuario>` o `<usuario>/<tema>`), no directo en `main`.
- Subir a `main` el código/firmware probado (o marcado como borrador sin probar), la versión vigente de cada conjunto CAD y las bitácoras que documentan decisiones o cambios importantes. Las pruebas descartables y micro-borradores se quedan en su rama.
- Mensajes de commit **breves (máximo 50 caracteres), sin prefijo con `:`**, un tema por commit, en presente/imperativo y con detalles extra en el cuerpo del mensaje para que el título se lea completo en GitHub junto a la carpeta.

## Nota sobre ramas remotas

Se renombró la rama remota `origin/trabajo/matydrox` → `origin/matydrox` (mismo commit `6ce94b6`, sin pérdida de archivos ni historial) y se dejó el aviso etiquetando a `@matydrox` en el Issue #1 de GitHub. Quien tenga esa rama en su PC debe correr:

```bash
git branch -m trabajo/matydrox matydrox
git fetch --prune
git branch --set-upstream-to=origin/matydrox matydrox
```

## Pendientes

- Actualizar las secciones antiguas de electrónica y piezas dentro de `AGENTS.md` (transductor Veto vs. XDB401 + ADS1115).
- Evaluar si las versiones antiguas del elemento inyector (`v3`, `v4`) siguen siendo necesarias en `main` o solo en el historial de Git.

## Archivos asociados

- [`../AGENTS.md`](../AGENTS.md)
- [`../CLAUDE.md`](../CLAUDE.md)
- [`../README.md`](../README.md)
- [`../cad/README.md`](../cad/README.md)
- [`README.md`](README.md)
