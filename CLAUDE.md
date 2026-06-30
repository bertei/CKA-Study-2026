# CLAUDE.md — Instrucciones para corrección de practica.md

## Cómo corregir los archivos practica.md

Cuando el usuario entrega un `practica.md` completado para corrección:

### Mantener siempre
- Los comandos que el usuario ejecutó y pegó como resultado.
- El output de terminal que copió (puede simplificarse si es muy largo, pero no eliminarse).
- La respuesta escrita del usuario, aunque esté incompleta o parcialmente incorrecta.

### Cómo simplificar sin borrar
- Si el output de un comando es muy extenso, se puede recortar mostrando solo las líneas relevantes con `...` para indicar que hay más.
- El texto libre del usuario (explicaciones con sus palabras) se puede limpiar ortográficamente pero se mantiene el contenido.

### Formato de corrección por ejercicio
Para cada ejercicio, mantener la respuesta del usuario y agregar debajo un bloque de corrección con este formato:

```
> **Correcto.** ✓
```
o
```
> **Corrección:** [explicación de qué estuvo mal y por qué]
```

No reemplazar la respuesta del usuario con la "respuesta correcta". Agregar la corrección encima o debajo de lo que el usuario escribió, no en lugar de ello.

### Lo que NO hacer
- No borrar los comandos que el usuario aplicó aunque sean redundantes o haya un camino más corto.
- No reescribir los ejercicios desde cero eliminando las respuestas.
- No resumir el trabajo del usuario en una sola línea ("hizo el ejercicio correctamente") sin mostrar lo que hizo.

### Razón
El usuario usa los archivos de practica.md como material de repaso. Ver sus propios comandos y outputs le ayuda a recordar cómo resolvió cada ejercicio. Las correcciones son anotaciones sobre ese trabajo, no un reemplazo.
