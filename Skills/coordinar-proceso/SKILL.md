---
name:          coordinar-proceso
description:   Instrucciones para coordinar el proceso completo de atención a una reclamación de principio a fin
---

# Cómo coordinar el proceso completo de atención a una reclamación

Este skill orquesta todos los demás skills en el orden correcto. Cuando recibas un caso (por ejemplo: «Atiende el caso wa-01»), sigue estos pasos en orden sin saltarte ninguno.

---

## Paso 1 — Obtener los mensajes del caso

Usa el skill `obtener-mensajes`.

- Descarga todos los ficheros del caso a `/tmp/ID/`.
- Comprueba qué ficheros están disponibles: `meta.json`, `mensaje.txt`, `audio.mp3`, `imagen-*.jpg`.
- Lee `meta.json` para obtener la hora y el teléfono del cliente.
- **No continúes si la descarga falla.**

---

## Paso 2 — Extraer los datos del cliente

Usa el skill `extraer-datos`.

- Aplícalo sobre el contenido de `mensaje.txt` (si existe).
- Obtén los datos identificativos: nombre, email, teléfono, DNI/NIF, matrícula, dirección, etc.
- Si no hay `mensaje.txt` (solo audio o imagen), toma los datos disponibles de `meta.json`.

---

## Paso 3 — Medir el nivel de enfado

Usa el skill `medir-enfado`.

- Aplícalo sobre el contenido de `mensaje.txt`.
- Obtén el nivel de enfado: `bajo`, `medio` o `alto`.
- Si no hay `mensaje.txt`, asigna el nivel `medio` por defecto.

---

## Paso 4 — Confeccionar la respuesta

Usa el skill `confeccionar-respuesta`.

- Pásale el texto de la reclamación, los datos del cliente del paso 2 y el nivel de enfado del paso 3.
- La respuesta quedará guardada en `/tmp/respuesta.txt`.
- **No continúes si la generación de la respuesta falla.**

---

## Paso 5 — Guardar la respuesta en S3

Usa el skill `guardar-respuesta-s3`.

- Sube `/tmp/respuesta.txt` a `salida/ID/respuesta.txt` en el bucket.
- Verifica que el fichero se ha subido correctamente.

---

## Resumen del flujo

```
obtener-mensajes
      │
      ▼
extraer-datos
      │
      ▼
medir-enfado
      │
      ▼
confeccionar-respuesta
      │
      ▼
guardar-respuesta-s3
```

---

## Informe final

Al terminar todos los pasos, genera un informe con:

| Campo                  | Valor                                      |
|------------------------|--------------------------------------------|
| Caso procesado         | Identificador del caso (ej. `wa-01`)       |
| Ficheros recibidos     | Lista de ficheros encontrados en `entrada/`|
| Datos del cliente      | Tabla con los datos extraídos              |
| Nivel de enfado        | `bajo` / `medio` / `alto`                  |
| Respuesta generada     | Texto de la respuesta enviada              |
| Ruta en S3             | Ruta donde se ha guardado la respuesta     |
| Errores producidos     | Lista de errores ocurridos (o "ninguno")   |

---

## Si se produce algún error durante el proceso

- Detén el paso que ha fallado y no continúes con los siguientes.
- Guarda en memoria en qué paso y por qué ha fallado.
- Refleja el error en el informe final.
- NO improvises ni inventes resultados para cubrir un fallo.
