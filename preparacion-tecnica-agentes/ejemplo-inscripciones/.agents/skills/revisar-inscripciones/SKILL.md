---
name: revisar-inscripciones
description: Revisar un CSV de inscripciones a comisiones, detectar duplicados y datos faltantes, y crear un resumen verificable. Usar cuando el usuario pida organizar, validar o limpiar inscripciones del proyecto.
---

# Skill: revisar inscripciones

## Cuándo utilizarla
Cuando te pidan revisar, ordenar o validar un listado de inscripciones en formato CSV.

## Qué necesitás
- El archivo `inscripciones-ejemplo.csv` u otro CSV que indique el usuario.
- Las reglas del `AGENTS.md` del proyecto.

## Pasos
1. Leer el archivo de entrada sin modificarlo.
2. Verificar que existan las columnas `nombre`, `email` y `comision`. Si falta alguna, informarlo antes de continuar.
3. Detectar duplicados cuando dos filas tengan el mismo correo, ignorando mayúsculas y espacios exteriores.
4. Conservar la primera aparición de cada correo repetido y registrar qué filas quedaron fuera. No combinar registros en silencio.
5. Si el correo está vacío, conservar esa fila como pendiente de revisión. No agrupar entre sí los correos vacíos.
6. Señalar valores faltantes sin inventarlos.
7. Guardar `resultados/inscripciones-revisadas.csv` y `resultados/resumen.md`. Si la carpeta no existe, crearla.
8. Informar cuántas filas había, cuántas se conservaron, qué duplicados se detectaron y qué datos faltan.

## Resultado correcto
- El original no se altera.
- El CSV resultante mantiene una fila por registro conservado.
- Los datos faltantes y duplicados aparecen explicados en el resumen.
- No se envían correos ni se publican datos.
