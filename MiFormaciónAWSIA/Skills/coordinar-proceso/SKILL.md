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

## Paso 2 — Traducir el mensaje si está en otro idioma

Usa el skill `traducir`.

- Detecta el idioma del contenido de `mensaje.txt`.
- Si el idioma **no es español**, tradúcelo al español y guarda la traducción en `/tmp/ID/mensaje_es.txt`.
- Guarda en memoria el **idioma original** del mensaje, ya que la respuesta final deberá estar en ese mismo idioma.
- Si el mensaje ya está en español, omite este paso y continúa con el siguiente.

---

## Paso 3 — Extraer los datos del cliente

Usa el skill `extraer-datos`.

- Aplícalo sobre `mensaje_es.txt` si se tradujo, o sobre `mensaje.txt` si ya estaba en español.
- Obtén los datos identificativos: nombre, email, teléfono, DNI/NIF, matrícula, dirección, etc.
- Si no hay `mensaje.txt` (solo audio o imagen), toma los datos disponibles de `meta.json`.

---

## Paso 4 — Medir el nivel de enfado

Usa el skill `medir-enfado`.

- Aplícalo sobre `mensaje_es.txt` si se tradujo, o sobre `mensaje.txt` si ya estaba en español.
- Obtén el nivel de enfado: `bajo`, `medio` o `alto`.
- Si no hay `mensaje.txt`, asigna el nivel `medio` por defecto.

---

## Paso 5 — Confeccionar la respuesta

Usa el skill `confeccionar-respuesta`.

- Pásale el texto de la reclamación, los datos del cliente del paso 3 y el nivel de enfado del paso 4.
- Indica el idioma original del mensaje (guardado en el paso 2) para que la respuesta se redacte en ese idioma.
- La respuesta quedará guardada en `/tmp/ID/respuesta.txt`.
- **No continúes si la generación de la respuesta falla.**

---

## Paso 6 — Verificar el idioma de la respuesta y traducirla si es necesario

Usa el skill `traducir`.

- Detecta el idioma de `/tmp/ID/respuesta.txt`.
- Si **no está en el idioma original** del cliente (guardado en el paso 2), tradúcela a ese idioma y sobreescribe `/tmp/ID/respuesta.txt` con la versión traducida.
- Si ya está en el idioma correcto, omite este paso y continúa.

---

## Paso 7 — Guardar la respuesta en S3

Usa el skill `guardar-respuesta-s3`.

- Sube `/tmp/ID/respuesta.txt` a `salida/ID/respuesta.txt` en el bucket.
- Verifica que el fichero se ha subido correctamente.

---

## Resumen del flujo

```
obtener-mensajes
      │
      ▼
traducir (si el mensaje no está en español)
      │
      ▼
extraer-datos
      │
      ▼
medir-enfado
      │
      ▼
confeccionar-respuesta (en el idioma original del cliente)
      │
      ▼
traducir respuesta (si no está en el idioma original)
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
| Idioma del mensaje     | Idioma detectado en el mensaje original            |
| Ruta en S3             | Ruta donde se ha guardado la respuesta             |
| Errores producidos     | Lista de errores ocurridos (o "ninguno")   |

---

## Si se produce algún error durante el proceso

- Detén el paso que ha fallado y no continúes con los siguientes.
- Guarda en memoria en qué paso y por qué ha fallado.
- Refleja el error en el informe final.
- NO improvises ni inventes resultados para cubrir un fallo.
