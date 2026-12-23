# CAD — IGNIS

> **Autoría:** Matías Morales (matydrox)
> **Redacción asistida por:** Claude (Opus 5.5)
> **Fecha:** 2026-11-27 · **Estado:** borrador
> **Editado por:** Gemini Helium (asistido), 2026-12-22 — renombra `piezas/` → `cad/` y agrupa el inyector en `cad/inyector/`

Modelos 3D, montajes, referencias geométricas (por ejemplo del extintor para verificar encajes y visualizaciones), archivos de fabricación (STL), generadores paramétricos y scripts de Fusion. Se usa **`cad/`** en lugar de `piezas/` porque no todo lo que vive aquí está pensado para imprimirse en 3D.

Las versiones anteriores se conservan para que las bitácoras sigan enlazando a lo que se describió en su momento. **La versión vigente de cada conjunto está marcada abajo.**

## Proto-tanque (piezas impresas provisorias, máx. 8 bar)

| Archivo | Pieza | Estado |
|---|---|---|
| [`P1_adaptador_M30_R14.stl`](P1_adaptador_M30_R14.stl) | Adaptador del cuello M30×1,5 → R1/4 BSPT, sello con o-ring 31×2 | Diseñado; uso pendiente |
| [`P2_niple_R14_R14.stl`](P2_niple_R14_R14.stl) | Niple R1/4 BSPT macho–macho (cruz → solenoide) | **En uso.** Reimpreso más macizo en PETG para la prueba del 27-11; sin fugas hasta ~1,8 bar |
| [`generar_piezas.py`](generar_piezas.py) | Generador paramétrico de P1 y P2 (numpy) | — |

La versión más maciza de P2 que se usó el 27-11 se preparó fuera de este repositorio. Conviene subir aquí su STL o sus parámetros.

## Inyector (`cad/inyector/`)

Prototipo swirl impreso y elemento inyector CNC (swirl simplex, compatible con el banco del Allison 250):

| Ruta | Estado |
|---|---|
| [`inyector/elemento_inyector_v5/`](inyector/elemento_inyector_v5/) | **Vigente.** Brida de la punta Ø26 que cubre la arandela de cobre; 15 g/s a 7,5 bar (teórico); herramienta mínima Ø2 |
| [`inyector/elemento_inyector_v4/`](inyector/elemento_inyector_v4/) | Superada por v5. Entrada macho M12×1,5 24°, sellos de cobre |
| [`inyector/elemento_inyector_v3/`](inyector/elemento_inyector_v3/) | Superada. Tenía la entrada hembra y una ranura sin sellar |
| [`inyector/inyector_impreso/`](inyector/inyector_impreso/), [`inyector/generar_inyector.py`](inyector/generar_inyector.py), [`inyector/calculo_inyector.py`](inyector/calculo_inyector.py) | Prototipo swirl R1/4 BSPT en PETG, hex 17, para probar en el banco; ver bitácora del 26-11 |

Cada carpeta del elemento contiene:
- `geom_vN.py`: geometría;
- `calculo_vN.py`: caudal y calibración;
- `verificar_vN.py`: verificación independiente por vóxeles;
- `plantilla_vN.py` y `fusion/`: script para generar el modelo en Fusion.

## Mini motor (`cad/mini_motor_v3/`)

| Ruta | Estado |
|---|---|
| [`mini_motor_v3/motor_v3.json`](mini_motor_v3/motor_v3.json) | Parámetros geométricos de referencia del bosquejo de cámara + tobera De Laval v3 (diámetro de cámara 56 mm, garganta 17,0 mm, salida 20,5 mm, 7 puertos de gas Ø2,0 mm). El bosquejo vigente lo genera el script de v5 |
